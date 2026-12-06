# Paulo Padilha

**AI automation developer. I build the tools that turn long recordings into finished short videos.** Video editor and motion designer since 2018, so I know the work I automate. Based in Belém, Brazil (UTC-3), working remotely.

[Developer page](https://padilhai.github.io/ppvfx-motion/en/dev/) · [LinkedIn](https://www.linkedin.com/in/paulopadilhai/) · [contato.pdlh@gmail.com](mailto:contato.pdlh@gmail.com)

*Português abaixo.*

## In numbers

| | |
|---|---|
| **500+** automated tests | Pad Cut AI, with CI on Ubuntu and Windows |
| **26** pull requests | in the Pad Cut AI repository |
| **646K** views | on the 61 clips published with Pad Cut AI on one channel |
| **442K** views | on the top clip, 36 seconds long |

Pull requests counted on 5 Dec 2026, views on 4 Dec 2026. TikTok counts are public, from 1 Dec 2026.

## Projects

**[padcut-core](https://github.com/padilhAI/padcut-core)** · public source code

Word-accurate edit planning for talking-head video. From an ASR transcript, it removes retakes and repeated phrases, tightens pauses and adds an emphasis zoom, then renders in a single FFmpeg pass. Python, no dependencies, 27 tests, CI on Python 3.10 to 3.12. It is the editing engine of Pad Cut AI.

**[Pad Cut AI](https://github.com/padilhAI/pad-cut-ai-releases)** · private source, public test builds

Desktop app for macOS and Windows that turns long videos into ready-to-post vertical clips: transcription, topic selection, reframing on the speaker, captions, cover and post copy. 500+ automated tests, auto-update, licensing and billing. [Case study](https://padilhai.github.io/ppvfx-motion/en/pad-cut-ai/): how it works and the clips it has in production.

**Editor Amarelo** · private source

A Claude Code agent that takes a long talking-head recording to finished 9:16 reels with nobody at the keyboard. It picks the cuts from the transcript, removes stumbles and long pauses, applies an animated caption style and checks every frame before delivery. Python CLI, Node.js render engine on headless Chrome, local semantic search over transcripts (multilingual embeddings and BM25 in SQLite). Every change to the agent's instructions goes through a blind A/B run: the current version and the candidate edit the same videos and an automatic scorer decides.

**[ppvfx-motion](https://github.com/padilhAI/ppvfx-motion)** · source of my website

Astro and TypeScript, in Portuguese and English. Playwright and axe-core tests in 5 browser profiles and a strict Content Security Policy. [Video and motion portfolio](https://padilhai.github.io/ppvfx-motion/en/).

## How I build

I develop with AI coding agents (Claude Code, Codex). Product decisions, editing rules, tests and validation on real footage are mine.

- **Small pull requests, verified.** Each one says why, what changed and how it was checked, with the numbers. CI runs on every pull request; commit messages follow `type(scope): summary` with a body, checked by a hook ([example](https://github.com/padilhAI/padcut-core/pull/2)).
- **Rules become checks.** When a mistake repeats, it turns into a test, a lint or a hook instead of a note.
- **Agents are evaluated, not trusted.** Changes to an agent's instructions run blind against the current version on the same videos before they ship.

**Stack:** Python, FFmpeg, Whisper, LLM APIs (Anthropic, OpenAI, Gemini, Groq), Node.js, TypeScript, React (Remotion), Astro, Playwright, GitHub Actions · Adobe extensions (CEP/ExtendScript) · Premiere Pro, After Effects, DaVinci Resolve

## Open to work

Remote roles with international teams in AI automation, video tooling and creator tools. Advanced English (C1).

---

### Português

Desenvolvedor de automação com IA. Construo as ferramentas que transformam gravações longas em vídeos curtos prontos. Edito vídeo e faço motion desde 2018. Moro em Belém e trabalho remoto.

- **[padcut-core](https://github.com/padilhAI/padcut-core)**: o motor de edição do Pad Cut AI, com código público. Tira recomeços e pausas a partir da transcrição e renderiza num único passo do FFmpeg. 27 testes.
- **Editor Amarelo**: agente que leva uma gravação longa até os reels 9:16 prontos, sem ninguém no teclado, e confere cada quadro antes de entregar. Toda mudança nas instruções passa por um teste cego A/B.
- **[Pad Cut AI](https://github.com/padilhAI/pad-cut-ai-releases)**: app para Mac e Windows que transforma vídeos longos em cortes verticais prontos para postar. Mais de 500 testes automatizados. [Estudo de caso](https://padilhai.github.io/ppvfx-motion/pad-cut-ai/).
- **[Página de dev](https://padilhai.github.io/ppvfx-motion/dev/)** e **[portfólio de vídeo e motion](https://padilhai.github.io/ppvfx-motion/)**.
