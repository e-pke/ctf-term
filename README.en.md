# CTF.Term

![CTF.Term interface](./example.png)

**Dynamic cheatsheets for penetration testing and CTF labs.** Organize commands, configure variables once, and copy the resolved results directly from your browser.

[**Open on GitHub Pages**](https://e-pke.github.io/ctf-term/) · [Português](README.md) | **English**

## Features

- **Reusable variables:** placeholders such as `{{ip}}`, `{{domain}}`, and `{{ports_tcp}}`, automatically resolved in commands.
- **Custom categories and commands:** create, edit, delete, and copy commands, including multiline templates.
- **Global search (`Ctrl+K`)**, category search, and variable filtering.
- **Syntax highlighting** for commands, flags, strings, and Bash comments.
- **Local browser storage**, JSON workspace import/export, and Markdown cheatsheet export.
- **Responsive interface**, with no backend and no command execution.

## Usage

1. Open the [online version](https://e-pke.github.io/ctf-term/) or run the app locally.
2. In **Variáveis (Variables)**, enter your lab details (IP, domain, ports, usernames, etc.).
3. Select a category, edit or add commands using `{{variable}}` placeholders, and click **Copiar (Copy)** once all required values are set.

Example template:

```bash
nmap -sC -sV -p {{ports_tcp}} {{ip}}
```

If `{{domain}}` is empty, it falls back to `{{ip}}` in commands. An HTTP port value of `8080` in `{{http_port}}` is inserted as `:8080`.

The default workspace includes **Nmap** only. To load a larger cheatsheet collection, import [`workspace-epke.json`](./workspace-epke.json) using **Importar JSON (Import JSON)**. **Importing replaces your current workspace**; export a backup first.

## Local installation

```bash
git clone https://github.com/e-pke/ctf-term.git
cd ctf-term
python3 -m http.server 8000
```

Open **http://localhost:8000**. No Python packages, Node.js, or database setup are required.

Customizations are saved in your browser's `localStorage` and are not synced across devices. Built-in sensitive fields are neither saved nor exported; avoid storing credentials in custom variables or command text.

For authorized environments only. [MIT License](./LICENSE).
