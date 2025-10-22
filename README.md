# MuleSoft Guaranteed Delivery

## 🧩 Descrição

O projeto **mulesoft-guaranteed-delivery** demonstra um fluxo de **entrega garantida de mensagens** utilizando **MuleSoft**, **ActiveMQ (JMS)** e **PostgreSQL**.  
A arquitetura foi desenhada para assegurar que nenhuma mensagem seja perdida, mesmo diante de falhas no consumo, persistência ou conectividade.

---

## ⚙️ Arquitetura

O sistema é composto por três principais **flows Mule**:

### 1. `mulesoft-guaranteed-delivery-main`
Recebe requisições HTTP e publica mensagens em uma fila JMS com **entrega persistente** (`persistentDelivery="true"`).

**Responsabilidades:**
- Receber solicitações em `/api/process`
- Publicar mensagens no destino `Process` (ActiveMQ)
- Retornar resposta imediata ao cliente
- Garantir persistência de mensagens via JMS

---

### 2. `mulesoft-guaranteed-delivery-consumer`
Consome mensagens da fila, insere os dados no banco de dados e lida com erros por meio de um **Object Store** para reprocessamento posterior.

**Responsabilidades:**
- Consumir mensagens da fila `Process`
- Inserir payloads no banco de dados PostgreSQL
- Em caso de falha, armazenar o `correlationId` no `Object Store`
- Garantir rastreabilidade e confiabilidade no fluxo de entrega

---

### 3. `mulesoft-guaranteed-errors`
Exposição de endpoints para **consulta e limpeza de falhas** registradas no Object Store.

**Endpoints:**
- `GET /api/process/errors` → Lista erros registrados  
- `DELETE /api/process/errors/clear` → Limpa o Object Store  

---

## 🧠 Padrão de Entrega Garantida

O projeto implementa o **Guaranteed Delivery Pattern**, que assegura que cada mensagem:
- É entregue apenas uma vez (**Exactly Once Delivery**)  
- Persiste de forma confiável em fila JMS e base de dados  
- Fica acessível para recuperação em caso de falha  

---

## 🏗️ Tecnologias Utilizadas

| Tecnologia        | Descrição |
|-------------------|------------|
| **MuleSoft 4.x**  | Plataforma de integração e orquestração de APIs |
| **ActiveMQ**      | Broker JMS para entrega persistente |
| **PostgreSQL**    | Armazenamento das mensagens processadas |
| **Object Store**  | Armazena identificadores de mensagens com falha |
| **DataWeave 2.0** | Linguagem para transformação de dados e respostas HTTP |

---

## 🔐 Autenticação

A API está aberta para demonstração, mas recomenda-se aplicar a **Policy Client ID Enforcement** no **API Manager**, exigindo `Client ID` e `Client Secret` para autenticação e controle de consumo.

---

## 🧩 Estrutura dos Flows

```text
mulesoft-guaranteed-delivery.xml
├── Flow: mulesoft-guaranteed-delivery-main
│   ├── HTTP Listener (/api/process)
│   ├── JMS Publish (Process Queue)
│   ├── Logger + Transform Response
│
├── Flow: mulesoft-guaranteed-delivery-consumer
│   ├── JMS Listener (Process Queue)
│   ├── Try Scope com DB Insert
│   ├── On Error → Store correlationId em Object Store
│
├── Flow: mulesoft-guaranteed-errors
│   ├── HTTP Listener (/api/process/errors)
│   ├── Retrieve All from Object Store
│   ├── Transform Response
│
└── Flow: mulesoft-guaranteed-clear-errors
    ├── HTTP Listener (/api/process/errors/clear)
    ├── Clear Object Store
    ├── Logger + Transform Response
```

---

## 🐘 Banco de Dados (PostgreSQL)

### Configuração
O conector de banco está definido como:
```xml
<db:generic-connection
    url="jdbc:postgresql://localhost:5432/database"
    driverClassName="org.postgresql.Driver"
    user="postgres"/>
```

### Script de Criação da Tabela

O script SQL necessário para criação da tabela **PROCESS** está disponível na pasta:
```
/scripts/Criar Tabela Process.sql

## 🐳 Docker Compose

O projeto inclui um arquivo `docker-compose.yml` que provisiona **PostgreSQL** e **ActiveMQ** localmente.  
Isso facilita a execução do projeto sem depender de instalações manuais.

### Serviços incluídos:
- **ActiveMQ** em `tcp://localhost:61616`  
- **PostgreSQL** em `localhost:5432` (banco `database`, usuário `postgres`)

### Como subir os serviços:
```bash
docker-compose up -d
```

Após a inicialização:
- Certifique-se de que a tabela foi criada executando o script SQL em `/scripts`.
- Criar Queue chamada Process
- Em seguida, execute o projeto no Anypoint Studio.

---

## 🚀 Endpoints Disponíveis

| Método | Endpoint | Descrição |
|---------|-----------|------------|
| `POST` | `/api/process` | Envia mensagem para processamento assíncrono |
| `GET`  | `/api/process/errors` | Lista mensagens que falharam no processamento |
| `DELETE` | `/api/process/errors/clear` | Limpa mensagens com erro do Object Store |

---

## 🧪 Teste Rápido

### 1. Enviar mensagem para processamento
```bash
curl -X POST http://localhost:8081/api/process      -H "Content-Type: application/json"      -d '{"data": "teste"}'
```

### 2. Consultar falhas
```bash
curl -X GET http://localhost:8081/api/process/errors
```

### 3. Limpar falhas
```bash
curl -X DELETE http://localhost:8081/api/process/errors/clear
```

---

## 🧰 Checklist de Configuração

- [ ] Subir containers via `docker-compose up -d`
- [ ] Criar a tabela `PROCESS` usando `/scripts/Criar Tabela Process.sql`
- [ ] Criar queue `Process` no ActiveMQ
- [ ] Configurar ActiveMQ e PostgreSQL conforme URLs padrão
- [ ] (Opcional) Aplicar Client ID Enforcement no API Manager
- [ ] Testar endpoints HTTP

---
