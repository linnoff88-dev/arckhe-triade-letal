# Tríade Letal

[![Tríade Letal](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-triade-letal/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

Seu agente de IA pode vazar seus dados? Pode, se ele junta três coisas ao mesmo tempo (o nome é de Simon Willison):

1. **Dados privados**: lê e-mail, agenda, banco de clientes, arquivos, `.env`.
2. **Conteúdo de terceiros**: lê texto que outra pessoa escreveu (WhatsApp, e-mail recebido, página web, PDF).
3. **Canal de saída**: consegue mandar algo para fora (mensagem, URL, upload, webhook).

Com as três, qualquer pessoa que escreva o item 2 pode dar ordens ao agente. A defesa é **cortar uma perna**.

## 📖 Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-triade-letal/guia/**

## O que tem aqui

| Arquivo | Para quê |
|---|---|
| `inventario.py` | lista os servidores MCP do Claude Code e do Codex e monta a matriz para você preencher |
| `CHECKLIST.md` | o passo a passo e as defesas, da mais forte para a mais fraca |
| `EXEMPLOS.md` | a tríade nos kits atende-clinica, reserva-restaurante e reserva-hotel |

## Uso rápido

```bash
git clone https://github.com/linnoff88-dev/arckhe-triade-letal && cd triade-letal
python3 inventario.py --demo          # exemplo fictício
python3 inventario.py --md matriz.md  # sua máquina; grava a matriz
```

O script só lê arquivos de configuração (`~/.claude.json`, `./.mcp.json`, `~/.codex/config.toml`). Não acessa a rede e não imprime segredos. O "talvez" que ele marca é palpite pelo nome; quem confirma é você.

Inspirado na palestra de Simon Willison sobre os últimos seis meses de LLMs. Projeto irmão: [Arena da Capivara](https://linnoff88-dev.github.io/arckhe-triade-letal/guia/).

Licença MIT · [ARCKHÉ AI](https://linnoff88-dev.github.io/arckhe-triade-letal/guia/)
