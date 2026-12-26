# WebBridge

[![WebBridge: un único camino para que tus agentes lean la web](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-webbridge/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

Tus agentes de IA leen la web por un único camino, y la página que uno ya leyó el otro la toma lista de la caché, sin descargarla
de nuevo. WebBridge es un programa que se ejecuta en tu computadora, para quien usa más de un agente de IA para investigar.
Entrega el texto principal de una página y lista las páginas que publica un sitio. Es la versión 1.0.0: no busca en internet y
no abre el navegador. Necesita Python 3.10 o más reciente.

## 📖 Guía de uso

Guía completa, sin nada técnico: **https://linnoff88-dev.github.io/arckhe-webbridge/guia/es/**

Construir desde cero: [PLAYBOOK.es.md](PLAYBOOK.es.md)

## Pídeselo a tu IA

```text
Lee el repositorio https://github.com/linnoff88-dev/arckhe-webbridge (el README y el código en webbridge/). Explícame en lenguaje
sencillo qué hace WebBridge y qué todavía no hace. No instales ni cambies nada antes de que yo diga que sí. Con mi sí: descarga
el kit en una carpeta mía, instálalo en un entorno separado, ejecuta las pruebas y muéstrame que pasaron. Después dime cómo
registrar WebBridge como servidor MCP en cada agente que uso y solo cambia la configuración si digo que sí. Para comprobarlo,
lee la misma página dos veces y muéstrame que la segunda vino de la caché.
```

## Cuánto cuesta

WebBridge es gratis y no usa IA ni servicios de pago para leer. Necesitas una computadora con internet y, para tener un
agente que haga los pedidos, la suscripción que este ya exige (consulta el precio en el sitio oficial). El texto que recibe el agente cuenta para
su límite de uso.

## Qué incluye el kit

Este kit sirve para que tus agentes lean la web por un único camino y aprovechen lo que ya se leyó. Para eso, recibes:

- **Lectura de página** (`web_read`, comando `read`): el texto principal de una dirección pública, en Markdown.
- **Lista de páginas** (`web_map`, comando `map`): lee el sitemap, RSS o Atom de un sitio.
- **Caché compartida**: guarda lo que se leyó y avisa cuando el texto es igual al de otra dirección.
- **Tres puertas**: terminal (`webbridge`), API local (`webbridge serve`) y MCP (`webbridge mcp`).
- **Conteo de las lecturas** (`webbridge stats`): total, aciertos y tiempo promedio por método.
- **Pruebas automáticas** (`tests/`), **playbook** ([PLAYBOOK.es.md](PLAYBOOK.es.md)) y la **propuesta original**
  ([PDF](docs/INEMA_Alternativas_ao_Firecrawl.pdf)).

---

## Instalación técnica

Requisitos previos: Python 3.10+, [uv](https://docs.astral.sh/uv/) y git. Probado en Linux con Python 3.13.

```bash
git clone https://github.com/linnoff88-dev/arckhe-webbridge
cd webbridge
uv venv .venv && uv pip install -p .venv -e .
.venv/bin/python -m unittest discover -s tests     # debe terminar con OK
```

El comando queda en `.venv/bin/webbridge`. Activa el entorno (`source .venv/bin/activate`) para llamar solo a `webbridge`.

### Comandos

```bash
webbridge read https://pt.wikipedia.org/wiki/Web_scraping          # Markdown de la página
webbridge read https://pt.wikipedia.org/wiki/Web_scraping --json   # con "cache", "idade_s", "duplicate_of"
webbridge read <URL> --max-age 0                                    # ignora la caché y descarga de nuevo
webbridge map https://arckhe --limit 20                         # páginas del sitemap o feed
webbridge stats                                                     # lecturas por método
webbridge serve --port 8787                                         # API en 127.0.0.1
webbridge mcp                                                       # servidor MCP por stdio
```

API local (solo GET):

```bash
curl "http://127.0.0.1:8787/v1/read?url=https%3A%2F%2Fpt.wikipedia.org%2Fwiki%2FWeb_scraping"
curl "http://127.0.0.1:8787/v1/map?url=https%3A%2F%2Finema.club&limit=20"
curl "http://127.0.0.1:8787/v1/stats"
```

### Registrar el MCP

Ejecútalo dentro de la carpeta del proyecto, para que `$PWD` se convierta en la ruta completa:

```bash
claude mcp add --scope user webbridge -- "$PWD/.venv/bin/webbridge" mcp     # Claude Code
codex mcp add webbridge -- "$PWD/.venv/bin/webbridge" mcp                   # Codex
```

Otro agente con MCP por stdio: comando `<pasta>/.venv/bin/webbridge`, argumento `mcp`. Herramientas expuestas:
`web_read` (`url`, `max_age`) y `web_map` (`url`, `limit`).

**Qué se probó:** la línea de comandos, la API y el protocolo MCP en pruebas automáticas. WebBridge **todavía no se ha probado
dentro** de Claude Code, de Codex ni de otro agente en ejecución.

### Archivos

| Archivo | Para qué sirve |
|---|---|
| `webbridge/__init__.py` | la versión del paquete |
| `webbridge/rede.py` | descarga la página: valida la IP, el robots.txt, el tamaño y las redirecciones |
| `webbridge/nucleo.py` | `web_read`, `web_map`, caché en SQLite y registro de las recolecciones |
| `webbridge/servidor.py` | API local y servidor MCP |
| `webbridge/__main__.py` | la línea de comandos |
| `tests/test_webbridge.py` | 15 pruebas, sin depender de un sitio real |
| `pyproject.toml` | instalación y el comando `webbridge` |

### Por dentro

- La caché queda en `~/.local/share/arckhe-webbridge/cache.db` (cambia la carpeta con `WEBBRIDGE_HOME`). Vale 1 hora por defecto.
- La clave de la caché ignora el fragmento (`#...`), el puerto predeterminado y los parámetros de rastreo (`utm_*`, `fbclid`, `gclid`).
- Solo URL públicas HTTP(S), en los puertos 80 y 443, sin usuario ni contraseña. La red privada se rechaza en cada redirección.
- Límite de 4 MB por respuesta y de 20 segundos por descarga. Solo HTML en la lectura: PDF y otros archivos se rechazan.
- La API responde únicamente a `127.0.0.1`/`localhost` y rechaza pedidos con `Origin` (páginas abiertas en el navegador).

### Todavía no existe

`web_search` (SearXNG o Brave), `web_crawl`, `web_extract`, `web_compare`, `web_monitor`, `web_archive`, `web_research`,
`web_validate`, navegador/JavaScript (Playwright, Crawl4AI), Scrapling y servicios de pago (Tavily, Apify, Firecrawl).

## El proceso, de principio a fin

| # | Paso | Comando | Quién |
|---|---|---|---|
| 1 | Descargar el kit | `git clone https://github.com/linnoff88-dev/arckhe-webbridge` | 🧠 tú y la IA |
| 2 | Instalar | `uv venv .venv && uv pip install -p .venv -e .` | 🧠 tú y la IA |
| 3 | Probar | `.venv/bin/python -m unittest discover -s tests` | 🧠 tú y la IA |
| 4 | Registrar en cada agente | `claude mcp add ...` / `codex mcp add ...` | 🧠 tú y la IA |
| 5 | Pedir una página | herramienta `web_read` | 🤖 el agente |
| 6 | Caché, robots.txt, descarga y limpieza | automático dentro de `web_read` | ⚙️ el programa |
| 7 | Revisar el uso | `webbridge stats` | 🧠 tú |

No hay temporizador ni servicio permanente: el agente abre `webbridge mcp` cuando lo necesita.

## De dónde viene

Propuesta "ARCKHÉ AI WebBridge" (25/12/2026), en [docs/](docs/INEMA_Alternativas_ao_Firecrawl.pdf). El lector con protección de red
viene de [pagina-limpa](https://github.com/linnoff88-dev/pagina-limpa).
