<div align="center">

<img src="docs/banner.svg" alt="Padrão GitHub: todo repositório com a mesma cara. Projeto novo usa o template e repositório existente passa pela skill padrao-github: os dois ficam no padrão. O lado privado passa pela skill liberar e vira cópia pública." width="100%">

**O modelo que todo repositório do Thales segue: README com a mesma cara, os arquivos certos e release automática.**

[![Versão](https://img.shields.io/badge/vers%C3%A3o-0.2.0-blue)](CHANGELOG.md)
[![Template](https://img.shields.io/badge/GitHub-template-24292f)](https://github.com/thaleslaray/github-padrao/generate)
[![Node](https://img.shields.io/badge/confer%C3%AAncia-node%20%E2%89%A518-339933)](https://nodejs.org)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green)](LICENSE)

</div>

<details>
<summary>Sumário</summary>

- [Por que usar](#por-que-usar)
- [Instalação](#instalação)
- [Uso](#uso)
- [Os três caminhos](#os-três-caminhos)
- [Release automática](#release-automática)
- [Como a conferência funciona](#como-a-conferência-funciona)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Limites conhecidos](#limites-conhecidos)
- [Contribuindo](#contribuindo)

</details>

## Por que usar

Quem chega a qualquer repositório do Thales encontra a mesma coisa no mesmo lugar: o que faz, por que usar, como
instalar, exemplos prontos para colar e os limites ditos com honestidade. O exemplo de referência é o
[mcp-creator](https://github.com/thaleslaray/mcp-creator).

- As regras ficam num arquivo só, [PADRAO.md](PADRAO.md), cada uma com o porquê.
- Modelos de README prontos para extensão MCP, skill e sistema na Cloudflare, com `{{MARCADORES}}` para trocar.
- A release sai sozinha pela marca `vX.Y.Z`, e só se a versão e o CHANGELOG baterem.

## Instalação

**Repositório novo:** clique em **Use this template**, no alto desta página, e escolha um nome. Depois troque o
README por um dos modelos de `modelos/`.

**Repositório que já existe:** use a skill `padrao-github` no Claude Code. Ela lê as regras desta pasta em
`~/Projetos/github-padrao`, então clone aqui:

```bash
git clone https://github.com/thaleslaray/github-padrao.git ~/Projetos/github-padrao
```

> [!NOTE]
> A conferência roda em Node 18 ou mais novo. A release automática precisa só do GitHub Actions.

## Uso

Peça em linguagem normal, no Claude Code:

```text
Confere se o meu repositório ~/Projetos/meu-repo está no padrão.
```

```text
Aplica o padrão no ~/Projetos/meu-repo, usando o modelo de skill.
```

```text
Cria um repositório novo no padrão para a minha extensão do Claude Desktop.
```

O Claude mostra o que falta e só muda alguma coisa com o seu sim. Nada é publicado sem você pedir.

## Os três caminhos

| | Projeto novo | Repositório existente | Lado privado |
|---|---|---|---|
| Quando | Começando do zero | Já existe, fora do padrão | O dono usa em produção, com dado dele |
| Como | **Use this template** | Skill `padrao-github` | Skill `liberar` |
| O que sai | Repositório no padrão | O mesmo repositório, arrumado | Cópia pública + release automática |
| Nunca | Nascer público | Mudar sem o seu sim | Copiar à mão |

## Release automática

Abra `.github/workflows/release.yml` e preencha o bloco `env`: o arquivo com a versão (ex.: `package.json`), o
comando de build e os anexos. Depois:

```bash
git tag v1.2.3 && git push origin v1.2.3
```

Se a marca não bater com a versão, ou o CHANGELOG não tiver a seção `## 1.2.3`, a release não sai.

## Como a conferência funciona

A skill roda `conferir.mjs`, que só lê a pasta e sai 0 quando está tudo no padrão.

| Confere | O que prova |
|---|---|
| Arquivos | LICENSE MIT, SECURITY, CHANGELOG, CONTRIBUTING, modelos de issue e PR, `.gitignore` com `.env` |
| Topo do README | Centralizado, banner animado (com claro, escuro e respeito a quem pede menos movimento), frase em negrito, 3 a 5 selos |
| Corpo do README | Sumário, "Por que usar", instalação, "Uso" com exemplo, "Limites conhecidos" |
| Selos | Selo de release dinâmico num repositório sem nenhuma marca `v*` (aparece quebrado) |
| CHANGELOG | Versões com data, a mais nova em cima |
| Commits | E-mail noreply do GitHub, sem e-mail pessoal nos arquivos |

## Estrutura do repositório

```text
PADRAO.md                    as regras, com o porquê de cada uma
modelos/                     README de extensão MCP, skill e sistema Cloudflare; INSTALL, SECURITY, CHANGELOG, CONTRIBUTING
docs/banner.svg              o banner animado do topo, base para os outros repositórios
docs/fluxo.svg               exemplo de diagrama parado, para usar no meio do texto
.github/workflows/release.yml   release automática pela marca vX.Y.Z
.github/ISSUE_TEMPLATE/      modelo de aviso de erro
```

## Limites conhecidos

- A conferência olha a forma do README (seções e blocos), não a qualidade do texto.
- O selo de release só é cobrado pelas marcas locais; não consulta o GitHub.
- Testado só no macOS.

## Contribuindo

Veja [CONTRIBUTING.md](CONTRIBUTING.md). Mudanças estão em [CHANGELOG.md](CHANGELOG.md). Para avisar de uma falha
de segurança, veja [SECURITY.md](SECURITY.md).

## Licença

[MIT](LICENSE), Thales Laray.
