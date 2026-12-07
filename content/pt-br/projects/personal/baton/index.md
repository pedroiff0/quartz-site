---
publish: true
title: Baton
created: '2026-11-04T12:00:00-03:00'
modified: 2026-11-11T16:07:46-03:00
published: '2026-11-04T12:00:00-03:00'
tags:
- projeto
- publico
- pessoal
- apresentacao
- codigo-aberto
cssclasses:
  - page-layout
icon: lucide-presentation
repo: https://github.com/pedroiff0/baton
status: ativo
license: MIT
author: Pedro Henrique Rocha de Andrade
sitesync: true
resource-sync: false
mirror_of: pedroiff0/baton/README.md
---

<div class="academic-nav-container">

<div class="academic-nav-breadcrumb">

<span>Projetos Públicos</span> <span class="academic-nav-sep">/</span> <span class="academic-nav-current-leaf">Baton</span>

</div>

<div class="academic-nav-controls">

<div class="academic-nav-side">

<span class="academic-nav-btn">[[pt-br/projects/academic/anomaly-viewer/index|← Painel interativo de Detecção de Anomal…]]</span>

</div>

<div class="academic-nav-center">

<span class="academic-nav-btn">Hub</span> <span class="academic-nav-counter">(2 de 5)</span>

</div>

<div class="academic-nav-side">

<span class="academic-nav-btn">[[pt-br/projects/academic/elixo/index|E-lixo: para onde vai a bateria depois… →]]</span>

</div>

</div>

</div>

# Baton

