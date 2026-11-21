# 🎓 Quiz por Matérias PRO ULTRA

Aplicação web *single-file* (HTML5, CSS3 e JavaScript ES6+) desenvolvida com foco *mobile-first*, suporte a **PWA**, persistência local (`localStorage`), **modo offline**, sistema de progressão com **XP e níveis**, **ranking local**, **histórico de partidas** e ponte de integração para **Android WebView / AdMob**.

---

## 🚀 Funcionalidades Principais

* **Tela Inicial (Capa) com Acesso Rápido**:
  * Início imediato de **Partida Rápida (Geral)**;
  * Acesso ao menu completo de matérias, dificuldade, tempo e modos de jogo;
  * *Dashboard* inicial com total de partidas, média de acerto, XP acumulado e *Top Ranking Local*.
* **9 Categorias de Conhecimento**:
  * **Geral** (`🌐`), **Geografia** (`🌎`), **Português** (`📝`), **Matemática** (`🔢`), **História** (`📜`), **Ciências** (`🔬`), **Inglês** (`🇬🇧`), **Informática** (`💻`) e **Educação Física** (`⚽`).
* **Dificuldades, Modos e Controle de Tempo**:
  * **Dificuldades**: Fácil, Médio e Difícil;
  * **Modos**: *Normal*, *Relâmpago* (até 10 questões com bônus de pontos) e *Desafio* (foco em questões de dificuldade média e difícil);
  * **Temporizador configurável**: `10s`, `15s`, `30s` ou `Sem limite` (`∞`), com alerta visual nos últimos 5 segundos.
* **Mecânicas de Jogo e Ajudas**:
  * Sistema de **3 vidas** (`❤️`), **combo de acertos** (`🔥`), pontuação por velocidade e dificuldade;
  * Ajudas **50/50** (elimina duas alternativas incorretas) e **Pular** (avança sem penalidade de vida);
  * Prevenção de repetição imediata de perguntas por matéria via `used_<materia>` no `localStorage`.
* **Progressão, Conquistas e Personalização**:
  * Perfil do jogador, sistema de **XP e Nível**, recordes por matéria, **ranking local** e **histórico das últimas 15 partidas**;
  * Alternância entre **Tema Claro e Tema Escuro** (`quiz_theme`) e efeitos sonoros gerados via **Web Audio API** (`AudioContext`).
* **Preparado para PWA e WebView Android**:
  * Referência a `./manifest.json` e registro automático de `./sw.js` em ambientes seguros (`https:`, `localhost`, `127.0.0.1`);
  * Objeto `QuizBridge` para comunicação com `window.AndroidBridge` e `window.AdMobBridge`.

---

## 🛠️ Tecnologias Utilizadas

* **Front-end**: HTML5, CSS3 (Grid, Flexbox, Variáveis CSS, Animações e *Media Queries*), JavaScript Vanilla (ES6+)
* **APIs do Navegador**: LocalStorage API, Web Audio API (`AudioContext`), Service Worker API
* **Integração Mobile**: Ponte JavaScript `QuizBridge` (`window.AndroidBridge` / `window.AdMobBridge`)

---

## 📂 Estrutura do Projeto

```text
quiz-por-materias-pro-ultra/
├── index.html      # Aplicação completa (HTML + CSS + JS em arquivo único)
├── manifest.json   # Manifesto do Progressive Web App (opcional/PWA)
├── sw.js           # Service Worker para cache e uso offline (opcional/PWA)
└── README.md       # Documentação do projeto
