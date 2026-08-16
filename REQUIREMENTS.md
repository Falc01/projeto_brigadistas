# 📐 Documento de Requisitos — Projeto Brigadistas (Ibicoara - Chapada Diamantina)

Este documento define formalmente os **Requisitos Funcionais (RF)** e **Requisitos Não-Funcionais (RNF)** do projeto **Brigadistas**, alinhado ao padrão de especificação de grandes projetos do GitHub e empresas globais de IoT/Web3 (CNCF, OpenZeppelin, AWS IoT Core).

---

## 1. Visão Geral da Arquitetura em 2 Sistemas

O ecossistema é dividido em dois sistemas especializados e desacoplados:

```mermaid
graph TD
    subgraph S1["Sistema 1: Ingestão Telemetria & IA (Python + FastAPI)"]
        S1_Arduino["Arduinos / Sensores IoT"] -->|Telemetria Assíncrona| S1_Ingest["FastAPI Ingestion"]
        S1_Geo["Lookup Geográfico S10 -> Lat/Lon"] --> S1_Ingest
        S1_Ingest --> S1_IA["Engine de IA / Previsão Risco"]
        S1_IA --> S1_Alert["Notificação Emergência"]
        S1_IA --> S1_Dash["Adapter Dashboard Brigadistas"]
    end

    subgraph S2["Sistema 2: Moradores & Recompensas Web3 MVP (TypeScript + Solidity)"]
        S2_Admin["Morador / Admin"] -->|Cadastro + Endereço MetaMask| S2_API["API TypeScript / Fastify"]
        S2_API --> S2_Dist["Recompensa Fixa Mensal"]
        S2_API --> S2_Contract["Smart Contract Celo (Pausable/OpenZeppelin)"]
    end
```

---

## 2. SISTEMA 1: Coleta de Telemetria, IA & Mapeamento Geográfico

**Foco**: Receber leituras simplificadas dos Arduinos, vincular localização por ID, processar risco via IA e alimentar o dashboard dos brigadistas.  
**Stack Definida**: **Python 3.11+ (FastAPI + Scikit-Learn/Pandas)**

### 2.1 Requisitos Funcionais (RF - Sistema 1)

| ID | Nome | Descrição | Prioridade |
| :--- | :--- | :--- | :--- |
| **RF-S1-01** | Ingestão de Telemetria IoT Simplificada | Endpoint REST FastAPI para receber payloads dos sensores contendo apenas `node_id`, `temperatura`, `umidade` e `timestamp`. | **Alta** |
| **RF-S1-02** | Mapeamento Geográfico por ID de Sensor | Mapeamento interno entre o ID do sensor (ex: `S10`) e sua posição geográfica fixa (`latitude`, `longitude`, `localidade/zona` em Ibicoara). | **Alta** |
| **RF-S1-03** | Validação & Sanitização de Dados | Validar a integridade da payload do sensor e descartar leituras corrompidas ou fisicamente impossíveis. | **Alta** |
| **RF-S1-04** | Motor de Análise Preditiva por IA | Processar as séries temporais de telemetria no modelo de IA para calcular a probabilidade e o nível de risco de incêndio florestal (Sem Risco, Alerta, Emergência). | **Alta** |
| **RF-S1-05** | Disparo de Notificações de Emergência | Emitir alertas em tempo real para a equipe local quando a IA identificar padrões de alto risco de queimada. | **Alta** |
| **RF-S1-06** | Adaptador de Saída para Dashboard Brigadista | Disponibilizar conector desacoplado (Port/Adapter) para enviar medições com localização resolvida (`lat`/`lon`) e alertas para o dashboard da brigada. | **Alta** |
| **RF-S1-07** | Verificação Humana & Categorização de Alertas | Registrar o retorno (*feedback loop*) da equipe de campo que confirma ou reclassifica o evento (Falso Positivo, Queimada Controlada, Incêndio Ativo). | **Média** |
| **RF-S1-08** | **Preservação Integral para Pesquisa & Offloading** | Manter 100% do histórico bruto de medições sem perdas para estudos científicos e permitir exportação/sincronização contínua com a base dos brigadistas. | **Alta** |

### 2.2 Requisitos Não-Funcionais (RNF - Sistema 1)

| ID | Nome | Descrição | Critério de Aceite |
| :--- | :--- | :--- | :--- |
| **RNF-S1-01** | **Ingestão Totalmente Assíncrona & Desincronizada** | O sistema deve estar preparado para receber dados de sensores enviando de maneira assíncrona, em intervalos arbitrários ou desordenados. | Tratamento independente por payload, sem janelas de tempo rígidas. |
| **RNF-S1-02** | **Baixa Latência na Ingestão** | O endpoint FastAPI de telemetria deve responder a pacotes dos Arduinos com extrema agilidade. | Resposta de confirmação HTTP em < 100ms. |
| **RNF-S1-03** | **Resiliência Rural / Buffering** | Aceitar lotes de dados represados caso o Arduino fique temporariamente offline e reconecte. | Idempotência e suporte a envio em rajada. |
| **RNF-S1-04** | **Segurança de Origem do Sensor** | Autenticação por token/HMAC nos payloads dos Arduinos para impedir injeções maliciosas de telemetria. | Rejeição imediata de payloads não assinados. |
| **RNF-S1-05** | **Observabilidade & Health Check** | Endpoints de inspeção de saúde (`/health`, `/ready`) e métricas operacionais para monitoramento de disponibilidade da API e do modelo de IA. | Retorno HTTP 200 OK com métricas em tempo real. |
| **RNF-S1-06** | **Rate Limiting & Proteção contra DoS** | Controle de taxa de requisições por IP/Sensor para proteger os endpoints de ingestão contra ataques de sobrecarga. | Bloqueio automático de requisições excessivas fora da janela. |

