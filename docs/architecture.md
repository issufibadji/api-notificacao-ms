# Arquitetura — BFF Agendador de Tarefas

## Visão Geral

O sistema é composto por um frontend Angular, um BFF (Backend for Frontend) central e três microserviços independentes, cada um com seu próprio banco de dados.

```
┌─────────────────────────────────────────────────────────────┐
│                     Angular SPA :4200                        │
│                    (HTTP + JWT auth)                         │
└────────────────────────┬────────────────────────────────────┘
                         │ HTTP + JWT
                         ▼
┌─────────────────────────────────────────────────────────────┐
│              BFF Agendador de Tarefas :8083                  │
│                                                             │
│  @RestController                                            │
│  ├── TarefasController   (POST GET PUT PATCH DELETE)        │
│  ├── UsuarioController                                      │
│  └── GlobalExceptionHandler                                 │
│                                                             │
│  @Service                                                   │
│  ├── TarefasService                                         │
│  ├── UsuarioService                                         │
│  ├── EmailService                                           │
│  └── CronService  ──── dispara a cada 30 min               │
│       └── busca tarefas PENDENTES → POST /email             │
│                                                             │
│  @FeignClient                                               │
│  ├── TarefasClient  ──────────────────────────────────────┐ │
│  ├── UsuarioClient  ──────────────────────────────────┐   │ │
│  └── EmailClient    ──────────────────────────────┐   │   │ │
│                                                   │   │   │ │
│  Config / Security                                │   │   │ │
│  ├── SwaggerConfig   ├── CorsConfig               │   │   │ │
│  └── SecurityConfig  └── FeignError               │   │   │ │
└───────────────────────────────────────────────────┼───┼───┼─┘
                                                    │   │   │
              ┌─────────────────────────────────────┘   │   │
              │         ┌───────────────────────────────┘   │
              │         │         ┌─────────────────────────┘
              ▼         ▼         ▼
┌─────────┐  ┌──────────────┐  ┌──────────────────┐
│         │  │              │  │                  │
│ Usuario │  │  Agendador   │  │   Notificacao    │ ◄── este serviço
│   API   │  │   Tarefas    │  │  E-mail / SMTP   │
│  :8080  │  │    :8081     │  │     :8082        │
│         │  │              │  │                  │
└────┬────┘  └──────┬───────┘  └──────────────────┘
     │              │
     ▼              ▼
┌──────────┐  ┌──────────┐
│PostgreSQL│  │ MongoDB  │
│:5432     │  │ :27017   │
│db_usuario│  │agendador │
└──────────┘  └──────────┘
```

## Microserviços

### BFF Agendador de Tarefas — `:8083`

Ponto de entrada único para o frontend. Orquestra chamadas para os demais microserviços via **Feign Clients** com Apache HttpComponents 5 e OkHttp.

Responsabilidades:
- Autenticar usuários (JWT via Spring Security)
- Rotear operações de tarefas e usuários
- Executar o **CronJob** de notificações (a cada 30 min)

### Usuario API — `:8080`

Gerencia cadastro, autenticação e perfis de usuários.

- Spring Security + JWT
- Spring Data JPA
- Feign Client para consultar o ViaCEP
- Banco: **PostgreSQL** (`db_usuario`)

### Agendador Tarefas — `:8081`

Gerencia criação e ciclo de vida das tarefas agendadas.

- Spring Data MongoDB
- Banco: **MongoDB** (`agendador`)
- Consultado pelo BFF para listar tarefas pendentes de notificação

### Notificacao — `:8082`

Este serviço. Responsável exclusivamente por enviar e-mails de notificação.

- Recebe `POST /email` do BFF
- Renderiza template HTML com Thymeleaf
- Envia via Gmail SMTP
- Sem banco de dados próprio (stateless)

## Fluxo de Notificação Automática

```
[A cada 30 min]
CronService (BFF)
  │
  ├─► GET tarefas com status=PENDENTE (Agendador Tarefas :8081)
  │
  └─► Para cada tarefa pendente:
        POST /email (Notificacao :8082)
          │
          └─► Gmail SMTP → e-mail entregue ao usuário
```

## Integrações Externas

| Serviço | Tipo | Uso |
|---|---|---|
| Gmail SMTP | SMTP | Envio de e-mails |
| ViaCEP (viacep.com.br) | API REST externa | Consulta de endereço por CEP (no Usuario API) |

## Comunicação Inter-serviços

Toda comunicação entre BFF e microserviços é feita via **HTTP/REST** usando **Feign Clients** (declarative HTTP client do Spring Cloud OpenFeign).

- Transport: Apache HttpComponents 5 + OkHttp
- Erros de comunicação são tratados pelo `FeignError` no BFF
- Não há message broker (sem Kafka/RabbitMQ) — comunicação síncrona
