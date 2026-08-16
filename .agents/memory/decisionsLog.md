# 📋 Log de Decisões Técnicas — brigadistas

- **14/08/2026**: Inicializado o Supervisor Residente do brigadistas. Definida a exigência de Arquitetura Hexagonal/Ports & Adapters ultra-modular.
- **14/08/2026**: Batido o martelo na Stack Técnica e divisão em 2 Sistemas Desacoplados (ADR 0001).
- **16/08/2026**: Requisitos e ADR atualizados com a divisão formal em 2 Sistemas Independentes.
- **16/08/2026 (Simplificação MVP)**:
  - **Sistema 1**: Payload do Arduino enxuto (`node_id`, `temperatura`, `umidade`, `timestamp`). Mapeamento geográfico feito pelo backend (ex: `S10` ➔ `Lat X, Lon Y`). Suporte total a envios assíncronos/desincronizados dos sensores.
  - **Sistema 2**: Cadastro de morador com carteira MetaMask direta no MVP. Recompensa mensal fixa por estação hospedada (ex: repasse mensal simples). Abstrações de PIX/custódia reservadas para a Fase 2 (pós-MVP).
