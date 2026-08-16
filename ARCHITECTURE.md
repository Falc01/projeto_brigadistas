# 🏗️ Especificação de Arquitetura Modular (UML & Hexagonal) — Projeto Brigadistas

Este documento especifica a **Arquitetura Hexagonal (Ports & Adapters)** do ecossistema **Brigadistas** através de diagramas formais **UML (Mermaid)** e tabelas de rastreabilidade separadas para cada sistema.

---

## 1. SISTEMA 1: Coleta de Telemetria, IA & Mapeamento Geográfico (Python + FastAPI)

### 1.1 Diagrama de Componentes UML — Arquitetura Hexagonal (Sistema 1)

```mermaid
graph TB
    subgraph SYS1["🐍 Sistema 1: Ingestão Telemetria & IA"]
        
        subgraph S1_IN["Adapters de Entrada (Inbound)"]
            S1_HTTP["FastAPI Telemetry Controller<br/>[RF-S1-01, RNF-S1-01, RNF-S1-02]"]
            S1_SEC["Rate Limiter & HMAC Auth<br/>[RNF-S1-04, RNF-S1-06]"]
            S1_HEALTH["Observability & Health Probes<br/>[RNF-S1-05]"]
        end

        subgraph S1_PIN["Inbound Ports (Interfaces)"]
            S1_PIN_INGEST["IngestTelemetryPort"]
            S1_PIN_FEEDBACK["RecordFeedbackPort"]
        end

        subgraph S1_CORE["DOMAIN CORE (Regras Puras de Negócio)"]
            S1_SANITIZER["TelemetrySanitizerUseCase<br/>[RF-S1-03]"]
            S1_GEO_MAP["GeoLookupService (S10 -> Lat/Lon)<br/>[RF-S1-02]"]
            S1_AI_CORE["FireRiskEvaluatorUseCase<br/>[RF-S1-04]"]
            S1_FEEDBACK["AlertCategorizerUseCase<br/>[RF-S1-07]"]
        end

        subgraph S1_POUT["Outbound Ports (Interfaces)"]
            S1_POUT_AI["AiModelInferencePort"]
            S1_POUT_NOTIF["EmergencyNotificationPort"]
            S1_POUT_REPO["TelemetryRepositoryPort"]
            S1_POUT_EXP["DataExporterPort"]
        end

        subgraph S1_OUT["Adapters de Saída (Outbound)"]
            S1_ML_ENG["Scikit-Learn ML Adapter<br/>[RF-S1-04]"]
            S1_NOTIF_AD["Push/SMS Emergency Adapter<br/>[RF-S1-05]"]
            S1_REPO_AD["Local OR Brigada Central DB Adapter<br/>[RF-S1-06, RNF-S1-03]"]
            S1_EXP_AD["Raw Data Parquet/CSV Exporter<br/>[RF-S1-08]"]
        end
    end

    S1_SEC --> S1_HTTP
    S1_HTTP --> S1_PIN_INGEST
    S1_PIN_INGEST --> S1_SANITIZER
    S1_SANITIZER --> S1_GEO_MAP
    S1_GEO_MAP --> S1_AI_CORE
    S1_AI_CORE --> S1_POUT_AI
    S1_POUT_AI --> S1_ML_ENG
    S1_AI_CORE --> S1_POUT_NOTIF
    S1_POUT_NOTIF --> S1_NOTIF_AD
    S1_AI_CORE --> S1_POUT_REPO
    S1_POUT_REPO --> S1_REPO_AD
    S1_REPO_AD --> S1_POUT_EXP
    S1_POUT_EXP --> S1_EXP_AD
```

### 1.2 Diagrama de Sequência UML — Fluxo de Ingestão e Processamento (Sistema 1)

