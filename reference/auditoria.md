# Auditoría de un workflow de deploy

Comandos para pasarle a un repo (o a todos los de una organización) antes de tocarlo.
Cada bloque detecta un problema y dice con qué sustituirlo. Corre esto desde la raíz del
repo, o cambia `.github/workflows` por `*/.github/workflows` para barrer varios clones.

## 1. Sintaxis deprecada

```bash
grep -rln '::set-output' .github/workflows
```
→ `echo "image=..." >> $GITHUB_OUTPUT`. Deprecado desde 2023; ya avisa en los logs.

```bash
grep -rn 'configure-aws-credentials@v[123]\|checkout@v[123]\|amazon-ecr-login@v1' .github/workflows
```
→ `configure-aws-credentials@v4`, `checkout@v4`, `amazon-ecr-login@v2`. Las versiones
viejas corren sobre runtimes de Node ya retirados por GitHub.

## 2. Sin `concurrency`

```bash
grep -rLn 'concurrency' .github/workflows/*.yml
```
→ añadir arriba del `env:`:
```yaml
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
```
Sin esto, dos pushes seguidos despliegan en paralelo y gana el que termine último, que no
es necesariamente el más nuevo.

## 3. Build sin cache

```bash
grep -rLn 'type=gha' .github/workflows/*.yml          # workflows sin cache
grep -rn 'docker build ' .github/workflows            # build plano, sin buildx
```
→ `docker/build-push-action@v6` con `cache-from: type=gha` y `cache-to: type=gha,mode=max`,
o `docker buildx build --cache-from type=gha --cache-to type=gha,mode=max`.

## 4. `docker login` duplicado

```bash
grep -rn 'get-login-password' .github/workflows
```
→ borrar el paso: `aws-actions/amazon-ecr-login@v2` ya deja la sesión abierta.

## 5. Solo tag `:latest` (sin rollback)

```bash
grep -rLn 'github.sha' .github/workflows/*.yml
```
→ publicar `:${{ github.sha }}` **además** de `:latest`, y desplegar por el tag de SHA.
Ojo: esto cambia el contrato de rollback del equipo — ya no basta con "redeploy de
`latest`". Menciónalo al proponerlo.

## 6. Arquitectura

```bash
grep -rn 'platform' .github/workflows                 # qué arquitectura construye
aws ecs describe-task-definition --task-definition <TD> --region <region> \
  --query 'taskDefinition.runtimePlatform'            # cuál espera el destino
```
→ tienen que coincidir. El nombre del cluster **no** impone la arquitectura: la fija el
`runtimePlatform` de cada task definition, y un mismo cluster puede mezclar arm64 y amd64.
Un workflow sin `--platform` construye lo que sea el runner (amd64).

```bash
grep -rn 'setup-qemu' .github/workflows
```
→ QEMU solo si la etapa final del Dockerfile ejecuta algo (`npm ci`, `composer install`).
En repos Go que cross-compilan con `--platform=$BUILDPLATFORM`, sobra: son minutos regalados.

## 7. Lambdas

```bash
grep -rn 'update-function-code' .github/workflows
```
Para cada resultado, verifica que el workflow tenga las tres cosas:
- `--provenance=false --sbom=false` en el build (Lambda rechaza los manifests OCI con
  attestations: *"The image manifest, config or layer media type ... is not supported"*).
- `--architectures <arm64|x86_64>` en `update-function-code` (sin eso la función se queda en
  la arquitectura vieja y la imagen nueva no arranca).
- `aws lambda wait function-updated` después (sin eso, cualquier
  `update-function-configuration` posterior falla con `ResourceConflictException`).

## 8. Deploy que da verde sin desplegar

```bash
grep -rLn 'wait-for-service-stability' .github/workflows/*.yml
grep -rn 'CONTAINER_NAME\|container-name' .github/workflows
```
→ `wait-for-service-stability: true` hace que el job falle si la tarea entra en crash loop.
Y el `container-name` debe ser idéntico al de la task definition: si no coincide, el render
no reemplaza la imagen, el deploy sale verde y no cambia nada. Verifícalo con
`aws ecs describe-task-definition --query 'taskDefinition.containerDefinitions[].name'`.

## 9. Imagen base desde Docker Hub

