# API — Referência

Base URL: `http://localhost:8082`

---

## POST `/email`

Envia um e-mail de notificação de tarefa para o usuário.

Chamado pelo **BFF Agendador de Tarefas** (via `EmailClient` Feign) quando o `CronService` detecta tarefas com status `PENDENTE`.

### Request

**Content-Type:** `application/json`

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | String | Não | Identificador da tarefa no MongoDB |
| `nomeTarefa` | String | Sim | Nome da tarefa — exibido no e-mail |
| `descricao` | String | Sim | Descrição detalhada da tarefa |
| `dataEvento` | String | Sim | Data/hora do evento — formato `dd-MM-yyyy HH:mm:ss` |
| `dataCriacao` | String | Não | Data/hora de criação — formato `dd-MM-yyyy HH:mm:ss` |
| `dataAlteracao` | String | Não | Data/hora da última alteração — formato `dd-MM-yyyy HH:mm:ss` |
| `emailUsuario` | String | Sim | E-mail do destinatário |
| `statusNotificacaoEnum` | String | Sim | Status da notificação — ver tabela abaixo |

**Valores de `statusNotificacaoEnum`:**

| Valor | Descrição |
|---|---|
| `PENDENTE` | Tarefa aguardando notificação |
| `NOTIFICADO` | E-mail já enviado |
| `CANCELADO` | Tarefa cancelada — não deve receber notificação |

### Exemplo de Request

```bash
curl -X POST http://localhost:8082/email \
  -H "Content-Type: application/json" \
  -d '{
    "id": "6630f1a2b3c4d5e6f7a8b9c0",
    "nomeTarefa": "Reunião de planejamento",
    "descricao": "Alinhamento mensal com a equipe sobre entregas do trimestre.",
    "dataEvento": "30-04-2026 10:00:00",
    "dataCriacao": "29-04-2026 08:00:00",
    "dataAlteracao": "29-04-2026 09:30:00",
    "emailUsuario": "usuario@exemplo.com",
    "statusNotificacaoEnum": "PENDENTE"
  }'
```

### Respostas

| Status | Descrição |
|---|---|
| `200 OK` | E-mail enviado com sucesso. Corpo vazio. |
| `500 Internal Server Error` | Falha no envio — erro de SMTP, credenciais inválidas ou template corrompido. |

---

## Template de E-mail

O e-mail enviado é um HTML responsivo gerado pelo Thymeleaf a partir do template [notificacao.html](../src/main/resources/templates/notificacao.html).

**Variáveis injetadas no template:**

| Variável Thymeleaf | Campo do DTO | Exibição |
|---|---|---|
| `${nomeTarefa}` | `nomeTarefa` | Título do e-mail, destacado em vermelho |
| `${dataEvento}` | `dataEvento` | Data/hora do evento, destacada em vermelho |
| `${descricao}` | `descricao` | Corpo descritivo da mensagem |

**Remetente:** configurado via `envio.email.remetente` e `envio.email.nome` no `application.yaml`.

---

## Tratamento de Erros

Erros de envio lançam `EmailException` (runtime exception) com a causa original encapsulada. O Spring Boot retorna `500` automaticamente.

```json
{
  "timestamp": "2026-04-30T10:00:00.000+00:00",
  "status": 500,
  "error": "Internal Server Error",
  "path": "/email"
}
```