```mermaid
sequenceDiagram
    autonumber
    actor Arduino as Sensor Arduino (S10)
    participant Auth as HMAC & RateLimiter<br/>[RNF-S1-04, RNF-S1-06]
    participant Ingest as FastAPI Controller<br/>[RF-S1-01, RNF-S1-01, RNF-S1-02]
    participant Core as FireRiskEvaluator (Core)<br/>[RF-S1-02, RF-S1-03]
    participant ML as Scikit-Learn Adapter<br/>[RF-S1-04]
    participant DB as Telemetry Repo Adapter<br/>[RF-S1-06, RF-S1-08]
    participant Notif as Emergency Notifier<br/>[RF-S1-05]
    actor Brigada as Equipe de Brigadistas

    Arduino->>Auth: 1. POST /telemetry (node_id="S10", temp=38.5, umidade=12%)
    Auth->>Ingest: 2. Payload autenticado e dentro do Rate Limit
    Ingest->>Core: 3. Repassa payload para IngestTelemetryPort
    Core->>Core: 4. Sanitiza dado + Mapeia S10 -> (Lat: -13.4, Lon: -41.3) [RF-S1-02]
    Core->>ML: 5. Solicita classificação de risco para o pacote
    ML-->>Core: 6. Retorna nível de risco: "EMERGÊNCIA DE INCÊNDIO"
    
    par Persistência & Notificação Paralela
        Core->>DB: 7a. Salva leitura bruta com coordenadas resolvidas [RF-S1-08]
        DB-->>Core: 8a. Confirma gravação
    and Notificação de Emergência
        Core->>Notif: 7b. Dispara alerta de alto risco de queimada [RF-S1-05]
        Notif-->>Brigada: 8b. Envia notificação em tempo real para brigadistas
    end

    Ingest-->>Arduino: 9. HTTP 200 OK (Confirmação < 100ms) [RNF-S1-02]

    opt Feedback Loop (Validação em Campo)
        Brigada->>Ingest: 10. POST /alerts/feedback (Confirmado / Falso Positivo) [RF-S1-07]
        Ingest->>Core: 11. Registra categorização real para retreinamento da IA
    end
```

### 1.3 Matriz de Rastreabilidade — Requisitos Funcionais (RF - Sistema 1)

| ID | Nome do Requisito | Componente Arquitetural (UML) | Caminho no Código / Artefato |
| :--- | :--- | :--- | :--- |
| **RF-S1-01** | Ingestão IoT Simplificada | `FastAPI Telemetry Controller` | `telemetry-ai/adapters/http/telemetry_router.py` |
| **RF-S1-02** | Mapeamento Geográfico S10 ➔ Lat/Lon | `GeoLookupService` | `telemetry-ai/domain/services/geo_lookup.py` |
| **RF-S1-03** | Sanitização de Dados | `TelemetrySanitizerUseCase` | `telemetry-ai/domain/use_cases/sanitizer.py` |
| **RF-S1-04** | Motor Preditivo de IA | `FireRiskEvaluatorUseCase` + `Scikit-Learn ML Adapter` | `telemetry-ai/adapters/ml_engine/risk_model.py` |
| **RF-S1-05** | Notificação de Emergência | `Push/SMS Emergency Adapter` | `telemetry-ai/adapters/notifications/emergency.py` |
| **RF-S1-06** | Conector Dashboard Brigadista | `Local OR Brigada Central DB Adapter` | `telemetry-ai/adapters/repository/brigada_db.py` |
| **RF-S1-07** | Categorização Humana (Feedback) | `AlertCategorizerUseCase` | `telemetry-ai/domain/use_cases/feedback.py` |
| **RF-S1-08** | Preservação para Pesquisa & Offloading | `Raw Data Parquet/CSV Exporter` | `telemetry-ai/adapters/exporter/raw_exporter.py` |

### 1.4 Matriz de Rastreabilidade — Requisitos Não-Funcionais (RNF - Sistema 1)

