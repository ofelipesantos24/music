<div align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/1/19/Spotify_logo_without_text.svg" width="80" alt="Spotify Logo">

  # 🎵 Spotify Clone

  Um clone funcional e responsivo do Spotify construído com **React**, **Vite** e **CSS puro**.

  [![React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react)](https://react.dev/)
  [![Vite](https://img.shields.io/badge/Vite-5.3-646CFF?logo=vite)](https://vitejs.dev/)
  [![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
</div>

---

## 📸 Preview

<div align="center">
  <img src="./screenshots/home.png" alt="Home" width="800">
</div>

---

## ✨ Funcionalidades

| Funcionalidade | Descrição | Status |
|---|---|---|
| 🎧 **Player de Música** | Controles de play/pause, próxima/anterior, barra de progresso e volume | ✅ |
| 📂 **Playlists** | Visualização de playlists com capa, descrição e lista de músicas | ✅ |
| 🔍 **Pesquisa** | Busca em tempo real por músicas, artistas e playlists | ✅ |
| ❤️ **Favoritos** | Curtir/descurtir músicas com persistência no localStorage | ✅ |
| 📱 **Responsivo** | Layout adaptável para desktop, tablet e mobile | ✅ |
| 🎨 **UI Fiel** | Interface inspirada no design oficial do Spotify | ✅ |
| 🔄 **Navegação** | Rotas dinâmicas com React Router | ✅ |
| 💾 **Persistência** | Favoritos salvos no localStorage | ✅ |

---

## 🚀 Tecnologias

- **React 18** — Biblioteca UI
- **Vite** — Build tool ultrarrápida
- **React Router DOM** — Navegação SPA
- **Lucide React** — Ícones modernos
- **CSS3** — Estilização completa sem frameworks

---

## 📁 Estrutura de Pastas

```
spotify-clone/
├── public/
│   └── spotify-icon.svg
├── src/
│   ├── components/
│   │   ├── Header.jsx
│   │   ├── Player.jsx
│   │   ├── PlaylistCard.jsx
│   │   ├── Sidebar.jsx
│   │   └── SongRow.jsx
│   ├── data/
│   │   └── mockData.js
│   ├── hooks/
│   │   └── useAudioPlayer.js
│   ├── pages/
│   │   ├── Favorites.jsx
│   │   ├── Home.jsx
│   │   ├── Library.jsx
│   │   ├── Playlist.jsx
│   │   └── Search.jsx
│   ├── styles/
│   │   └── global.css
│   ├── App.jsx
│   └── main.jsx
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

---

## 🛠️ Instalação

### Pré-requisitos
- [Node.js](https://nodejs.org/) >= 18.0.0
- npm ou yarn

### Passo a passo

```bash
# 1. Clone o repositório
git clone https://github.com/seu-usuario/spotify-clone.git

# 2. Entre na pasta do projeto
cd spotify-clone

# 3. Instale as dependências
npm install

# 4. Inicie o servidor de desenvolvimento
npm run dev

# 5. Abra no navegador
# http://localhost:3000
```

---

## 📝 Scripts Disponíveis

| Comando | Descrição |
|---|---|
| `npm run dev` | Inicia o servidor de desenvolvimento |
| `npm run build` | Gera build de produção na pasta `dist/` |
| `npm run preview` | Pré-visualiza o build de produção |

---

## 🎨 Design System

### Cores

| Token | Valor | Uso |
|---|---|---|
| `--spotify-green` | `#1db954` | Botões primários, indicadores |
| `--spotify-black` | `#000000` | Background sidebar |
| `--spotify-dark` | `#121212` | Background principal |
| `--spotify-dark-elevated` | `#181818` | Cards, player |
| `--spotify-dark-highlight` | `#282828` | Hover states |
| `--spotify-gray` | `#b3b3b3` | Textos secundários |
| `--spotify-white` | `#ffffff` | Textos primários |

### Tipografia

- **Fonte principal:** Circular Std / Helvetica Neue
- **Títulos:** 700-900 weight
- **Corpo:** 400-600 weight
- **Tamanhos:** 11px (legendas) → 72px (títulos de playlist)

---

## 🔌 Integração com API Real

O projeto atualmente utiliza **dados mockados** (`src/data/mockData.js`). Para integrar com uma API real de música, você pode:

### Opção 1: Spotify Web API
```javascript
// src/services/spotify.js
const SPOTIFY_CLIENT_ID = 'seu-client-id';
const SPOTIFY_CLIENT_SECRET = 'seu-client-secret';

export async function getToken() {
  const response = await fetch('https://accounts.spotify.com/api/token', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/x-www-form-urlencoded',
      'Authorization': 'Basic ' + btoa(SPOTIFY_CLIENT_ID + ':' + SPOTIFY_CLIENT_SECRET)
    },
    body: 'grant_type=client_credentials'
  });
  const data = await response.json();
  return data.access_token;
}

export async function searchTracks(query, token) {
  const response = await fetch(
    `https://api.spotify.com/v1/search?q=${encodeURIComponent(query)}&type=track`,
    { headers: { 'Authorization': `Bearer ${token}` } }
  );
  return response.json();
}
```

### Opção 2: APIs Alternativas Gratuitas

| API | Descrição | URL |
|---|---|---|
| **Jamendo** | Músicas Creative Commons | https://developer.jamendo.com/ |
| **Audius** | Músicas descentralizadas | https://audius.org/ |
| **Deezer API** | Streaming gratuito | https://developers.deezer.com/ |

### Opção 3: Arquivos de Áudio Locais
```javascript
// No mockData.js, adicione URLs de áudio:
{
  id: 1,
  title: 'Bohemian Rhapsody',
  audioUrl: '/audio/bohemian-rhapsody.mp3', // arquivo na pasta public/
  // ...
}
```

---

## 🧩 Componentes

### `<Player />`
Barra de reprodução fixa na parte inferior com:
- Capa da música atual
- Informações da faixa (título, artista)
- Botão de favoritar
- Controles: anterior, play/pause, próximo
- Barra de progresso com seek
- Controle de volume

### `<Sidebar />`
Menu lateral com navegação:
- Links principais (Início, Buscar, Biblioteca)
- Coleção (Favoritos, Ouvidas Recentemente)
- Lista de playlists

### `<PlaylistCard />`
Card de playlist com:
- Imagem de capa
- Botão de play (aparece no hover)
- Título e descrição
- Navegação para página da playlist

### `<SongRow />`
Linha de música com:
- Número da faixa ou indicador de reprodução
- Imagem da capa
- Título e artista
- Álbum
- Duração
- Botão de favoritar

---

## 📱 Responsividade

| Breakpoint | Largura | Mudanças |
|---|---|---|
| Desktop | > 1024px | Layout completo com sidebar expandida |
| Tablet | 768px - 1024px | Sidebar colapsada (apenas ícones) |
| Mobile | < 768px | Sidebar oculta, player compacto |
| Mobile pequeno | < 480px | Cards em 2 colunas, botões empilhados |

---

## 🤝 Contribuindo

1. Faça um fork do projeto
2. Crie uma branch (`git checkout -b feature/nova-funcionalidade`)
3. Commit suas mudanças (`git commit -m 'Adiciona nova funcionalidade'`)
4. Push para a branch (`git push origin feature/nova-funcionalidade`)
5. Abra um Pull Request

---

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

> ⚠️ **Aviso:** Este é um projeto educacional. Não está afiliado ao Spotify AB. Todas as marcas registradas pertencem aos seus respectivos proprietários.

---

<div align="center">
  Feito com 💚 e React
</div>
