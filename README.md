# Notificacao — Microserviço de E-mail

Microserviço responsável pelo envio de notificações por e-mail para os usuários do sistema **BFF Agendador de Tarefas**. Recebe requisições do BFF via HTTP/REST e envia e-mails formatados em HTML usando Gmail SMTP.

## Posição na Arquitetura

```
Angular SPA (:4200)
      │
      ▼
BFF Agendador de Tarefas (:8083)   ◄── orquestra todos os microserviços
      │
      ├──► Usuario API (:8080)  ──► PostgreSQL (:5432)
      ├──► Agendador Tarefas (:8081) ──► MongoDB (:27017)
      └──► Notificacao (:8082)  ◄── este serviço
```

O **BFF** possui um `CronService` que busca tarefas pendentes a cada 30 minutos e chama `POST /email` neste serviço para disparar as notificações.

## Stack

| Tecnologia | Versão |
|---|---|
| Java | 17 |
| Spring Boot | 3.3.2 |
| Spring Mail | via starter |
| Thymeleaf | via starter |
| Gradle | 8.8 |
| Docker | multi-stage build |

## Estrutura do Projeto

```
src/main/java/com/issufibadji/notificacao/
├── NotificacaoApplication.java
├── controller/
│   └── EmailController.java          # POST /email
├── business/
│   ├── EmailService.java             # lógica de envio
│   ├── dto/
│   │   └── TarefasDTO.java           # payload da requisição
│   └── enums/
│       └── StatusNotificacaoEnum.java
└── infrastructure/
    └── exceptions/
        └── EmailException.java

src/main/resources/
├── application.yaml
└── templates/
    └── notificacao.html              # template HTML do e-mail
```

## Configuração

Copie `.env.example` (ou configure as variáveis de ambiente diretamente):

```env
EMAIL_USERNAME=seu-email@gmail.com
EMAIL_PASSWORD=sua-app-password-gmail
envio.email.remetente=seu-email@gmail.com
```

> O Gmail requer uma **App Password** (não a senha da conta). Ative a autenticação de 2 fatores e gere em: _Conta Google → Segurança → Senhas de app_.

## Executando Localmente

```bash
# com Gradle wrapper
./gradlew bootRun

# ou build + run JAR
./gradlew build
java -jar build/libs/notificacao-0.0.1-SNAPSHOT.jar
```

A aplicação sobe em `http://localhost:8082`.

## Executando com Docker

```bash
docker build -t notificacao:latest .

docker run -p 8082:8082 \
  -e EMAIL_USERNAME=seu@gmail.com \
  -e EMAIL_PASSWORD=sua-app-password \
  -e envio.email.remetente=seu@gmail.com \
  notificacao:latest
```

## Endpoint

| Método | Rota | Descrição |
|---|---|---|
| POST | `/email` | Envia e-mail de notificação de tarefa |

**Body (JSON):**
```json
{
  "id": "abc123",
  "nomeTarefa": "Reunião de planejamento",
  "descricao": "Reunião mensal de alinhamento da equipe",
  "dataEvento": "30-04-2026 10:00:00",
  "dataCriacao": "29-04-2026 08:00:00",
  "dataAlteracao": "29-04-2026 09:00:00",
  "emailUsuario": "destinatario@exemplo.com",
  "statusNotificacaoEnum": "PENDENTE"
}
```

**Resposta:** `200 OK` em caso de sucesso.

## CI/CD

- **Pull Request → `master`**: build e testes automáticos via GitHub Actions
- **Push → `master`**: deploy automático no VPS via SSH — rebuild da imagem Docker e reinicialização dos containers

Veja detalhes em [docs/deployment.md](docs/deployment.md).

## Documentação Adicional

- [Arquitetura completa](docs/architecture.md)
- [API — referência detalhada](docs/api.md)
- [Configuração e variáveis de ambiente](docs/setup.md)
- [Deploy e CI/CD](docs/deployment.md)
