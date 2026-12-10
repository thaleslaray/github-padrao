# O padrão dos repositórios do Thales

Fonte única das regras. A skill `padrao-github` confere um repositório contra este arquivo. Cada regra vem com o porquê.

## 1. README: a ordem das seções

1. **Título** (`# Nome`).
2. **Frase em negrito** dizendo o que faz, para quem lê pela primeira vez. Porquê: a pessoa decide em 5 segundos se fica.
3. **Selos**: de 3 a 5, só os que medem algo real (licença, versão, testado em; CI se houver). Porquê: selo de enfeite não ajuda ninguém.
4. **Imagem ou GIF** na primeira tela, com par claro/escuro (`<picture>`). Porquê: quase todo README elogiado mostra o produto antes de explicar.
5. **Aviso de risco** honesto, em callout (`> [!WARNING]`), quando houver risco. Porquê: quem instala precisa saber antes, não depois.
6. **Instalar**: em até 3 passos. Para extensão, skill ou sistema, a forma é **"Instalar com um prompt"**: um bloco `text` para colar no Claude, apontando para o `INSTALL.md`. Depois, link para a instalação manual.
7. **O que dá para fazer**: exemplos de frase ("Peça assim" / "O que acontece").
8. **Compatibilidade**, **Segurança** (link para `SECURITY.md`), **Licença**.

Tom: português do Brasil, frases curtas, sem jargão. Escreva para leigo.

Imagem na primeira tela:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/imagens/demo-escuro.png">
  <img alt="O que a imagem mostra" src="docs/imagens/demo-claro.png">
</picture>
```

## 2. Arquivos obrigatórios

| Arquivo | O que é |
|---|---|
| `README.md` | Na ordem acima |
| `LICENSE` | MIT, com "Thales Laray" e o ano |
| `SECURITY.md` | Como avisar de falha sem abrir issue pública, o que conta e o que não conta, versões cobertas |
| `CHANGELOG.md` | [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) + [SemVer](https://semver.org/lang/pt-BR/): `## X.Y.Z (DD/MM/AAAA)`, a mais nova em cima |
| `CONTRIBUTING.md` | Curto: como avisar de erro e como mandar mudança |
| `.github/ISSUE_TEMPLATE/bug.md` | Um modelo de aviso de erro, só um |
| `.github/PULL_REQUEST_TEMPLATE.md` | Curto |
| `.gitignore` | Sempre, com `.env` e `node_modules/` |
| `INSTALL.md` | Para extensão, skill ou sistema: o guia que o agente segue no "Instalar com um prompt" |

Porquê: é o mínimo do perfil de comunidade do GitHub, sem burocracia de projeto grande.

## 3. docs/ só se precisar

Se o README passar de umas 400 linhas, mova para `docs/`, separado por tipo (Diátaxis): `tutorial/` (aprender fazendo), `passo-a-passo/` (resolver uma tarefa), `referencia/` (consultar), `explicacao/` (entender o porquê). Porquê: cada tipo de leitor procura num lugar.

## 4. Nada de dado pessoal

Testes, exemplos e prints usam dados fictícios: `example.com`, `fulano@example.com`, telefones `+55 11 90000-0000`, nomes como Ana e Beto. Porquê: repositório público fica para sempre, e os clones também.

## 5. Commits

E-mail do autor nos commits = o noreply do GitHub (`28064004+thaleslaray@users.noreply.github.com`). Porquê: o e-mail do commit é público e coletado por robôs de spam. Configure por repositório: `git config user.email 28064004+thaleslaray@users.noreply.github.com`.

## 6. Publicar

- Repositório que tem lado privado (o dono usa em produção, com dado dele): a cópia pública sai **só pela skill `liberar`**. Nunca copie à mão.
- Repositório novo nasce **privado**; vira público quando o dono disser.
- Versão: marca `vX.Y.Z`. O workflow `.github/workflows/release.yml` confere se a marca bate com a versão do projeto, roda o build e cria a release com o texto do CHANGELOG. Porquê: a release nunca sai com versão ou notas trocadas.
