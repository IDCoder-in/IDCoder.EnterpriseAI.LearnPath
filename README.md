# Enterprise .NET AI Developer LearnPath

This LearnPath prepares you to design, build, and operate enterprise applications on modern .NET, then extend those applications with Generative AI, RAG, agents, MCP, Azure, and production practices.

The programming language is C#. Each module is an independent repository. Open a module, select a lab, follow the steps, execute the commands, and verify the output.

Install .NET 10, Git, and an editor before Module 01. Start Docker services and set AI keys when a later module needs them. The full setup in this document lets you practice every module.

## How to learn

1. Install the tools in [Install the required software](#install-the-required-software).
2. Clone the module repository from the links below.
3. Create or start the Docker services in [Configure Docker services](#configure-docker-services) when the module needs them.
4. Set the environment variables in [Configure environment variables](#configure-environment-variables).
5. Open the module repository.
6. Read the module `README.md`.
7. Open the next lab in `Labs/`.
8. Follow the numbered steps and create the files named in the lab.
9. Run the application and compare the result with the expected output.
10. Complete the verification steps before moving to the next lab.

Every lab is written so you can complete it on its own. You do not need files from an earlier lab. Create each lab under `C:\LearnPath\ModuleXX\LabYY`, or an equivalent folder on macOS or Linux.

Clone a module, for example:

```powershell
git clone https://github.com/IDCoder-in/IDCoder.EnterpriseAI.Module01.DotNetFundamentals.git
```

## Prerequisites

You need:

- A Windows, macOS, or Linux computer that can run .NET 10 and Docker
- Ability to use a terminal. The labs use PowerShell commands. On Windows, prefer `curl.exe` over the PowerShell `curl` alias.
- Basic programming experience. Module 01 does not require prior .NET experience.
- A GitHub account for source-control and pipeline labs
- Optional hosted AI keys: Groq and/or OpenAI
- Optional Azure subscription for cloud labs in Modules 05, 08, 16, 17, and 20

Local labs can run without Azure. Chat labs prefer Groq, then OpenAI, then Ollama. Embedding labs use OpenAI `text-embedding-3-small` when `OPENAI_API_KEY` is set, otherwise Ollama `nomic-embed-text`.

Never commit API keys, connection strings, or Azure secrets.

## Install the required software

Install these tools once. Confirm each command in a new terminal after installation.

### .NET 10 SDK

Download the .NET 10 SDK from [https://dotnet.microsoft.com/download](https://dotnet.microsoft.com/download).

```powershell
dotnet --version
```

The version must start with `10.`.

### Git and GitHub CLI

Install Git from [https://git-scm.com/downloads](https://git-scm.com/downloads). Install GitHub CLI from [https://cli.github.com](https://cli.github.com) for Module 17.

```powershell
git --version
gh --version
gh auth login
```

### Editor

Use Visual Studio 2022, Visual Studio Code with the C# extension, or another C# editor.

### Docker Desktop

Install Docker Desktop from [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop). Start Docker Desktop and wait until the engine is running.

```powershell
docker version
docker compose version
```

Docker is required from Module 03 onward for databases, caches, message brokers, Ollama, Azurite, and container labs.

### Node.js LTS

Install Node.js LTS from [https://nodejs.org](https://nodejs.org) for the Module 19 React dashboard.

```powershell
node --version
npm --version
```

### Azure CLI

Install Azure CLI from [https://learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli) before Module 16.

```powershell
az version
az login
az account show
```

If a later Azure command reports that interactive authentication is required, run `az login` again.

### Azure Functions Core Tools

Install Core Tools and the Functions project templates before Module 16 Lab 03:

```powershell
npm install -g azure-functions-core-tools@4 --unsafe-perm true
func --version
dotnet new install Microsoft.Azure.Functions.Worker.ProjectTemplates
```

### Optional database clients

SQL Server Management Studio, Azure Data Studio, or `psql` can help you inspect Module 03 databases. The labs themselves use C# and Docker.

## Configure Docker services

Start Docker Desktop and wait until the engine is running. Confirm it with `docker version`.

On a first-time setup, create each container with the `docker run` commands below. `docker run` pulls the image if it is not already on the machine, then creates and starts the container. A separate `docker pull` is optional. Connection details for each service follow after the start commands.

`docker start` works only after that container already exists. On a machine that has never created the container, `docker start learnpath-sql` fails with `No such container`.

First-time create commands:

```powershell
docker run -d --name learnpath-sql -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=LearnPath!2026" -p 1433:1433 mcr.microsoft.com/mssql/server:2022-latest
docker run -d --name learnpath-pg -e "POSTGRES_PASSWORD=LearnPath!2026" -e "POSTGRES_USER=learnpath" -p 5432:5432 postgres:16
docker run -d --name learnpath-redis -p 6379:6379 redis:7
docker run -d --name learnpath-mongo -p 27017:27017 mongo:7
docker run -d --name learnpath-rabbit -p 5672:5672 -p 15672:15672 rabbitmq:3
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull llama3.2:1b
docker exec learnpath-ollama ollama pull nomic-embed-text
docker exec learnpath-ollama ollama pull moondream
docker run -d --name learnpath-pgvector -e POSTGRES_USER=learnpath -e POSTGRES_PASSWORD=LearnPath!2026 -e POSTGRES_DB=learnpath -p 5433:5432 pgvector/pgvector:pg16
docker run -d --name learnpath-redis-stack -p 6380:6379 redis/redis-stack-server:latest
docker run -d --name learnpath-azurite -p 10000:10000 mcr.microsoft.com/azure-storage/azurite azurite-blob --blobHost 0.0.0.0
```

Wait until Ollama is running before the `ollama pull` commands. The first image pulls can take several minutes.

After the containers exist, later sessions can start them with:

```powershell
docker start learnpath-sql
docker start learnpath-pg
docker start learnpath-redis
docker start learnpath-mongo
docker start learnpath-rabbit
docker start learnpath-ollama
docker start learnpath-pgvector
docker start learnpath-redis-stack
docker start learnpath-azurite
```

If `docker run` reports that the container name is already in use, start the existing container instead of creating it again.

### SQL Server 2022

Used by Module 03 and later data labs. Port `1433`. Login `sa` / `LearnPath!2026`.

```powershell
docker run -d --name learnpath-sql -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=LearnPath!2026" -p 1433:1433 mcr.microsoft.com/mssql/server:2022-latest
```

Connection string:

```text
Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True
```

Module 16 Lab 06 uses database `LearnPath` on the same server. The lab creates that database from `master`.

### PostgreSQL 16

Used by Module 03 PostgreSQL labs. Port `5432`. User `learnpath` / `LearnPath!2026`.

```powershell
docker run -d --name learnpath-pg -e "POSTGRES_PASSWORD=LearnPath!2026" -e "POSTGRES_USER=learnpath" -p 5432:5432 postgres:16
```

Connection string. Labs create database `northwind_orders` from the default `postgres` database:

```text
Host=localhost;Port=5432;Database=northwind_orders;Username=learnpath;Password=LearnPath!2026
```

### Redis 7

Used by Module 03 cache labs and later cache designs. Port `6379`.

```powershell
docker run -d --name learnpath-redis -p 6379:6379 redis:7
```

Endpoint: `localhost:6379`

### MongoDB 7

Used by Module 03. Port `27017`.

```powershell
docker run -d --name learnpath-mongo -p 27017:27017 mongo:7
```

Connection string: `mongodb://localhost:27017`

### RabbitMQ 3

Used by Module 04 messaging labs. Ports `5672` and management UI `15672`.

```powershell
docker run -d --name learnpath-rabbit -p 5672:5672 -p 15672:15672 rabbitmq:3
```

Wait about 15 seconds after the first start. The default broker login is `guest` / `guest`. Management UI: `http://localhost:15672`. Labs connect to `localhost:5672`.

### Ollama

Used by local chat, embedding, and vision labs. Port `11434`. OpenAI-compatible endpoint: `http://localhost:11434/v1`.

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull llama3.2:1b
docker exec learnpath-ollama ollama pull nomic-embed-text
docker exec learnpath-ollama ollama pull moondream
```

| Model | Used for |
| --- | --- |
| `llama3.2:1b` | Local chat, RAG, and agent labs |
| `nomic-embed-text` | Local embeddings and vector search |
| `moondream` | Local image understanding labs |

### PostgreSQL with pgvector

Used by Module 08 vector storage. Host port `5433`. Database `learnpath`. User `learnpath` / `LearnPath!2026`.

```powershell
docker run -d --name learnpath-pgvector -e POSTGRES_USER=learnpath -e POSTGRES_PASSWORD=LearnPath!2026 -e POSTGRES_DB=learnpath -p 5433:5432 pgvector/pgvector:pg16
```

Connection string:

```text
Host=localhost;Port=5433;Database=learnpath;Username=learnpath;Password=LearnPath!2026
```

### Redis Stack

Used by Module 08 Redis vector search. Host port `6380`.

```powershell
docker run -d --name learnpath-redis-stack -p 6380:6379 redis/redis-stack-server:latest
```

Endpoint: `localhost:6380`

### Azurite

Used by Module 16 Blob Storage and Functions labs. Blob port `10000`.

```powershell
docker run -d --name learnpath-azurite -p 10000:10000 mcr.microsoft.com/azure-storage/azurite azurite-blob --blobHost 0.0.0.0
```

Azurite development connection string:

```text
DefaultEndpointsProtocol=http;AccountName=devstoreaccount1;AccountKey=Eby8vdM02xNOcqFlqUwJPLlmEtlCDXJ1OUzFT50uSRZ6IFsuFq2UVErCz4I6tq/K1SZFPTOtr/KBHBeksoGMGw==;BlobEndpoint=http://127.0.0.1:10000/devstoreaccount1;
```

That Azurite key is the public development key. Do not use it for a real Azure Storage account.

### Check running services

```powershell
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

You should see the `learnpath-*` containers required by the module you are practicing.

| Container | Host port | First needed in |
| --- | --- | --- |
| `learnpath-sql` | 1433 | Module 03 |
| `learnpath-pg` | 5432 | Module 03 |
| `learnpath-redis` | 6379 | Module 03 |
| `learnpath-mongo` | 27017 | Module 03 |
| `learnpath-rabbit` | 5672, 15672 | Module 04 |
| `learnpath-ollama` | 11434 | Module 05 |
| `learnpath-pgvector` | 5433 | Module 08 |
| `learnpath-redis-stack` | 6380 | Module 08 |
| `learnpath-azurite` | 10000 | Module 16 |

## Configure environment variables

Set secrets in the current terminal session. Do not write keys into lab files or commit them. Values set with `$env:NAME` last only for that PowerShell window. Set them again in a new window, or store them as user environment variables if you want them to persist.

### Chat and embeddings

```powershell
$env:GROQ_API_KEY = "<your-groq-key>"
$env:OPENAI_API_KEY = "<your-openai-key>"
```

Chat labs use this order:

1. Groq, when `GROQ_API_KEY` is set. Endpoint `https://api.groq.com/openai/v1`. Model `openai/gpt-oss-20b`.
2. OpenAI, when `OPENAI_API_KEY` is set.
3. Ollama `llama3.2:1b` at `http://localhost:11434/v1`.

If neither hosted key is set, start Ollama and pull `llama3.2:1b`. Embedding labs still need `OPENAI_API_KEY` or Ollama `nomic-embed-text`.

Confirm that a variable is set without printing the secret:

```powershell
if ($env:GROQ_API_KEY) { "GROQ_API_KEY is set" } else { "GROQ_API_KEY is missing" }
if ($env:OPENAI_API_KEY) { "OPENAI_API_KEY is set" } else { "OPENAI_API_KEY is missing" }
```

### Azure AI and cloud labs

Set these only when you run the matching Azure lab. If a required variable is missing, the lab stops with a named error.

```powershell
$env:AZURE_OPENAI_ENDPOINT = "https://<resource>.openai.azure.com/"
$env:AZURE_OPENAI_API_KEY = "<your-key>"
$env:AZURE_OPENAI_DEPLOYMENT = "<deployment-name>"

$env:AZURE_FOUNDRY_ENDPOINT = "https://<resource>.openai.azure.com/"
$env:AZURE_FOUNDRY_KEY = "<your-key>"
$env:AZURE_FOUNDRY_DEPLOYMENT = "<deployment-name>"

$env:AZURE_SEARCH_ENDPOINT = "https://<service>.search.windows.net"
$env:AZURE_SEARCH_KEY = "<your-admin-key>"
$env:AZURE_SEARCH_INDEX = "northwind-products"

$env:AZURE_SQL_CONNECTION = "Server=localhost,1433;Database=LearnPath;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True"
$env:SERVICEBUS_CONNECTION = "<your-service-bus-connection-string>"
$env:KEYVAULT_URI = "https://<vault-name>.vault.azure.net/"
$env:AZURE_STORAGE_CONNECTION = "<your-storage-connection-string>"

$env:AZURE_TENANT_ID = "<tenant-id>"
$env:AZURE_API_AUDIENCE = "<api-audience>"
```

For local Blob Storage, set `AZURE_STORAGE_CONNECTION` to the Azurite development connection string in the Docker section. Module 16 Lab 06 can use the local SQL Server connection string above. Module 16 Lab 12 can issue a local JWT when `AZURE_TENANT_ID` and `AZURE_API_AUDIENCE` are unset. Cloud labs create billable resources. Delete the resource group named in the lab when you finish.

## Verify the setup

Run these checks before Module 01, then start any extra services when a later module needs them.

```powershell
dotnet --version
git --version
docker version
curl.exe --version
```

After Docker services are created:

```powershell
docker exec learnpath-sql /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P "LearnPath!2026" -C -Q "SELECT 1"
docker exec learnpath-pg psql -U learnpath -d postgres -c "SELECT 1"
docker exec learnpath-ollama ollama list
```

If `sqlcmd` is not in that SQL Server image path, confirm the container is healthy with `docker ps` and continue. The labs connect from C#.

## Software by module

| Modules | Required to practice the labs |
| --- | --- |
| 01 | .NET 10 SDK, Git, editor |
| 02 | Module 01 tools, HTTP client such as `curl.exe` |
| 03 | Docker, `learnpath-sql`, `learnpath-pg`, `learnpath-redis`, `learnpath-mongo` |
| 04 | Module 03 tools, `learnpath-rabbit` |
| 05–07 | .NET 10 SDK, Docker, `learnpath-ollama` with `qwen2.5:3b` (chat), `nomic-embed-text` (embeddings) and `moondream` (image labs); Groq or OpenAI optional |
| 08–10 | .NET 10 SDK, Docker, `learnpath-ollama` with `nomic-embed-text` (embeddings) and `qwen2.5:3b` (chat); `learnpath-pgvector` only for Lab 08-05, `learnpath-redis-stack` only for Lab 08-07, Azure AI Search only for Lab 08-06; Groq or OpenAI optional |
| 10.1 | .NET 10 SDK, Docker, `learnpath-qdrant`, `learnpath-ollama` with `bge-m3` and `qwen2.5:7b` (or `llama3.2:3b`); Groq or OpenAI optional |
| 11–14 | .NET 10 SDK, Docker, `learnpath-ollama` with `qwen2.5:3b` (chat); `nomic-embed-text` only for Lab 14-08, Node.js only for the optional MCP Inspector step in Lab 13-02; Groq or OpenAI optional |
| 13.1 | .NET 10 SDK, Node.js 20+ (MCP Inspector), an MCP host (VS Code with GitHub Copilot, Claude Code or Claude Desktop); Groq, OpenAI or `learnpath-ollama` with `qwen2.5:3b` for the agent labs; Docker for the container lab |
| 14.1 | .NET 10 SDK; Groq (recommended), OpenAI or `learnpath-ollama` with `qwen2.5:3b`; the Module 13.1 server for the MCP part of Lab 10 |
| 15 | .NET 10 SDK |
| 16 | Azure CLI, Docker, Azurite, Functions Core Tools; Azure subscription for optional cloud deploys |
| 17 | Git, GitHub CLI, Docker, Docker Compose; Azure only for optional cloud monitoring |
| 18 | .NET 10 SDK |
| 19 | .NET 10 SDK, Node.js and npm, SQL Server or PostgreSQL, chat and embedding models |
| 20 | .NET 10 SDK; Azure only for optional production cloud deploy |

## HTTP requests on Windows

Windows PowerShell 5.1 can strip quotes from JSON passed directly to `curl.exe`. When a lab posts JSON, save the body to a file and send it with `--data-binary`:

```powershell
Set-Content -Path .\body.json -Value '{"orderId":"ORD-1001"}' -Encoding utf8
curl.exe -X POST http://localhost:5000/api/orders -H "Content-Type: application/json" --data-binary "@body.json"
```

Use the URL and body named in the lab.

## Technology

- Language: C#
- Platform: .NET 10
- Backend: ASP.NET Core Web API
- Data: SQL Server and PostgreSQL, with Redis and MongoDB where a lab requires them
- Frontend: React and TypeScript, only in labs that need a user interface
- AI: Microsoft.Extensions.AI, Microsoft Agent Framework, Groq, OpenAI, Azure OpenAI, Microsoft Foundry, and Ollama
- Cloud: Microsoft Azure
- Delivery: GitHub, GitHub Actions, Docker, and Azure services

## Shared practice scenario

Labs use the same sample business data:

- Customers: Northwind Retail, Contoso Cafe, Fabrikam Foods
- Order `ORD-1001` total `32.08`
- Product `SKU-TEA` price `12.50`
- Product `SKU-MUG` price `7.08`

## Duration

Suggested pacing is 20 weeks, about 300 hours. Move at the pace that lets you execute and verify every lab.

## Modules

Complete the modules in this order.

### Phase 1 – Enterprise .NET Engineering

1. [Module 01 – Modern C# and .NET Fundamentals](https://github.com/IDCoder-in/IDCoder.EnterpriseAI.Module01.DotNetFundamentals)
2. [Module 02 – ASP.NET Core and Web API Development](https://github.com/IDCoder-in/IDCoder.EnterpriseAI.Module02.ASPNETCore)
3. [Module 03 – Database and Data Engineering](https://github.com/IDCoder-in/IDCoder.EnterpriseAI.Module03.DataEngineering)
4. [Module 04 – Enterprise Software Architecture and Design Patterns](https://github.com/IDCoder-in/IDCoder.EnterpriseAI.Module04.EnterpriseArchitecture)

### Phase 2 – Generative AI Engineering

5. [Module 05 – Generative AI Fundamentals](https://github.com/IDCoder-in/IDCoder.EnterpriseAI.Module05.GenerativeAI)
6. [Module 06 – AI Development with .NET](https://github.com/IDCoder-in/IDCoder.EnterpriseAI.Module06.DotNetAIIntegration)
7. [Module 07 – Enterprise AI Application Development](https://github.com/IDCoder-in/IDCoder.EnterpriseAI.Module07.AIApplicationDevelopment)

### Phase 3 – RAG and Enterprise Knowledge Systems

8. [Module 08 – Embeddings and Vector Search](https://github.com/IDCoder-in/IDCoder.EnterpriseAI.Module08.EmbeddingsAndVectorSearch)
9. [Module 09 – Retrieval-Augmented Generation](https://github.com/IDCoder-in/IDCoder.EnterpriseAI.Module09.RAGEngineering)
10. [Module 10 – Advanced RAG Engineering](https://github.com/IDCoder-in/IDCoder.EnterpriseAI.Module10.AdvancedRAG)
    - [Module 10.1 – Question Bank RAG Application (mini project)](https://github.com/IDCoder-in/IDCoder.EnterpriseAI.Module10.1.QuestionbankRAGApplication)

### Phase 4 – Agentic AI and MCP

11. [Module 11 – AI Agent Fundamentals](https://github.com/IDCoder-in/IDCoder.EnterpriseAI.Module11.AIAgentFundamentals)
12. [Module 12 – Microsoft Agent Framework](https://github.com/IDCoder-in/IDCoder.EnterpriseAI.Module12.MicrosoftAgentFramework)
13. [Module 13 – Model Context Protocol](https://github.com/IDCoder-in/IDCoder.EnterpriseAI.Module13.MCPEngineering)
    - [Module 13.1 – Platform Ops MCP Server (mini project)](https://github.com/IDCoder-in/IDCoder.EnterpriseAI.Module13.1.PlatformOpsMCPServer)
14. [Module 14 – Multi-Agent Enterprise Systems](https://github.com/IDCoder-in/IDCoder.EnterpriseAI.Module14.MultiAgentSystems)
    - [Module 14.1 – Incident Response Multi-Agent System (mini project)](https://github.com/IDCoder-in/IDCoder.EnterpriseAI.Module14.1.IncidentResponseAgents)

### Phase 5 – Enterprise Cloud, System Design and DevOps

15. [Module 15 – Enterprise System Design](https://github.com/IDCoder-in/IDCoder.EnterpriseAI.Module15.EnterpriseSystemDesign)
16. [Module 16 – Azure and Cloud Engineering](https://github.com/IDCoder-in/IDCoder.EnterpriseAI.Module16.AzureAndCloudEngineering)
17. [Module 17 – DevOps, Security and Observability](https://github.com/IDCoder-in/IDCoder.EnterpriseAI.Module17.DevOpsSecurityAndObservability)

### Phase 6 – Capstone and Career Readiness

18. [Module 18 – Capstone Architecture and Planning](https://github.com/IDCoder-in/IDCoder.EnterpriseAI.Module18.CapstoneArchitecture)
19. [Module 19 – Capstone Implementation](https://github.com/IDCoder-in/IDCoder.EnterpriseAI.Module19.CapstoneImplementation)
20. [Module 20 – Production Readiness and Career Preparation](https://github.com/IDCoder-in/IDCoder.EnterpriseAI.Module20.ProductionAndCareerReadiness)

## Repository names

| Module | Repository |
| --- | --- |
| Master index | `IDCoder.EnterpriseAI.LearnPath` |
| 01 | `IDCoder.EnterpriseAI.Module01.DotNetFundamentals` |
| 02 | `IDCoder.EnterpriseAI.Module02.ASPNETCore` |
| 03 | `IDCoder.EnterpriseAI.Module03.DataEngineering` |
| 04 | `IDCoder.EnterpriseAI.Module04.EnterpriseArchitecture` |
| 05 | `IDCoder.EnterpriseAI.Module05.GenerativeAI` |
| 06 | `IDCoder.EnterpriseAI.Module06.DotNetAIIntegration` |
| 07 | `IDCoder.EnterpriseAI.Module07.AIApplicationDevelopment` |
| 08 | `IDCoder.EnterpriseAI.Module08.EmbeddingsAndVectorSearch` |
| 09 | `IDCoder.EnterpriseAI.Module09.RAGEngineering` |
| 10 | `IDCoder.EnterpriseAI.Module10.AdvancedRAG` |
| 10.1 | `IDCoder.EnterpriseAI.Module10.1.QuestionbankRAGApplication` |
| 11 | `IDCoder.EnterpriseAI.Module11.AIAgentFundamentals` |
| 12 | `IDCoder.EnterpriseAI.Module12.MicrosoftAgentFramework` |
| 13 | `IDCoder.EnterpriseAI.Module13.MCPEngineering` |
| 13.1 | `IDCoder.EnterpriseAI.Module13.1.PlatformOpsMCPServer` |
| 14 | `IDCoder.EnterpriseAI.Module14.MultiAgentSystems` |
| 14.1 | `IDCoder.EnterpriseAI.Module14.1.IncidentResponseAgents` |
| 15 | `IDCoder.EnterpriseAI.Module15.EnterpriseSystemDesign` |
| 16 | `IDCoder.EnterpriseAI.Module16.AzureAndCloudEngineering` |
| 17 | `IDCoder.EnterpriseAI.Module17.DevOpsSecurityAndObservability` |
| 18 | `IDCoder.EnterpriseAI.Module18.CapstoneArchitecture` |
| 19 | `IDCoder.EnterpriseAI.Module19.CapstoneImplementation` |
| 20 | `IDCoder.EnterpriseAI.Module20.ProductionAndCareerReadiness` |
