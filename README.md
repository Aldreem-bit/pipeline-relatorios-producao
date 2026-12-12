# FLUXO SISTEMA INTERNO + MOVER PLANILHAS DE PRODUÇÃO — demo

Versão demonstrativa (sanitizada) de um pipeline de automação em Python que roda diariamente em produção: coleta relatórios de produção e paradas de um sistema interno (via Playwright), arquiva por ano/mês e sincroniza planilhas de produção entre pastas de rede.

> Demonstração pública do projeto original, em uso diário numa indústria. Credenciais, URLs internas, nomes de empresa/unidade e caminhos de rede foram substituídos por exemplos genéricos. A lógica e a estrutura foram preservadas.

## O que o pipeline faz

1. **Configuração (célula 1):** mapeia origens/destinos e aplica a regra do **4º dia útil** — até o 4º dia útil do mês, o mês anterior também é processado.
2. **Automação com Playwright (célula 2), em dois ciclos:**
   - **Ciclo 1 — relatórios gerais:** solicita Produção e Paradas do dia 1º até o dia anterior (e do mês anterior inteiro, se dentro do prazo); aguarda o processamento no servidor, identifica os relatórios novos pelo RID (deduplicação) e arquiva como CSV.
   - **Ciclo 2 — planta específica:** na segunda-feira usa a janela sexta→domingo; nos demais dias, só o dia anterior; distribui os CSVs para as pastas das 3 categorias (BISCOITO, MASSAS, WAFER).
3. **Sincronização (célula 3):** copia as planilhas de produção do mês atual (origem A) e do mês anterior (origem B, se dentro do prazo) para dois destinos, e copia o histórico mensal para a pasta local.

## Arquivos

- `Fluxo_Planilha_Producao_demo.ipynb` — notebook demonstrativo (3 células)
- `dados_exemplo/` — CSVs de exemplo no formato dos relatórios
- `.env.example` — variáveis de ambiente para as credenciais
- `requirements.txt` — dependências

## Como adaptar

1. Copie `.env.example` para `.env` e preencha `SISTEMA_USERNAME` e `SISTEMA_PASSWORD` (nunca fixe senha no código).
2. Ajuste URLs e caminhos no bloco de configuração da célula 1.
3. `pip install -r requirements.txt` e `playwright install`.

## Tecnologias

Python 3.13 · Playwright (Edge) · Selenium (import legado no original, mantido aqui para fidelidade) · `shutil`/`zipfile` · `asyncio` + `ThreadPoolExecutor`.

## O que foi anonimizado

Senha e usuário corporativo (agora via variáveis de ambiente) · URL interna do sistema · razão social e marca da empresa · código da unidade e da planta · caminhos de rede e pastas corporativas · nomes das planilhas internas.

## Limites (honestidade)

- O notebook original roda no **Windows** (caminhos, Edge, `taskkill`).
- O projeto **não mede economia de tempo** — nenhum número de horas economizadas é afirmado.
- O agendamento/disparo (Power Automate, no original) não faz parte do notebook.
- O demo não se conecta a nenhum sistema real: sem credenciais e URLs válidas, as células de automação não executam — a intenção é mostrar a estrutura e a lógica.

---
*English: sanitized demo of a daily Python/Playwright pipeline that collects production and downtime reports from an internal system, archives them by year/month and syncs spreadsheets across network folders. Credentials, internal URLs, company/unit names and network paths were replaced with generic placeholders.*
