# 🏛️ ADR 0001: Separação em 2 Sistemas Independentes e Seleção de Stacks (Escopo MVP)

- **Status**: Aprovado (Atualizado)
- **Data**: 16 de Agosto de 2026
- **Decisores**: João Spinola Falcão & Supervisor Residente

---

## 1. Contexto e Decisão Arquitetural

Para atender aos Requisitos Funcionais e Não-Funcionais do projeto **Brigadistas** (Ibicoara - Chapada Diamantina), o ecossistema é dividido em **2 Sistemas totalmente independentes e desacoplados**, ajustados para o escopo enxuto e eficiente do MVP:

### 📦 Sistema 1: Coleta de Dados IoT, Análise Preditiva de IA & Mapeamento Geográfico
- **Linguagem / Framework**: **Python 3.11+ com FastAPI**
- **IA & Análise de Séries Temporais**: **Pandas, NumPy, Scikit-Learn**
- **Escopo do MVP**:
  1. Ingestão assíncrona de telemetria enviada pelos sensores Arduinos com payload simplificado: `node_id`, `temperatura`, `umidade` e `timestamp`.
  2. Mapeamento geográfico interno vinculando o `node_id` (ex: `S10`) a coordenadas fixas (`latitude`, `longitude`, `zona`), liberando o Arduino da necessidade de enviar GPS.
  3. Execução de modelo de IA para calcular a probabilidade e o risco de queimada/incêndio florestal.
  4. Disparo de notificações de emergência para a equipe local.
  5. Alimentação do banco de dados/dashboard parceiro dos brigadistas (via adaptador desacoplado) com coordenadas resolvidas.

### 💰 Sistema 2: Cadastro de Moradores & Recompensa Fixa Mensal (MVP Web3)
- **Linguagem / Framework**: **TypeScript com Node.js (Fastify)**
- **Smart Contracts / Blockchain**: **Solidity na Celo Network (desenvolvimento com Foundry)**
- **Bibliotecas Web3**: **Viem / Ethers.js**
- **Escopo do MVP**:
  1. Cadastro de moradores vinculando seu endereço de **carteira Web3 (MetaMask/EVM)** ao ID do sensor sob sua responsabilidade.
  2. Regra de recompensa simplificada no MVP de **valor fixo mensal** por estação hospedada ativa (ex: repasse mensal fixo por morador), sem cálculo complexo de uptime na Fase 1.
  3. Transferência/Claim das recompensas em tokens via Smart Contract em Celo para a carteira MetaMask cadastrada.
  4. *Nota*: Abstração de contas, custódia e pagamentos via PIX ficam postergados para a Fase 2 (pós-MVP), alinhados com patrocinadores futuros.

---

## 2. Comunicação entre os Sistemas

A comunicação entre o **Sistema 1** e o **Sistema 2** ocorre de forma totalmente desacoplada:
- O **Sistema 1** atua na ingestão e IA de dados de telemetria.
- O **Sistema 2** gerencia a listagem de sensores atrelados a moradores para a execução do repasse mensal de incentivo.
