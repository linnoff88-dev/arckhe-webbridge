# WebBridge

Leia README.md e docs/. Testar: `.venv/bin/python -m unittest discover -s tests` (sem internet).
- Núcleo em `webbridge/nucleo.py`; CLI, API e MCP só o chamam.
- Toda coleta passa por `rede.ler` e robots.txt. A API escuta só em 127.0.0.1.
- SearXNG, navegador e serviços pagos: não instalar nem chamar sem aprovação explícita.
- Autor e committer: linnoff88-dev <linnoff88-dev@gmail.com>.
