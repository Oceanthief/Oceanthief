### Victor Ramos — Data & Business Analytics

Juiz de Fora, MG · na contabilidade desde 2019 · contador com CRC-MG ativo

Transformo dados de negócio em análises e automações com **SQL, Python e Power BI**.
Antes de analisar um número financeiro, eu já o produzia: sei de onde ele vem e onde ele quebra.

**Agora, no escritório: agentes para o fechamento contábil**

No escritório de contabilidade onde trabalho, estou construindo agentes (Python + Claude Code)
que fazem a importação bancária de cada empresa da carteira:

- leem o extrato em PDF (com OCR quando ele vem em imagem) ou em Excel e conferem cada linha pelo saldo corrido;
- conciliam o extrato com os relatórios do cliente e classificam só com regras aprovadas pela contadora sênior;
- o que não tem regra vira pendência e bloqueia o arquivo: nenhuma conta é adivinhada;
- geram o TXT de importação do ERP e aprendem com os ajustes, comparando o que entregaram com o razão corrigido.

Na primeira empresa em produção, a importação bancária do mês caiu de cerca de **2 dias para 30 minutos** (nov/2026).
Outras duas estão em validação, e o próximo passo é levar os agentes ao resto da carteira.
O código é privado porque roda com dados de clientes.

**Projetos**

| Projeto | Estágio | O que mostra |
|---|---|---|
| [The Oceanthief Run](https://oceanthief.github.io/oceanthief-run/) · [código](https://github.com/Oceanthief/oceanthief-run) | no ar | Meu site de corrida, atualizado cerca de 1 minuto depois de cada treino: webhook do Strava → Cloudflare Worker → GitHub Actions, sem servidor e sem banco |
| [I Got It](https://i-got-it-eosin.vercel.app) | no ar · nova rodada de melhorias em construção | Busca de música por trecho de letra, com karaokê sincronizado e discografias: React, TypeScript e cache em duas camadas (código privado) |
| [Lugora](https://lugora-nine.vercel.app) · [código](https://github.com/Oceanthief/lugora) | em construção | App para guardar no mapa os lugares que você visita: Next.js, Supabase/PostGIS e uma base de lugares tratada com DuckDB |
| Little Atlas | em construção | App privado da família, para registrar em segundos notas, fotos e saúde: PWA com Cloudflare Workers, D1 e R2, digital ao abrir, fila que funciona sem internet e avisos discretos na tela bloqueada (código privado) |

**Onde mais**
[Portfólio](https://oceanthief.github.io/victor-ramos-site/) ·
[Datasets no Kaggle](https://www.kaggle.com/ramostherunning) ·
[LinkedIn](https://www.linkedin.com/in/victor-ramos-alves-de-matos/)

<sub>EN — Data & Business Analytics from Brazil. In accounting since 2019, now turning business data into
analysis and automation with SQL, Python and Power BI. At the accounting firm where I work, I'm building agents
that turn bank statements into ERP-ready entries, using only rules a senior accountant has approved: for the first
company in production, a month's bank import went from about 2 days to 30 minutes.
[Portfolio (English)](https://oceanthief.github.io/victor-ramos-site/en/)</sub>