```bash
# FROM sin registry = Docker Hub (ignora alias de etapas y ARG con registry propio)
grep -rnE '^FROM[[:space:]]+(--platform=[^[:space:]]+[[:space:]]+)?[a-z0-9._-]+(/[a-z0-9._-]+)?(:[^[:space:]]+)?([[:space:]]|$)' \
  Dockerfile* */Dockerfile* 2>/dev/null | grep -v 'public.ecr.aws\|\.dkr\.ecr\.'
grep -rnE 'ARG [A-Z_]*IMAGE=' Dockerfile* */Dockerfile* 2>/dev/null   # bases que vienen por ARG
```
→ cada imagen oficial pasa a su espejo en ECR Public, mismo tag:
`FROM node:20-alpine` → `FROM public.ecr.aws/docker/library/node:20-alpine`. Revisa a mano lo
que la grep devuelve: un `FROM builder` que apunta a una etapa anterior del mismo Dockerfile
no es una imagen. Después aplica el punto 10: sin el login público el pull sigue siendo
anónimo. Síntoma en el log: `429 Too Many Requests` en `registry-1.docker.io`.

## 10. Imagen base de `public.ecr.aws` sin login

```bash
grep -rln 'public.ecr.aws' Dockerfile* */Dockerfile* 2>/dev/null   # ¿algún FROM público?
grep -rLn 'registry-type: public' .github/workflows/*.yml           # workflows sin login público
```
→ si el Dockerfile baja de `public.ecr.aws` y el workflow no tiene el login público, añadir
tras el login privado:
```yaml
- name: Login to Amazon ECR Public
  uses: aws-actions/amazon-ecr-login@v2
  with:
    registry-type: public
  env:
    AWS_REGION: us-east-1
```
Sin esto el pull es anónimo y falla al azar con `429 ... Data limit exceeded`. **Antes de
mergearlo, verifica la política IAM del usuario** (`simulate-principal-policy`, ver
"Permisos IAM" en `SKILL.md`): sin ella el paso falla siempre con `not authorized to perform:
ecr-public:GetAuthorizationToken`.

## 11. Buildx o QEMU bajando su imagen de Docker Hub

```bash
grep -rn -A3 'setup-buildx-action' .github/workflows | grep -c 'public.ecr.aws/vend/moby/buildkit'
grep -rn -A4 'setup-qemu-action'   .github/workflows | grep -c 'public.ecr.aws/vend/tonistiigi/binfmt'
```
→ cada `setup-buildx-action` necesita `driver-opts: image=public.ecr.aws/vend/moby/buildkit:buildx-stable-1`
y cada `setup-qemu-action` `image: public.ecr.aws/vend/tonistiigi/binfmt:latest`, y los dos
pasos van después del login a ECR Public. Sin eso el deploy falla en `Set up Docker Buildx`
con `failed to fetch oauth token` o `authentication required`, aunque el Dockerfile ya no
toque Docker Hub.

```bash
grep -rn '^# syntax=' Dockerfile* */Dockerfile* 2>/dev/null
```
→ bórrala. Baja el frontend `docker/dockerfile` de Docker Hub (sin espejo en ECR Public) y
falla con `401 ... repository:docker/dockerfile:pull`. El frontend integrado de BuildKit ya
soporta cache mounts y `--platform`.

## 12. Incoherencias que solo se ven mirando varios repos a la vez

Vale la pena revisarlas de a una, no automatizarlas: casi siempre hay una razón histórica
detrás, y "arreglarlas" sin preguntar rompe algo.

- Dos workflows sobre la misma rama apuntando al mismo servicio (corren en paralelo).
- La rama que despliega producción no es la que sugiere su nombre (`development` → prod).
- El nombre de los recursos AWS no coincide con el del repo (repo `...-stage3` desplegando
  recursos `...STAGE2`).
- Task definition y contenedor con el mismo nombre: válido, pero confunde al copiarlo.
- Mismo repositorio ECR compartido por dos entornos distinguidos solo por el tag
  (`latest` para dev, `production` para prod): un push a la rama equivocada pisa el otro.

Para levantar la foto completa de una organización:

```bash
for f in */.github/workflows/*.yml; do
  printf '%-60s %s\n' "$f" "$(grep -hE 'ECR_REPOSITORY:|ECS_CLUSTER:|ECS_SERVICE:|LAMBDA_ARN:' "$f" | tr -d ' ' | paste -sd' ' -)"
done
```
