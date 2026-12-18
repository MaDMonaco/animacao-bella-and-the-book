# ✨ Bella and the Book — Animação com CSS

Versão de **animação** da narrativa "Bella and the Book" (projeto zHOPz / 1EMFB). Cada página HTML tem o seu próprio CSS inline e dá vida à personagem **Book** com animações `@keyframes` que alternam imagens de fundo para simular os olhos piscando e a boca falando. A história conduz o visitante por uma viagem sobre o **ODS 4 — Educação de Qualidade**.

## ✨ Funcionalidades

- **Animações em CSS puro**:
  - `BLINK` — piscar dos olhos da personagem (alternando os quadros `BOOK =I.png`, `BOOK iI.png` e `BOOK I.png`).
  - `FALA` — boca falando (alternando `BOOK =I.png`, `BOOK =b.png` e `BOOK =D.png`).
- Layout com fundo em tela cheia (`BG.png`), conteúdo centralizado e media query para telas menores que 780px.
- Navegação entre páginas por botões com seta (`→`).

## ✨ Fluxo da narrativa

| Página | Conteúdo |
| ------ | -------- |
| `index.html` | Tela inicial com a personagem Book piscando e o botão **Iniciar**. |
| `pg2.html` | "Olá!! Nós somos a Bella and the Book!!" — a IA que traduz sua visão de futuro em uma viagem no tempo. |
| `pg3.html` | "Digite ou fale seu nome" — campo para o visitante informar o nome. |
| `pg4.html` | Book se apresenta e explica o ODS 4 (Educação de Qualidade). |
| `pg5.html` | "Agora, voltando para a nossa viagem ao futuro..." — convite para imaginar o futuro da educação. |
| `pg6.html` | "Agora é sua vez!!" — formulário para contar o que pensou. |
| `pg7.html` | "Vamos embarcar!!" — tela final com a resposta (marcação Jinja `{{resposta}}`) e botão **Reiniciar**. |

## 🛠️ Tecnologias

- HTML5
- CSS3 — `@keyframes`, `animation`, `background-image`, media queries
- Google Fonts: [Great Vibes](https://fonts.google.com/specimen/Great+Vibes)

## 📁 Estrutura

```text
index.html         # Tela 1 (inicial)
pg2.html ... pg7.html  # Telas 2 a 7 (cada uma com CSS inline)
IMG/
├── BG.png         # Fundo
├── BOOK =I.png    # Book com olhos abertos
├── BOOK I.png     # Book (quadro intermediário do piscar)
├── BOOK iI.png    # Book (quadro intermediário do piscar)
├── BOOK =b.png    # Book com a boca entreaberta
└── BOOK =D.png    # Book com a boca aberta
```

## ▶️ Como executar

Abra `index.html` no navegador ou sirva a pasta com um servidor local:

```bash
python -m http.server 8000
# acesse http://localhost:8000
```

## 📝 Observações

- O CSS inline referencia as imagens como `url('../IMG/...')`, ou seja, um diretório acima dos HTMLs. Se as imagens não carregarem, ajuste os caminhos para `IMG/...` ou mova os arquivos `.html` para uma subpasta `pages/`.
- `pg7.html` contém marcação de template Jinja (`{% if resposta %}` / `{{resposta}}`), pensada para ser renderizada por um servidor Flask — em um servidor estático o trecho é exibido literalmente.
- O código foi mantido como entregue originalmente.
