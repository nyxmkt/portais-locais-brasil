# Padrão Técnico Agent-Native e Resultados na Busca por IA

Os 18 portais da rede operam com a mesma especificação aberta de descoberta para buscadores tradicionais e agentes de inteligência artificial (ChatGPT, Gemini, Claude, Perplexity):

1. **Negociação de conteúdo (`Accept: text/markdown`):** requisições com `Accept: text/markdown` na raiz retornam o manifesto `/llms.txt` em `text/markdown; charset=utf-8` com `Vary: Accept`.
2. **Cabeçalhos RFC 8288 `Link`:** anunciam `rel="describedby"` (`/llms.txt`) e `rel="sitemap"` (`/sitemap.xml`).
3. **Sinalização explícita em `/robots.txt`:** `Content-Signal: search=yes, ai-input=yes, ai-train=yes` e permissões claras para `OAI-SearchBot`, `ChatGPT-User`, `ClaudeBot`, `PerplexityBot` e `Google-Extended`.
4. **Cartão de servidor MCP (`/.well-known/mcp/server-card.json`):** segue SEP-1649 listando recursos estruturados e ferramentas declarativas.
5. **WebMCP no navegador:** registro nativo via `navigator.modelContext.registerTool` para consulta de acervos.

## Indicadores observados (Nov–Dez/2026)
- **Rede total (Google Brasil, 30 dias):** 70.069 cliques (+130% vs período anterior), 4,7 milhões de impressões e 32.912 termos na Página 1.
- **Participação da busca generativa (`scope=generativeAi`):** entre 20% e 27% dos cliques orgânicos em guias estruturados como [Lago Corumbá](https://lagocorumba.com/) (27,1%), [Aceleracionismo.org](https://aceleracionismo.org/blog/o-que-e-aceleracionismo/) (25,0%), [TV Parque](https://tvparque.com/o-que-fazer/) (22,8%), [Qual a Boa em Brasília](https://qualaboaembrasilia.com.br/) (21,9%) e [Brasília Indica](https://brasiliaindica.com/agenda/) (20,7%).
- **Destaque vertical em games:** [Capital Gamer](https://capitalgamer.com.br/) saltou +738% em cliques mensais com guias técnicos e a ferramenta [Meu PC roda GTA 6?](https://capitalgamer.com.br/gta-6/meu-pc-roda/).
