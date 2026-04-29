# Deploy e CI/CD

## Visão Geral

O pipeline de CI/CD usa **GitHub Actions** com dois workflows:

| Workflow | Trigger | Ação |
|---|---|---|
| `gradle.yml` | Pull Request → `master` | Build + Testes |
| `deploy-vps.yml` | Push → `master` | Deploy automático no VPS via SSH |

## Workflow de Build e Teste

**Arquivo:** [.github/workflows/gradle.yml](../.github/workflows/gradle.yml)

Executado em todo Pull Request aberto contra `master`.

**Passos:**
1. Checkout do repositório
2. Setup JDK 17 (Temurin)
3. Cache de dependências Gradle (`~/.gradle/caches`, `~/.gradle/wrapper`)
4. `./gradlew build`
5. `./gradlew test`

## Workflow de Deploy no VPS

**Arquivo:** [.github/workflows/deploy-vps.yml](../.github/workflows/deploy-vps.yml)

Executado automaticamente após merge na branch `master`.

**Passos:**
1. Conecta no VPS via SSH (usando `SSH_PRIVATE_KEY` e `VPS_HOST` dos Secrets)
2. `git pull origin master`
3. Remove variáveis de ambiente antigas do sistema
4. Injeta `EMAIL_PASSWORD` e `EMAIL_USERNAME` atualizadas dos Secrets
5. `docker compose down --remove-orphans`
6. `docker compose build --no-cache`
7. `docker compose up -d --force-recreate`

## Secrets do GitHub Actions

Configure os seguintes secrets em **Settings → Secrets and variables → Actions**:

| Secret | Descrição |
|---|---|
| `VPS_HOST` | IP ou hostname do servidor |
| `SSH_PRIVATE_KEY` | Chave SSH privada para acesso ao VPS |
| `EMAIL_USERNAME` | Conta Gmail para envio |
| `EMAIL_PASSWORD` | App Password do Gmail |

## Dockerfile

Build multi-stage para minimizar o tamanho da imagem final:

```dockerfile
# Estágio 1: build
FROM gradle:7.5-jdk17 AS build
WORKDIR /app
COPY . .
RUN gradle build --no-daemon

# Estágio 2: runtime
FROM eclipse-temurin:17-jdk-alpine
WORKDIR /app
COPY --from=build /app/build/libs/notificacao-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 8082
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Imagem base de runtime:** `eclipse-temurin:17-jdk-alpine` (Alpine Linux — imagem leve)

**Porta exposta:** `8082`

## Build Manual da Imagem

```bash
# Build
docker build -t notificacao:latest .

# Run standalone
docker run -d \
  --name notificacao \
  -p 8082:8082 \
  -e EMAIL_USERNAME=seu@gmail.com \
  -e EMAIL_PASSWORD="xxxx xxxx xxxx xxxx" \
  -e envio.email.remetente=seu@gmail.com \
  notificacao:latest

# Logs
docker logs -f notificacao

# Parar e remover
docker stop notificacao && docker rm notificacao
```

## Verificando o Deploy

Após o deploy, verifique se o serviço responde:

```bash
curl -X POST http://SEU_VPS_HOST:8082/email \
  -H "Content-Type: application/json" \
  -d '{
    "nomeTarefa": "Teste de deploy",
    "descricao": "Verificação pós-deploy",
    "dataEvento": "30-04-2026 10:00:00",
    "emailUsuario": "seu@email.com",
    "statusNotificacaoEnum": "PENDENTE"
  }'
```

Resposta esperada: `200 OK`

## Integração com o BFF

No **BFF Agendador de Tarefas**, o `EmailClient` (Feign) deve apontar para:

```
http://notificacao:8082
```

(usando o nome do serviço Docker como hostname na rede interna) ou para o IP/host do VPS em ambiente de produção sem Docker Compose compartilhado.