| ID | Nome do Requisito | Componente Arquitetural (UML) | Caminho no Código / Artefato |
| :--- | :--- | :--- | :--- |
| **RNF-S1-01** | Ingestão Assíncrona | `FastAPI Async Handlers` | `telemetry-ai/main.py` |
| **RNF-S1-02** | Resposta < 100ms | `Non-blocking Async Endpoints` | `telemetry-ai/adapters/http/telemetry_router.py` |
| **RNF-S1-03** | Resiliência Rural / Buffering | `Idempotent Ingestion Handler` | `telemetry-ai/domain/use_cases/sanitizer.py` |
| **RNF-S1-04** | Autenticação HMAC | `HMAC Security Middleware` | `telemetry-ai/adapters/http/auth_middleware.py` |
| **RNF-S1-05** | Health Check / Observabilidade | `Observability & Health Probes` | `telemetry-ai/adapters/http/health_router.py` |
| **RNF-S1-06** | Rate Limiting / DoS | `Rate Limiter Middleware` | `telemetry-ai/adapters/http/rate_limit.py` |

---

## 2. SISTEMA 2: Moradores & Recompensas Web3 (TypeScript + Solidity)

### 2.1 Diagrama de Componentes UML — Arquitetura Hexagonal (Sistema 2)

```mermaid
graph TB
    subgraph SYS2["⚡ Sistema 2: Moradores & Recompensas Web3"]
        
        subgraph S2_IN["Adapters de Entrada (Inbound)"]
            S2_HTTP["Fastify Resident Controller<br/>[RF-S2-01, RF-S2-05]"]
        end

        subgraph S2_PIN["Inbound Ports (Interfaces)"]
            S2_PIN_RESIDENT["ManageResidentPort"]
            S2_PIN_REWARD["DistributeMonthlyRewardPort"]
        end

        subgraph S2_CORE["DOMAIN CORE (Regras Puras de Negócio)"]
            S2_MAPPER["ResidentSensorMapperUseCase<br/>[RF-S2-02]"]
            S2_CALC["MonthlyRewardCalculatorUseCase<br/>[RF-S2-03, RNF-S2-03]"]
        end

        subgraph S2_POUT["Outbound Ports (Interfaces)"]
            S2_POUT_DB["ResidentRepositoryPort"]
            S2_POUT_CHAIN["BlockchainTransferPort"]
        end

        subgraph S2_OUT["Adapters de Saída (Outbound)"]
            S2_DB_AD["TypeScript Postgres/Drizzle Adapter<br/>[RF-S2-01]"]
            S2_WEB3_AD["Viem / Celo Network Client<br/>[RF-S2-04, RNF-S2-01]"]
            S2_CONTRACT["Solidity Celo Contract (Pausable)<br/>[RF-S2-04, RF-S2-06, RNF-S2-02]"]
        end
    end

    S2_HTTP --> S2_PIN_RESIDENT
    S2_PIN_RESIDENT --> S2_MAPPER
    S2_MAPPER --> S2_CALC
    S2_CALC --> S2_POUT_DB
    S2_POUT_DB --> S2_DB_AD
    S2_CALC --> S2_POUT_CHAIN
    S2_POUT_CHAIN --> S2_WEB3_AD
    S2_WEB3_AD --> S2_CONTRACT
```

### 2.2 Diagrama de Sequência UML — Fluxo de Cadastro e Transferência Web3 (Sistema 2)