[![Licença](https://img.shields.io/github/license/pedroiff0/baton)](https://github.com/pedroiff0/baton/blob/HEAD/LICENSE.md) [![Estrelas](https://img.shields.io/github/stars/pedroiff0/baton?style=flat&logo=github)](https://github.com/pedroiff0/baton/stargazers) [![Status](https://img.shields.io/badge/status-ativo-informational)](#status-e-próximos-passos)

Passador de slides pelo celular: o iPhone ou Android controla qualquer app de apresentação no macOS, Windows ou Linux, com laser, foco, caneta, marca-texto, cortina, notas e zoom. Somente biblioteca padrão do Python 3.8+.

Este projeto faz parte do [portfólio](https://portfolio.phrandrade.com/#baton) de Pedro Rocha.

## Sumário

- [Por que existe](#por-que-existe)
- [Funcionalidades](#funcionalidades)
- [Tecnologias](#tecnologias)
- [Instalação](#instalação)
- [Como usar](#como-usar)
- [Personalização](#personalização)
- [Como funciona](#como-funciona)
- [Trabalhando no projeto](#trabalhando-no-projeto)
- [Status e próximos passos](#status-e-próximos-passos)
- [Como contribuir](#como-contribuir)
- [Código de conduta](#código-de-conduta)
- [Segurança](#segurança)
- [Suporte](#suporte)
- [Estrelas e atividade](#estrelas-e-atividade)
- [Autor](#autor)
- [Contribuidores](#contribuidores)
- [Licença](#licença)

## Por que existe

Passadores físicos não têm laser digital, notas nem cronômetro, e os apps de controle remoto dependem de conta, de nuvem ou de um software proprietário em cada computador. O Baton usa o navegador do celular, não instala nada nele e roda sem internet.

## Funcionalidades

- Modo externo: envia setas, Home e End ao app em primeiro plano e desenha laser, foco, caneta e marca-texto numa camada transparente, inclusive em tela cheia.
- Modo tela: exibe um PDF no navegador com transições, notas do apresentador, cronômetro com meta, prévia do próximo slide e "Ir para".
- Zoom de 1,5x a 5x sobre a projeção, cortina (preto, branco, teatro) e efeitos sonoros.
- Modo residente: detecta apresentação em tela cheia e pergunta no celular antes de enviar qualquer tecla.
- Relay opcional para várias sessões em paralelo, sem login e sem coleta de dados.
- Pareamento por QR code de uso único, um token por celular, funcionando por Wi-Fi, hotspot, Bluetooth (tethering) ou Tailscale.

## Tecnologias

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=white) ![Swift](https://img.shields.io/badge/Swift-F05138?style=flat&logo=swift&logoColor=white) ![Shell](https://img.shields.io/badge/Shell-4EAA25?style=flat&logo=gnubash&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)

## Instalação

### Pré-requisitos

- Python 3.8 ou superior.
- Celular e computador na mesma rede IP (Wi-Fi, hotspot ou Tailscale).

### Passos

```bash
git clone https://github.com/pedroiff0/baton.git
cd baton
./install.sh        # macOS e Linux, sem sudo
# Windows (PowerShell, sem administrador): .\install.ps1
```

### Conferindo

```bash
python3 baton.py --diagnostico
```

Saída esperada: resumo com sistema, backend de teclas, camada de desenho e porta do servidor local.

## Como usar

### Uso básico

```bash
python3 baton.py                # celular controla o app em primeiro plano
python3 baton.py slides.pdf     # o Baton exibe o PDF no navegador
python3 baton.py --instalar     # inicia com o sistema (--desinstalar remove)
```

Ao iniciar, uma página local mostra um QR code: escaneie com o celular. No iPhone, Compartilhar > Adicionar à Tela de Início; no Android, menu > Instalar app.

### Exemplos

| Quero | Comando |
| :--- | :--- |
| Apresentar um PDF com notas | `python3 baton.py slides.pdf --notas slides.notas.md` |
| Controlar o PowerPoint com prévia e notas | `python3 baton.py apresentacao.pptx --externo` |
| Importar notas sem abrir o arquivo | `baton --importar-notas apresentacao.pptx` |
| Escolher o monitor da projeção | `baton --monitor 2` |
| Pausar sem desinstalar | `baton --pausar` e `baton --retomar` |
| Preparar tudo para uso sem internet | `baton --preparar-offline` |

## Personalização

| Opção | Onde | Padrão | O que muda |
| :--- | :--- | :--- | :--- |
| `--porta` | linha de comando | `8765` | Porta do servidor local |
| `--sem-overlay` | linha de comando | desligado | Desliga a camada de desenho |
| `--sem-relay-publico` | linha de comando | desligado | Não se registra no relay público |
| `--url-publica` | linha de comando | vazio | Endereço HTTPS de um túnel Cloudflare |
| Laser, foco, caneta | painel em `http://localhost:8765/painel` | cor e tamanhos padrão | Ajustes salvos em disco |

Valores sensíveis (chave do relay) ficam em variáveis de ambiente, nunca no Git.

## Como funciona

O `baton.py` sobe um servidor HTTP local que serve a página de controle ao celular e recebe os comandos. Os comandos viram teclas no app em primeiro plano, por backend de cada sistema (CoreGraphics, user32 ou xdotool), e eventos para a camada de desenho. Sem rede em comum, um relay encaminha o tráfego entre o celular e o computador.

```mermaid
flowchart LR
    A[Celular] -->|HTTP ou relay| B[baton.py]
    B --> C[Teclas no app em primeiro plano]
    B --> D[Camada de desenho]
    B --> E[Tela cheia com PDF]
```

Detalhes de plataformas, uso sem internet, relay e segurança em [documentação](https://github.com/pedroiff0/baton/blob/HEAD/CHANGELOG.md) e no vault do projeto.

## Trabalhando no projeto

```bash
python3 -m unittest discover -s tests -v
BATON_BACKEND=log BATON_OVERLAY=log python3 baton.py --sem-abrir
```

1. Crie uma branch a partir de `main`: `git checkout -b feat/<assunto-curto>`.
2. Commits no padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/).
3. Mantenha apenas a biblioteca padrão do Python e adicione testes em `tests/`.
4. Registre a mudança na seção `Não lançado` de [CHANGELOG.md](https://github.com/pedroiff0/baton/blob/HEAD/CHANGELOG.md).

## Status e próximos passos

Estado atual: **ativo**. A camada do macOS e o Windows ainda dependem de teste em máquina real; Wayland nativo não permite enviar teclas (use sessão X11).

- Modo externo, modo tela, notas, zoom e relay
- Pacote portátil para Windows e pen-drive multi-sistema
- Validar a camada de desenho no macOS e no Windows
- Suporte a Wayland nativo

## Como contribuir

Contribuições são bem-vindas. Antes de começar, leia o [guia de contribuição](https://github.com/pedroiff0/baton/blob/HEAD/CONTRIBUTING.md).

1. Abra uma issue descrevendo o problema ou a ideia.
2. Crie uma branch a partir de `main`: `git checkout -b feat/<assunto-curto>`.
3. Faça commits no padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/).
4. Abra o pull request e registre a mudança em [CHANGELOG.md](https://github.com/pedroiff0/baton/blob/HEAD/CHANGELOG.md).

## Código de conduta

Este projeto adota o [Código de Conduta](https://github.com/pedroiff0/baton/blob/HEAD/CODE_OF_CONDUCT.md). Ao participar, você concorda em segui-lo.

## Segurança

Não abra issue pública para vulnerabilidades. Siga o procedimento de [SECURITY.md](https://github.com/pedroiff0/baton/blob/HEAD/SECURITY.md) para reportar de forma confidencial.

## Suporte

Dúvidas e pedidos de ajuda: veja [SUPPORT.md](https://github.com/pedroiff0/baton/blob/HEAD/SUPPORT.md).

## Estrelas e atividade

[![Histórico de estrelas](https://api.star-history.com/svg?repos=pedroiff0/baton&type=Date)](https://star-history.com/#pedroiff0/baton&Date)

[![Commits por mês](https://img.shields.io/github/commit-activity/m/pedroiff0/baton?logo=github)](https://github.com/pedroiff0/baton/graphs/commit-activity) [![Último commit](https://img.shields.io/github/last-commit/pedroiff0/baton?logo=git&logoColor=white)](https://github.com/pedroiff0/baton/commits) [![Issues](https://img.shields.io/github/issues/pedroiff0/baton)](https://github.com/pedroiff0/baton/issues) [![Pull requests](https://img.shields.io/github/issues-pr/pedroiff0/baton)](https://github.com/pedroiff0/baton/pulls)

<div align="center">

## Autor

<table>
  <tr>
    <td align="center"><a href="https://github.com/pedroiff0"><img src="https://github.com/pedroiff0.png?size=120" width="96" height="96" alt="Pedro Henrique Rocha de Andrade" /><br /><sub><b>Pedro Henrique Rocha de Andrade</b></sub></a><br />Autor e mantenedor</td>
  </tr>
</table>

## Contribuidores

[![Contribuidores](https://contrib.rocks/image?repo=pedroiff0/baton)](https://github.com/pedroiff0/baton/graphs/contributors)

</div>

## Licença

Distribuído sob a licença MIT. Texto completo do arquivo [LICENSE](https://github.com/pedroiff0/baton/blob/HEAD/LICENSE.md):

```txt
MIT License

Copyright (c) 2026 Pedro Henrique Rocha de Andrade

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

<div align="center">

<img src="https://api.iconify.design/mdi/star-shooting.svg?color=%23c678dd" width="20" valign="middle" /> *"Keep looking up."*

<img src="https://raw.githubusercontent.com/pedroiff0/pedroiff0/main/assets/pedroiff0.gif" width="480" alt="pedroiff0" />

<br>

<sub>© 2026 Pedro Rocha — Computer Engineering & Computational Astrophysics · IFF / PIBIC-CNPq, made with ☕, code and ☄️ by Pedro Henrique Rocha de Andrade</sub>

</div>
