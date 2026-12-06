Quiz por Matérias PRO ULTRAAplicativo educacional interativo desenvolvido por Teobaldo Tech (teobaldotech), disponível em versão web/PWA offline e React, com capa interativa e botões de ação rápida, 9 matérias, 3 níveis de dificuldade, modos de jogo, sistema de XP e níveis, ajudas (50/50 e Pular), persistência local via localStorage e ponte para WebView/AdMob (QuizBridge).Principais RecursosCapa Interativa com Botões Clicáveis: Tela inicial com Partida Rápida (Geral), Escolher Matérias e Configurações, atalhos rápidos por matéria com recordes, edição de perfil do jogador e painéis de estatísticas e top ranking local.9 Matérias: Geral, Geografia, Português, Matemática, História, Ciências, Inglês, Informática e Educação Física.Modos e Dificuldades:Dificuldade: Fácil, Médio e Difícil.Tempo: 10s, 15s, 30s ou sem limite (∞).Modo de Jogo: Normal, Relâmpago (até 10 questões com bônus de pontos) e Desafio (foco em questões médias e difíceis).Progressão e Ajudas: Cálculo de pontos com bônus de velocidade e combo, sistema de vidas (❤️), experiência e níveis (+100 XP por nível), conquistas ao final da rodada e recursos 50/50 e Pular.PWA Offline e Persistência: Suporte a manifest.json e Service Worker (sw.js), tema claro/escuro (quiz_theme) e salvamento de perfil, XP, recordes, histórico e ranking no localStorage.Integração Native / WebView (QuizBridge): Gancho pronto para comunicação com window.AndroidBridge (onGameStart, onGameEnd) e window.AdMobBridge (showInterstitial).Estrutura do ProjetoVersão React + Vite + PWAPlaintextquiz-pro-ultra/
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
Versão Single-File (HTML / CSS / JS)index.html — Aplicação completa em arquivo único.manifest.json — Metadados PWA, cores e ícones (192x192, 512x512 e maskable).sw.js — Cache offline e atualização automática de versões.Como Executar e Gerar o BuildVersão React + PWABashnpm install
npm run dev
Para gerar o pacote de produção e testar o PWA localmente:Bashnpm run build
npm run preview
Versão Single-FileSirva a pasta do projeto via servidor local HTTP/HTTPS (por exemplo, VS Code Live Server ou npx serve .) para que o Service Worker (./sw.js) e o manifest.json funcionem corretamente no navegador ou no Android/Windows.Chaves do localStorageChaveFinalidadequiz_playerNome do jogador exibido no topo, na capa e no rankingquiz_xpExperiência total acumulada para cálculo de nívelquiz_themePreferência de tema (light ou dark)quiz_historyHistórico recente de partidas (até 15 registros)quiz_rankingRanking local ordenado por aproveitamento e pontuaçãorank_<materia>Maior percentual atingido em cada matériaused_<materia>IDs de questões já respondidas para evitar repetição imediataAutorDesenvolvido por Teobaldo Tech (github.com/teobaldotech).
