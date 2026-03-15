# Ollama OpenAI WebUI Demo with Tic-Tac-Toe Game

A fun demo project featuring an AI-powered chat interface using Ollama and Open WebUI, bundled with a web-based Tic-Tac-Toe game for kids.

## 🚀 Features

### AI Chat Interface
- **Ollama Integration**: Run local AI models (e.g., Llama, Mistral) without internet dependency.
- **Open WebUI**: User-friendly web interface for interacting with AI models.
- **Docker Compose**: Easy setup with containerized services.

### Tic-Tac-Toe Game
- **Web-Based**: Playable in any modern browser on desktop, tablet, or mobile.
- **Kid-Friendly**: Vibrant colors, sounds, animations, and confetti celebrations.
- **Timed Turns**: 8-second timer per move to keep the game fast-paced.
- **Responsive Design**: Adapts to different screen sizes.
- **Shareable**: Built-in share button for easy link sharing via WhatsApp, Telegram, etc.

## 📋 Prerequisites

- **Docker & Docker Compose**: Install from [docker.com](https://www.docker.com/).
- **Git**: For cloning the repository.
- **Modern Browser**: Chrome, Firefox, Safari, or Edge for the best experience.

## 🛠️ Installation & Setup

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/yourusername/ollama-openaiweb-demo.git
   cd ollama-openaiweb-demo
   ```

2. **Start the Services**:
   ```bash
   docker compose up -d
   ```
   - This starts Ollama and Open WebUI containers.
   - Open WebUI will be available at `http://localhost:3000`.

3. **Pull an AI Model** (Optional):
   ```bash
   docker compose exec ollama ollama pull llama2:7b
   ```
   - Replace `llama2:7b` with your preferred model.

4. **Access the Interfaces**:
   - **AI Chat**: [http://localhost:3000](http://localhost:3000)
   - **Tic-Tac-Toe Game**: Open `tic-tac-toe/index.html` in your browser or host it (see below).

## 🎮 Playing Tic-Tac-Toe

1. **Local Play**:
   - Open `tic-tac-toe/index.html` in your browser.
   - Click **Start** to begin.
   - Players take turns; X goes first.
   - 8-second timer per turn — time out and the other player wins!

2. **Hosting the Game**:
   - For sharing, host the `tic-tac-toe/` folder on a web server.
   - Example with Python: `cd tic-tac-toe && python -m http.server 8000`
   - Access at `http://localhost:8000` or your server's URL.

### Game Features
- **Sounds & Animations**: Click sounds, win melodies, confetti bursts.
- **Auto-Reset**: Game resets after wins/draws with celebration.
- **Mobile-Friendly**: Touch controls and responsive layout.
- **Share Button**: Copy link or use native share menu on mobile.

## 📁 Project Structure

```
ollama-openaiweb-demo/
├── docker-compose.yml          # Docker services configuration
├── .gitignore                  # Ignore Docker volumes and temp files
├── tic-tac-toe/
│   ├── index.html              # Game HTML & JavaScript
│   └── index.css               # Game styles
└── README.md                   # This file
```

## 🐳 Docker Services

- **ollama**: Runs the Ollama server with model storage in `./ollama`.
- **open-webui**: Web UI for chatting with AI models, data in `./open-webui`.

### Memory Considerations
- Ollama may need 2-8GB RAM depending on the model.
- Adjust Docker Desktop memory settings if needed.

## 🤝 Contributing

Feel free to fork, improve, or add features! Submit pull requests for enhancements.

## 📄 License

This project is open-source. Use it for fun and learning.

## 🙋 Support

- For Ollama issues: [ollama.ai](https://ollama.ai)
- For Open WebUI: [GitHub Repo](https://github.com/open-webui/open-webui)
- Game bugs? Check browser console or open an issue.

Enjoy the AI chat and Tic-Tac-Toe fun! 🎉🤖