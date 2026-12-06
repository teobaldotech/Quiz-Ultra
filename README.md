# Quiz por Matérias PRO ULTRA

Aplicativo educacional interativo desenvolvido por **Teobaldo Tech** ([github.com/teobaldotech](https://github.com/teobaldotech)), disponível em versão single-file (HTML5, CSS3 e JavaScript) e em arquitetura React + Vite com suporte a **Progressive Web App (PWA)**, funcionamento offline, capa interativa com botões clicáveis, progressão por XP e persistência local via `localStorage`.

---

## Sumário

- [Visão Geral](#visão-geral)
- [Funcionalidades](#funcionalidades)
- [Matérias Disponíveis](#matérias-disponíveis)
- [Modos de Jogo, Dificuldade e Tempo](#modos-de-jogo-dificuldade-e-tempo)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Como Executar e Testar](#como-executar-e-testar)
- [Persistência no `localStorage`](#persistência-no-localstorage)
- [Integração com WebView e AdMob (`QuizBridge`)](#integração-com-webview-e-admob-quizbridge)
- [Autor e Contato](#autor-e-contato)

---

## Visão Geral

O **Quiz por Matérias PRO ULTRA** reúne partidas rápidas e personalizadas por disciplina em uma interface com suporte a tema claro e escuro, tela de capa com acesso direto às partidas e às configurações, feedback sonoro via Web Audio API, sistema de vidas e combos, além de painel de estatísticas e ranking local.

---

## Funcionalidades

- **Capa Interativa com Botões Clicáveis:** Tela inicial com *Jogar Partida Rápida (Geral)*, *Escolher Matérias e Configurações*, chips de acesso rápido por matéria com exibição de recorde e edição do nome do jogador.
- **Pontuação com Combo e Velocidade:** Cálculo de pontos baseado na dificuldade da questão, tempo restante no cronômetro, sequência de acertos (`streak`) e bônus do modo *Relâmpago*.
- **Sistema de XP, Níveis e Conquistas:** Ganho de experiência a cada acerto, barra de progresso de XP (`100 XP` por nível) e mensagens de conquista ao finalizar a partida.
- **Ajudas Durante a Partida:**
  - **50/50:** Elimina duas alternativas incorretas na questão atual.
  - **Pular:** Avança para a próxima questão sem somar pontos na rodada atual.
- **Suporte PWA Offline:** Configuração via `manifest.json` e Service Worker (`sw.js`) para instalação e uso offline em navegadores, Android e Windows.
- **Tema Claro / Escuro:** Alternância instantânea salva em `localStorage`.

---

## Matérias Disponíveis

| Código | Matéria | Ícone |
| :--- | :--- | :---: |
| `geral` | Quiz Geral | 🌐 |
| `geografia` | Geografia | 🌎 |
| `portugues` | Português | 📝 |
| `matematica` | Matemática | 🔢 |
| `historia` | História | 📜 |
| `ciencias` | Ciências | 🔬 |
| `ingles` | Inglês | 🇬🇧 |
| `informatica` | Informática | 💻 |
| `educacao` | Educação Física | ⚽ |

---

## Modos de Jogo, Dificuldade e Tempo

- **Dificuldades:** `Fácil`, `Médio` e `Difícil`.
- **Tempo por Questão:** `10 segundos`, `15 segundos`, `30 segundos` ou `Sem limite` (`∞`).
- **Modos de Jogo:**
  - **Normal:** Fluxo padrão conforme a dificuldade selecionada e o limite de vidas (`3` vidas).
  - **Relâmpago:** Limita a rodada a até `10` questões com bônus extra de pontos por acerto.
  - **Desafio:** Prioriza questões de dificuldade média e difícil.

---

## Estrutura do Projeto

### Arquitetura React + Vite + PWA

```text
quiz-pro-ultra/
├── index.html
├── package.json
├── public/
│   ├── manifest.json
│   ├── sw.js
│   ├── icon-192.png
│   ├── icon-512.png
│   └── maskable-512.png
└── src/
    ├── main.jsx
    ├── App.jsx
    ├── App.css
    ├── components/
    │   └── CoverScreen.jsx
    ├── data/
    │   └── quizData.js
    └── utils/
        ├── bridge.js
        └── sound.js