```mermaid
sequenceDiagram
    autonumber
    actor Morador as Morador / Admin
    participant HTTP as Fastify Controller<br/>[RF-S2-01, RF-S2-05]
    participant Core as MonthlyRewardCalculator (Core)<br/>[RF-S2-02, RF-S2-03]
    participant DB as Resident Repo Adapter<br/>[RF-S2-01]
    participant Viem as Viem Celo Client<br/>[RF-S2-04, RNF-S2-01]
    participant Contract as Celo Reward Contract.sol<br/>[RF-S2-04, RF-S2-06, RNF-S2-02]
    actor Celo as Blockchain Celo Network

    Morador->>HTTP: 1. POST /residents (nome="João", wallet="0x123...", node_id="S10")
    HTTP->>Core: 2. Envia dados via ManageResidentPort
    Core->>DB: 3. Salva vinculo Morador x Sensor S10 [RF-S2-02]
    DB-->>Core: 4. Confirma cadastro do morador

    note over Morador, Celo: Ciclo Mensal de Distribuição de Recompensa Fixa

    Morador->>HTTP: 5. POST /rewards/distribute-monthly (month="2026-08")
    HTTP->>Core: 6. Aciona DistributeMonthlyRewardPort
    Core->>Core: 7. Valida estações ativas e recupera carteira 0x123... [RF-S2-03]
    Core->>Viem: 8. Solicita transferência de tokens para 0x123... [RF-S2-04]
    Viem->>Contract: 9. Executa `transferReward(0x123..., amount)` no Smart Contract
    Contract->>Celo: 10. Transmite transação assinada para a rede Celo
    Celo-->>Contract: 11. Confirmação do bloco gravado na Celo
    Contract-->>Viem: 12. Retorna Tx Hash (0xabc...)
    Viem-->>Core: 13. Sucesso na transferência Web3
    Core->>DB: 14. Registra histórico de repasse mensal efetuado [RF-S2-05]
    HTTP-->>Morador: 15. HTTP 200 OK (Tx Hash gravado)
```

### 2.3 Matriz de Rastreabilidade — Requisitos Funcionais (RF - Sistema 2)

| ID | Nome do Requisito | Componente Arquitetural (UML) | Caminho no Código / Artefato |
| :--- | :--- | :--- | :--- |
| **RF-S2-01** | Cadastro Morador + MetaMask | `Fastify Resident Controller` + `DB Adapter` | `rewards-web3/src/adapters/http/resident_routes.ts` |
| **RF-S2-02** | Vinculação Morador x Sensor | `ResidentSensorMapperUseCase` | `rewards-web3/src/domain/use_cases/mapper.ts` |
| **RF-S2-03** | Recompensa Fixa Mensal | `MonthlyRewardCalculatorUseCase` | `rewards-web3/src/domain/use_cases/calculator.ts` |
| **RF-S2-04** | Smart Contract Celo Transfer | `Solidity Celo Contract` + `Viem Client` | `rewards-web3/contracts/src/CeloReward.sol` |
| **RF-S2-05** | Extrato & Status da Estação | `Fastify Resident Controller` | `rewards-web3/src/adapters/http/dashboard_routes.ts` |
| **RF-S2-06** | Circuit Breaker (Pausable) | `Solidity Celo Contract (OpenZeppelin)` | `rewards-web3/contracts/src/CeloReward.sol` |

### 2.4 Matriz de Rastreabilidade — Requisitos Não-Funcionais (RNF - Sistema 2)

| ID | Nome do Requisito | Componente Arquitetural (UML) | Caminho no Código / Artefato |
| :--- | :--- | :--- | :--- |
| **RNF-S2-01** | Web3 Direta MVP (MetaMask) | `Viem Celo Adapter` | `rewards-web3/src/adapters/web3/viem_client.ts` |
| **RNF-S2-02** | Testes com Foundry | `Foundry Forge Suite` | `rewards-web3/contracts/test/CeloReward.t.sol` |
| **RNF-S2-03** | Arquitetura Hexagonal Strict | `TypeScript Domain Core` | `rewards-web3/src/domain/` |

---

## 3. INFRAESTRUTURA GLOBAL & DEPLOY

### 3.1 Matriz de Rastreabilidade — Requisitos Não-Funcionais Globais

| ID | Nome do Requisito | Artefato de Infraestrutura | Descrição / Comando |
| :--- | :--- | :--- | :--- |
| **RNF-GLOBAL-01** | Containerização Docker | `docker-compose.yml`, `telemetry-ai/Dockerfile`, `rewards-web3/Dockerfile` | Subir serviços com `docker compose up` |
| **RNF-GLOBAL-02** | Deploy Reprodutível & `.env` | `.env.example`, `config.py`, `environment.ts` | Configuração isolada por variáveis de ambiente |
