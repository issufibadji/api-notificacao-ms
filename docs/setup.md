# Configuração e Variáveis de Ambiente

## Pré-requisitos

- Java 17+
- Gradle 8.8+ (ou use o wrapper `./gradlew`)
- Conta Gmail com **App Password** configurada
- Docker (opcional, para execução containerizada)

## Variáveis de Ambiente

| Variável | Descrição | Exemplo |
|---|---|---|
| `EMAIL_USERNAME` | Conta Gmail usada para envio | `notificacoes@gmail.com` |
| `EMAIL_PASSWORD` | App Password do Gmail (não a senha da conta) | `abcd efgh ijkl mnop` |
| `envio.email.remetente` | E-mail exibido como remetente | `notificacoes@gmail.com` |

> `envio.email.nomeRemetente` está fixo como `"Issufibadji"` no `application.yaml`. Altere se necessário.

## Gerando uma App Password no Gmail

1. Acesse [myaccount.google.com](https://myaccount.google.com)
2. Segurança → Verificação em duas etapas (deve estar ativa)
3. Segurança → Senhas de app
4. Selecione "Outro (nome personalizado)" → nomeie como "Notificacao App"
5. Copie a senha gerada (16 caracteres) — use-a em `EMAIL_PASSWORD`

## application.yaml

```yaml
spring:
  mail:
    host: smtp.gmail.com
    port: 587
    username: ${EMAIL_USERNAME}
    password: ${EMAIL_PASSWORD}
    properties:
      mail:
        smtp:
          auth: true
          starttls:
            enable: true
        connectiontimeout: 5000
        timeout: 3000
        writetimeout: 5000
  thymeleaf:
    enabled: true

server:
  port: 8082

envio:
  email:
    remetente: ${envio.email.remetente}
    nomeRemetente: Issufibadji
```

## Configuração para Desenvolvimento Local

Crie um arquivo `.env` na raiz (já ignorado pelo `.gitignore`):

```env
EMAIL_USERNAME=seu@gmail.com
EMAIL_PASSWORD=xxxx xxxx xxxx xxxx
envio.email.remetente=seu@gmail.com
```

Execute passando as variáveis:

```bash
export EMAIL_USERNAME=seu@gmail.com
export EMAIL_PASSWORD="xxxx xxxx xxxx xxxx"
export envio.email.remetente=seu@gmail.com

./gradlew bootRun
```

Ou com o plugin Gradle EnvFile / via IDE (IntelliJ: Run Configuration → EnvFile).

## Configuração para Docker Compose

Exemplo de `docker-compose.yml` integrando com o BFF:

```yaml
version: '3.8'

services:
  notificacao:
    build: .
    ports:
      - "8082:8082"
    environment:
      - EMAIL_USERNAME=${EMAIL_USERNAME}
      - EMAIL_PASSWORD=${EMAIL_PASSWORD}
      - envio.email.remetente=${envio.email.remetente}
    networks:
      - agendador-net

networks:
  agendador-net:
    external: true
```

> A rede `agendador-net` deve ser a mesma usada pelo BFF e pelos demais microserviços para comunicação interna.

## Configuração de SMTP Alternativo

Para usar outro provedor SMTP além do Gmail, ajuste `application.yaml`:

```yaml
spring:
  mail:
    host: smtp.seu-provedor.com
    port: 587          # ou 465 para SSL
    username: ${EMAIL_USERNAME}
    password: ${EMAIL_PASSWORD}
```

Provedores comuns:

| Provedor | Host | Porta TLS | Porta SSL |
|---|---|---|---|
| Gmail | smtp.gmail.com | 587 | 465 |
| Outlook/Hotmail | smtp-mail.outlook.com | 587 | — |
| SendGrid | smtp.sendgrid.net | 587 | 465 |
| Mailtrap (dev) | smtp.mailtrap.io | 587 | — |
