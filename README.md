# The Agentopia Times

An educational game about verifying data-driven reports produced by collaborating LLM agents. Configure the newsroom’s coordination strategies, run a reporting workflow, and compare the results across agents and stages.

## 🚀 Getting Started

### ⚙️ Prerequisites

- Git
- Node.js 22 (the version in `.nvmrc`) and npm

### 📦 Installation

Open a terminal in the repository root and install dependencies.

```bash
npm ci
```

### ▶️ Run Locally

From the repository root, start the Vite development server.

```bash
npm run start
```

Vite opens the game in your browser. You can also open the URL printed in the terminal, usually [http://localhost:5173](http://localhost:5173).

### 🔑 Configure an OpenAI API Key

To play with live LLM agents, create a key on the [OpenAI API Keys page](https://platform.openai.com/api-keys), then set it in the game menu or in a local environment file.

**Game menu.** Paste the key into the main menu and click **Start Game**. Once the key is verified, the browser saves it for later visits at the same local URL.

**Local environment file.** Create `.env.local` in the repository root next to `package.json` and replace the placeholder with your key.

```dotenv
VITE_OPENAI_API_KEY=sk-your-key-here
```

If Vite is already running, stop it and run `npm run start` again, then reload the page. A key already saved in the browser takes precedence. To switch to the key in `.env.local`, delete the `openai-api-key` entry from the site's local storage and reload.

Use this file for local development only. Vite includes `VITE_` variables used by the app in the browser bundle. Remove the key from `.env.local` before building for distribution. See the [Vite environment variable guide](https://vite.dev/guide/env-and-mode).

---

## 📜 License

This project is licensed under the MIT License. Please see the [LICENSE](LICENSE) file for details.
