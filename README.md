# CTF.Term

![Interface do CTF.Term](./example.png)

**Cheatsheets dinâmicos para pentest e laboratórios CTF.** Organize comandos, configure variáveis uma vez e copie os resultados diretamente do navegador.

[**Acessar pelo GitHub Pages**](https://e-pke.github.io/ctf-term/) · **Português** | [English](README.en.md)

## Funcionalidades

- **Variáveis reutilizáveis:** placeholders como `{{ip}}`, `{{domain}}` e `{{ports_tcp}}`, com preenchimento automático nos comandos.
- **Categorias e comandos personalizáveis:** crie, edite, exclua e copie comandos, inclusive de múltiplas linhas.
- **Busca global (`Ctrl+K`)**, pesquisa por categoria e filtro de variáveis.
- **Destaque de sintaxe** para comandos, opções, strings e comentários Bash.
- **Salvamento local** no navegador, importação/exportação de workspace em JSON e exportação de cheatsheets em Markdown.
- **Interface responsiva**, sem backend e sem execução de comandos.

## Como usar

1. Abra a [versão online](https://e-pke.github.io/ctf-term/) ou execute o aplicativo localmente.
2. Em **Variáveis**, informe os dados do laboratório (IP, domínio, portas, usuários etc.).
3. Escolha uma categoria, edite ou adicione comandos usando `{{variavel}}` e clique em **Copiar** quando todos os valores necessários estiverem preenchidos.

Exemplo de template:

```bash
nmap -sC -sV -p {{ports_tcp}} {{ip}}
```

Se `{{domain}}` estiver vazio, ele usa `{{ip}}` nos comandos. A porta HTTP `8080` em `{{http_port}}` é inserida como `:8080`.

A instalação inicial inclui **Nmap**. Para carregar uma coleção maior de cheatsheets, importe o arquivo [`workspace-epke.json`](./workspace-epke.json) pelo botão **Importar JSON**. **A importação substitui o workspace atual**; exporte um backup antes.

## Instalação local

```bash
git clone https://github.com/e-pke/ctf-term.git
cd ctf-term
python3 -m http.server 8000
```

Acesse **http://localhost:8000**. Não é necessário instalar pacotes Python, Node.js ou banco de dados.

As personalizações ficam no `localStorage` do navegador, sem sincronização entre dispositivos. Os campos sensíveis nativos não são salvos nem exportados; evite guardar credenciais em variáveis personalizadas ou diretamente nos comandos.

Projeto para uso em ambientes autorizados. Licença [MIT](./LICENSE).
