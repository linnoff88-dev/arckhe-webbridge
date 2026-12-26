# WebBridge

[![WebBridge: um caminho só para os seus agentes lerem a web](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-webbridge/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

Os seus agentes de IA leem a web por um caminho só, e a página que um já leu o outro pega pronta do cache, sem baixar de
novo. O WebBridge é um programa que roda no seu computador, para quem usa mais de um agente de IA para pesquisar. Ele
entrega o texto principal de uma página e lista as páginas que um site publica. É a versão 1.0.0: não busca na internet e
não abre navegador. Precisa de Python 3.10 ou mais novo.

## 📖 Guia de uso

Guia completo, sem nada técnico: **https://linnoff88-dev.github.io/arckhe-webbridge/guia/**

Construir do zero: [PLAYBOOK.md](PLAYBOOK.md)

## Peça para a sua IA

```text
Leia o repositório https://github.com/linnoff88-dev/arckhe-webbridge (o README e o código em webbridge/). Me explique em linguagem
simples o que o WebBridge faz e o que ainda não faz. Não instale nem mude nada antes do meu sim. Com o meu sim: baixe o
kit numa pasta minha, instale num ambiente separado, rode os testes e me mostre que passaram. Depois me diga como
registrar o WebBridge como servidor MCP em cada agente que eu uso e só altere a configuração com o meu sim. Para conferir,
leia a mesma página duas vezes e me mostre que a segunda veio do cache.
```

## Quanto custa

O WebBridge é grátis e não usa IA nem serviço pago para ler. Você precisa de um computador com internet e, para ter um
agente pedindo, da assinatura que ele já exige (confira o preço no site oficial). O texto que o agente recebe conta no
limite de uso dele.

## O que vem no kit

Este kit serve para os seus agentes lerem a web por um caminho só e aproveitarem o que já foi lido. Para isso, você recebe:

- **Leitura de página** (`web_read`, comando `read`): o texto principal de um endereço público, em Markdown.
- **Lista de páginas** (`web_map`, comando `map`): lê o sitemap, RSS ou Atom de um site.
- **Cache compartilhado**: guarda o que foi lido e avisa quando o texto é igual ao de outro endereço.
- **Três portas**: terminal (`webbridge`), API local (`webbridge serve`) e MCP (`webbridge mcp`).
- **Contagem das leituras** (`webbridge stats`): total, acertos e tempo médio por método.
- **Testes automáticos** (`tests/`), **playbook** ([PLAYBOOK.md](PLAYBOOK.md)) e a **proposta original**
  ([PDF](docs/INEMA_Alternativas_ao_Firecrawl.pdf)).

---

## Instalação técnica

Pré-requisitos: Python 3.10+, [uv](https://docs.astral.sh/uv/) e git. Testado em Linux com Python 3.13.

```bash
git clone https://github.com/linnoff88-dev/arckhe-webbridge
cd webbridge
uv venv .venv && uv pip install -p .venv -e .
.venv/bin/python -m unittest discover -s tests     # deve terminar com OK
```

O comando fica em `.venv/bin/webbridge`. Ative o ambiente (`source .venv/bin/activate`) para chamar só `webbridge`.

### Comandos

```bash
webbridge read https://pt.wikipedia.org/wiki/Web_scraping          # Markdown da página
webbridge read https://pt.wikipedia.org/wiki/Web_scraping --json   # com "cache", "idade_s", "duplicate_of"
webbridge read <URL> --max-age 0                                    # ignora o cache e baixa de novo
webbridge map https://github.com/linnoff88-dev/arckhe-webbridge --limit 20                         # páginas do sitemap ou feed
webbridge stats                                                     # leituras por método
webbridge serve --port 8787                                         # API em 127.0.0.1
webbridge mcp                                                       # servidor MCP por stdio
```

API local (só GET):

```bash
curl "http://127.0.0.1:8787/v1/read?url=https%3A%2F%2Fpt.wikipedia.org%2Fwiki%2FWeb_scraping"
curl "http://127.0.0.1:8787/v1/map?url=https%3A%2F%2Farckhe.pro&limit=20"
curl "http://127.0.0.1:8787/v1/stats"
```

### Registrar o MCP

Rode dentro da pasta do projeto, para o `$PWD` virar o caminho completo:

```bash
claude mcp add --scope user webbridge -- "$PWD/.venv/bin/webbridge" mcp     # Claude Code
codex mcp add webbridge -- "$PWD/.venv/bin/webbridge" mcp                   # Codex
```

Outro agente com MCP por stdio: comando `<pasta>/.venv/bin/webbridge`, argumento `mcp`. Ferramentas expostas:
`web_read` (`url`, `max_age`) e `web_map` (`url`, `limit`).

**O que foi testado:** a linha de comando, a API e o protocolo MCP em teste automático. O WebBridge **ainda não foi testado
dentro** do Claude Code, do Codex nem de outro agente rodando.

### Arquivos

| Arquivo | Para que serve |
|---|---|
| `webbridge/__init__.py` | a versão do pacote |
| `webbridge/rede.py` | baixa a página: valida o IP, o robots.txt, o tamanho e os redirecionamentos |
| `webbridge/nucleo.py` | `web_read`, `web_map`, cache em SQLite e registro das coletas |
| `webbridge/servidor.py` | API local e servidor MCP |
| `webbridge/__main__.py` | a linha de comando |
| `tests/test_webbridge.py` | 15 testes, sem depender de site de verdade |
| `pyproject.toml` | instalação e o comando `webbridge` |

### Por dentro

- O cache fica em `~/.local/share/arckhe-webbridge/cache.db` (troque a pasta com `WEBBRIDGE_HOME`). Vale 1 hora por padrão.
- A chave do cache ignora o fragmento (`#...`), a porta padrão e os parâmetros de rastreio (`utm_*`, `fbclid`, `gclid`).
- Só URLs públicas HTTP(S), nas portas 80 e 443, sem usuário e senha. Rede privada é recusada a cada redirecionamento.
- Limite de 4 MB por resposta e de 20 segundos por download. Só HTML na leitura: PDF e outros arquivos são recusados.
- A API responde apenas a `127.0.0.1`/`localhost` e recusa pedidos com `Origin` (páginas abertas no navegador).

### Ainda não existe

`web_search` (SearXNG ou Brave), `web_crawl`, `web_extract`, `web_compare`, `web_monitor`, `web_archive`, `web_research`,
`web_validate`, navegador/JavaScript (Playwright, Crawl4AI), Scrapling e serviços pagos (Tavily, Apify, Firecrawl).

## O processo, do início ao fim

| # | Passo | Comando | Quem |
|---|---|---|---|
| 1 | Baixar o kit | `git clone https://github.com/linnoff88-dev/arckhe-webbridge` | 🧠 você e a IA |
| 2 | Instalar | `uv venv .venv && uv pip install -p .venv -e .` | 🧠 você e a IA |
| 3 | Testar | `.venv/bin/python -m unittest discover -s tests` | 🧠 você e a IA |
| 4 | Registrar em cada agente | `claude mcp add ...` / `codex mcp add ...` | 🧠 você e a IA |
| 5 | Pedir uma página | ferramenta `web_read` | 🤖 o agente |
| 6 | Cache, robots.txt, download e limpeza | automático dentro do `web_read` | ⚙️ o programa |
| 7 | Conferir o uso | `webbridge stats` | 🧠 você |

Não há timer nem serviço permanente: o agente abre o `webbridge mcp` quando precisa.

## De onde veio

Proposta "ARCKHÉ AI WebBridge" (25/12/2026), em [docs/](docs/INEMA_Alternativas_ao_Firecrawl.pdf). O leitor com proteção de rede
vem do [pagina-limpa](https://github.com/linnoff88-dev/arckhe-pagina-limpa).
