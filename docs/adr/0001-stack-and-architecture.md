# 🏛️ ADR 0001: Separação em 2 Sistemas Independentes e Seleção da Stack Técnica

- **Status**: Aprovado
- **Data**: 16 de Agosto de 2026
- **Decisores**: João Spinola Falcão & Supervisor Residente (Assistente IA de Engenharia)

---

## 1. Contexto e Decisão Arquitetural

Para atender aos Requisitos Funcionais e Não-Funcionais do projeto **Brigadistas** (Ibicoara - Chapada Diamantina), o ecossistema foi dividido em **2 Sistemas totalmente independentes e desacoplados**, ajustados ao escopo do MVP:

### 📦 Sistema 1: Coleta de Dados IoT, Análise Preditiva de IA & Mapeamento Geográfico
- **Linguagem / Framework**: **Python 3.11+ com FastAPI**
- **IA & Análise de Séries Temporais**: **Pandas, NumPy, Scikit-Learn**
- **Escopo**: Ingestão assíncrona dos sensores Arduinos, mapeamento geográfico por ID (`S10` ➔ `Lat/Lon`), inferência de risco de queimada por IA, notificação de emergência e alimentação desacoplada do dashboard dos brigadistas.

### 💰 Sistema 2: Cadastro de Moradores & Recompensa Fixa Mensal (MVP Web3)
- **Linguagem / Framework**: **TypeScript com Node.js (Fastify)**
- **Smart Contracts / Blockchain**: **Solidity na Celo Network (desenvolvimento com Foundry)**
- **Bibliotecas Web3**: **Viem / Ethers.js (com padrões OpenZeppelin)**
- **Escopo**: Cadastro de moradores com carteira Web3 (MetaMask/EVM), gestão de repasse fixo mensal por estação hospedada ativa e Smart Contracts em Celo.

---

## 2. Comunicação entre os Sistemas

A comunicação entre o **Sistema 1** e o **Sistema 2** ocorre de forma totalmente desacoplada:
- O **Sistema 1** atua na ingestão e IA de dados de telemetria.
- O **Sistema 2** gerencia a listagem de sensores atrelados a moradores para a execução do repasse mensal de incentivo.

---

## 3. Justificativas Detalhadas da Stack (Alinhamento com Padrões de Big Techs)

Cada tecnologia do ecossistema foi escolhida por ser a solução "meta" (padrão ouro) da indústria global:

### 🐍 3.1 Python 3.11+ & FastAPI (Sistema 1)
- **Quem usa no mercado**: **Uber, Netflix, Microsoft, Meta**.
- **Motivo da Escolha**:
  - **Performance Assíncrona**: O FastAPI combina a simplicidade do Python com execução assíncrona (`asyncio`) e validação de dados em nível de binário Rust (`pydantic-core`), atingindo throughput equivalente a Node.js/Go em ingestão de APIs.
  - **Integração Direta com IA**: Como a IA de classificação de risco de queimada é desenvolvida em Python (`scikit-learn`, `pandas`), o FastAPI permite rodar a inferência diretamente na mesma memória da API, sem overhead de serialização entre linguagens distintas.

### ⚡ 3.2 Node.js, TypeScript, Fastify & Viem (Sistema 2)
- **Quem usa no mercado**: **Vercel, GitHub/Microsoft, Coinbase, Uniswap**.
- **Motivo da Escolha**:
  - **TypeScript**: Padrão compulsório nos repositórios enterprise para garantir tipagem estática e eliminar erros de runtime.
  - **Fastify**: Mantido pela OpenJS Foundation, oferece performance de I/O **até 4x superior ao Express clássico**.
  - **Viem**: Substituiu a antiga `ethers.js` como a biblioteca Web3 referência do mercado. Desenvolvida em TypeScript puro pela *wevm*, é utilizada pela Coinbase e Uniswap por ser ultraleve, modular e imune a falhas de tipagem.

### 🛡️ 3.3 Solidity, Foundry, Celo Network & OpenZeppelin (Smart Contracts)
- **Quem usa no mercado**: **Paradigm, Uniswap v4, Aave, Chainlink, MakerDAO, Celo Foundation**.
- **Motivo da Escolha**:
  - **Foundry (`forge` & `anvil`)**: Escrevemos e rodamos testes automatizados dos Smart Contracts diretamente em Solidity com velocidade **até 100x maior** que o antigo Hardhat. É o ambiente exigido pelas maiores empresas de auditoria de segurança do mundo.
  - **OpenZeppelin Contracts**: Biblioteca de segurança auditada usada na implementação do padrão `Pausable` (Circuit Breaker de emergência).
  - **Celo Network**: Blockchain EVM com foco em sustentabilidade e financiamento regenerativo (*ReFi*). Possui taxas de transação irrisórias (frações de centavos) e finalização de bloco em segundos, perfeita para micropagamentos comunitários.

### 🏛️ 3.4 Arquitetura Hexagonal & Práticas de Engenharia
- **Quem usa no mercado**: **Amazon, Shopify, ThoughtWorks, Kubernetes (CNCF)**.
- **Motivo da Escolha**:
  - **Arquitetura Hexagonal (*Ports & Adapters*)**: Garante o isolamento total da regra de negócio. Se amanhã for necessário trocar a base de dados ou enviar os dados diretamente para a base central dos brigadistas, basta alterar 1 adaptador de saída sem alterar o código do core.
  - **ADRs (*Architecture Decision Records*)**: Formato oficial recomendado pelo *ThoughtWorks Technology Radar* para documentação e histórico de decisões arquiteturais.