---

## 3. SISTEMA 2: Cadastro de Moradores & Recompensa Fixa Mensal (MVP Web3)

**Foco**: Cadastrar moradores com endereço de carteira Web3 (MetaMask) e operacionalizar a distribuição de uma **recompensa fixa mensal** por estação hospedada ativa.  
**Stack Definida**: **TypeScript (Node.js / Fastify) + Solidity (Celo Network via Foundry)**

### 3.1 Requisitos Funcionais (RF - Sistema 2 - Fase 1 MVP)

| ID | Nome | Descrição | Prioridade |
| :--- | :--- | :--- | :--- |
| **RF-S2-01** | Cadastro de Moradores & Carteira MetaMask | Permitir o cadastro do morador responsável, incluindo nome, contato e o **endereço público de carteira Web3 (MetaMask/EVM)**. | **Alta** |
| **RF-S2-02** | Vinculação Morador x ID do Sensor | Associar o morador cadastrado ao ID do nó de sensor sob sua responsabilidade (ex: Morador João ➔ Sensor `S10`). | **Alta** |
| **RF-S2-03** | Recompensa Fixa Mensal (MVP) | Gerenciar um modelo de recompensa simplificado de valor fixo mensal por estação hospedada ativa. | **Alta** |
| **RF-S2-04** | Smart Contract de Transferência em Celo | Executar a liberação/transferência das recompensas mensais através de contrato inteligente Solidity na Celo para o endereço MetaMask do morador. | **Alta** |
| **RF-S2-05** | Consulta do Status da Estação & Recompensas | Disponibilizar endpoint/painel simples onde o morador ou admin consulta a lista de sensores associados e o histórico de repasses efetuados. | **Média** |
| **RF-S2-06** | **Pausa de Emergência (*Circuit Breaker / Emergency Stop*)** | Mecanismo de segurança nos Smart Contracts Solidity que permite ao admin pausar transferências de tokens em caso de anomalia identificada. | Implementação do padrão `Pausable` (OpenZeppelin). |

### 3.2 Requisitos Não-Funcionais (RNF - Sistema 2 - Fase 1 MVP)

| ID | Nome | Descrição | Critério de Aceite |
| :--- | :--- | :--- | :--- |
| **RNF-S2-01** | **Integração Web3 Direta no MVP (MetaMask)** | No MVP, o envio de recompensas ocorrerá diretamente para carteiras Web3 (MetaMask/EVM em Celo). | Execução de transferência para carteira EVM cadastrada. |
| **RNF-S2-02** | **Testabilidade Local com Foundry** | Todos os contratos Solidity de recompensa devem possuir 100% de testes automatizados com Foundry. | Testes de `forge test` executando localmente sem falhas. |
| **RNF-S2-03** | **Arquitetura Hexagonal Strict** | A regra de repasse mensal do morador deve ser isolada da biblioteca de blockchain. | Troca do SDK/versão de contrato sem afetar a regra de negócio. |

---

## 4. Requisitos de Infraestrutura & Deploy Global

| ID | Nome | Descrição | Critério de Aceite |
| :--- | :--- | :--- | :--- |
| **RNF-GLOBAL-01** | **Containerização com Docker** | Empacotamento dos 2 sistemas em containers Docker isolados com orquestração via `docker-compose`. | Subir toda a infraestrutura com 1 único comando `docker compose up`. |
| **RNF-GLOBAL-02** | **Deploy Reprodutível & Variáveis de Ambiente** | Configuração 100% via arquivos `.env` para garantir portabilidade entre ambientes de desenvolvimento, teste e produção. | Zero valores fixos (*hardcoded*) de chaves, portas ou bancos no código. |

---

## 5. Requisitos Adicionais para a FASE 2 (Pós-MVP)

Estes requisitos serão implementados após a validação do MVP e o alinhamento com os patrocinadores monetários do programa de incentivo comunitário.

### 5.1 Requisitos Funcionais Adicionais (Fase 2)

| ID | Nome | Descrição | Motivo do Adiamento |
| :--- | :--- | :--- | :--- |
| **RF-F2-01** | Abstração de Carteiras Web3 (*Account Abstraction*) | Custódia/carteira simplificada gerenciada pela plataforma para moradores rurais. | Aguarda definição dos parceiros de infraestrutura monetária. |
| **RF-F2-02** | Liquidação & Payout Automático via PIX | Conversão automática dos tokens para BRL e envio direto via PIX. | Requer integração com Gateway de Pagamento / Off-ramp parceiro. |
| **RF-F2-03** | Motor Avançado de Pontuação por Uptime | Cálculo dinâmico da recompensa baseado no % de disponibilidade das leituras no mês. | Simplificado para recompensa fixa mensal no MVP. |
| **RF-F2-04** | Portal de Gestão de Patrocinadores Monetários | Módulo para cadastro e alocação de fundos vindos de ONGs e empresas parceiras. | Depende da captação de patrocinadores na Fase 2. |

### 5.2 Requisitos Não-Funcionais Adicionais (Fase 2)

| ID | Nome | Descrição | Critério de Aceite |
| :--- | :--- | :--- | :--- |
| **RNF-F2-01** | **UX Rural Sem Fricção Web3** | O morador rural não precisará manipular chaves privadas, sementes ou pagar taxas de gás. | Morador interage apenas com saldo em BRL/PIX. |
| **RNF-F2-02** | **Agregação de Transações (*Batching / Merkle Proofs*)** | Execução de claims e repasses em lote na Celo para minimizar os custos de gás da plataforma. | Execução consolidada de pagamentos em 1 transação. |
