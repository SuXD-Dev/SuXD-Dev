# SuXD-Dev

**Vibecoder. Brasileiro. Programo do celular.**

[![Playground no ar](https://img.shields.io/website?url=https%3A%2F%2Fsuxd-dev.github.io%2FAxion%2Fplayground%2F&label=Playground%20%28sem%20conta%29&logo=github)](https://suxd-dev.github.io/Axion/playground/)
[![Release](https://img.shields.io/github/v/release/SuXD-Dev/Axion?label=Axion)](https://github.com/SuXD-Dev/Axion/releases/latest)
[![Portátil](https://img.shields.io/badge/Axion-port%C3%A1til%20%28pendrive%29-4CAF50?logo=windows)](https://github.com/SuXD-Dev/Axion/releases/latest)
![Termux](https://img.shields.io/badge/Galaxy_A57_5G-Termux-2ECC41?logo=android&logoColor=white)
![Windows nativo](https://img.shields.io/badge/Windows-nativo%20sem%20WSL-0078D4?logo=windows&logoColor=white)

Eu não escrevo software do jeito tradicional — eu **orquestro**: arquiteto, especifico e reviso, e um esquadrão de modelos de IA (Gemini, Mistral, GLM, Kimi — via Claude Code e ZCode) escreve o código. Vibecoding de verdade: a prova não é o discurso, é o [repo](https://github.com/SuXD-Dev/Axion).

Meu ambiente inteiro de desenvolvimento roda num **Galaxy A57 5G com Termux, COM Ephemeral root (Root temporário via DirtyFrag)**. Isso não é limitação — é a tese: **software pessoal roda em hardware pessoal.**

> 🏆 **Conquistas no GitHub:** [![Pull Shark](https://img.shields.io/badge/%F0%9F%A6%88_Pull_Shark-%C3%973-1f6feb)](https://github.com/SuXD-Dev?tab=achievements&achievement=pull-shark) [![Quickdraw](https://img.shields.io/badge/%E2%9A%A1_Quickdraw-%C3%971-8957e5)](https://github.com/SuXD-Dev?tab=achievements&achievement=quickdraw) [![YOLO](https://img.shields.io/badge/%F0%9F%9A%80_YOLO-%C3%971-e2e203)](https://github.com/SuXD-Dev?tab=achievements&achievement=yolo) — PRs de verdade, merged de verdade.

## 🪼 Testa o Axion AGORA, sem instalar nada

O [**Playground**](https://suxd-dev.github.io/Axion/playground/) é a interface completa do Axion rodando no navegador:

- **Modo Demo** — responde sozinho, com o mar de águas-vivas (Kurage) de fundo. Nada sai do seu navegador.
- **Modo Sua chave** — você cola uma API key compatível com OpenAI (OpenRouter, Groq, OpenAI, Gemini…) e conversa de verdade: a chave fica só no seu navegador e vai direto ao provedor.
- **Ou baixa a [Edição Portátil](https://github.com/SuXD-Dev/Axion/releases/latest)** — o Axion inteiro numa pasta: extrair, dois cliques no `Axion-Portable.cmd` e pronto. Sem instalar nada, dados viajam com a pasta (pendrive incluído). Tem pra Windows x64 e Linux/Termux.

## O que eu tô construindo

- **[Axion](https://github.com/SuXD-Dev/Axion)** — IA pessoal self-hosted em **V1.3.1** (com **edição portátil** — extrair e rodar, dados em `./data`): servidor C++17 single-binary (`axiond`) com llama.cpp + LiteRT-LM embutidos, gateway multi-provider (NVIDIA NIM, Gemini, OpenRouter, Z.AI...), site Next.js em Liquid Glass, **oceano de águas-vivas ASCII (Kurage)**, modo agente com aprovação de comandos, terminal real no navegador (PTY — ConPTY no Windows) e o AxionCode CLI. Roda **nativo** no Termux/Android, Linux (ARM64/x86_64) **e Windows sem WSL**. Sem nuvem de terceiros, sem assinatura.
- **[axion-companion](https://github.com/SuXD-Dev/axion-companion)** — cliente Android nativo (Kotlin) do axiond: Liquid Glass, 6 eras de design, cores Monet do wallpaper, chat via SSE. Feito com ajuda do [ZCode](https://zcode.z.ai/en).
- **[bloxcode](https://github.com/SuXD-Dev/bloxcode)** — experimentos em Luau.
- **[jalep-v2](https://github.com/SuXD-Dev/jalep-v2)** — fork de estudos: Next.js + Prisma.

## Stack

`C++17 · llama.cpp · LiteRT-LM · TypeScript · Next.js/React · Kotlin · SQLite · Win32/ConPTY · Termux/bash`

## Princípios

1. **Software pessoal roda em hardware pessoal.** Se o recurso vital depende de nuvem de terceiro, não é meu.
2. **Vibe coding é engenharia com outro instrumento.** O modelo escreve; a responsabilidade pelo resultado é minha.
3. **Liquid Glass, dark-first.** Design é parte do produto, não enfeite.
4. **Manda a real.** Projeto rodando vale mais que roadmap bonito.

## Agora

**Axion v1.3.1 no ar** — [Playground público no GitHub Pages](https://suxd-dev.github.io/Axion/playground/) (sem conta, sem install), **edição portátil** pra Windows x64 e Linux/Termux (extrair → dois cliques → navegador; dados na pasta, pendrive-friendly), axiond **nativo no Windows sem WSL** e ApprovalCard no modo agente (v1.3.2). O resto tá cozinhando — quando sair, tá aqui.

## Me acha

TikTok: [`[suxd@sm-a576b]`](https://www.tiktok.com/@a57_user.suxd) — o handle com colchetes é de propósito: `user@device`, estilo prompt de terminal.

---

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=SuXD-Dev&show_icons=true&theme=tokyonight&hide_border=true&count_private=true)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=SuXD-Dev&layout=compact&theme=tokyonight&hide_border=true)
![Streak](https://streak-stats.demolab.com?user=SuXD-Dev&theme=tokyonight&hide_border=true&locale=pt_BR)
![Trophy](https://github-profile-trophy.vercel.app/?username=SuXD-Dev&theme=tokyonight&no-frame=true&row=1&column=7&margin-w=6)
