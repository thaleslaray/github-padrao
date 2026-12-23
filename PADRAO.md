# O padrão dos repositórios do Thales

Fonte única das regras. A skill `padrao-github` confere um repositório contra este arquivo. Cada regra vem com o porquê.

**Exemplo de referência:** [thaleslaray/mcp-creator](https://github.com/thaleslaray/mcp-creator). Na dúvida sobre como uma seção deve ficar, abra o README dele e faça igual. Para o topo, o exemplo é o README deste repositório, que já tem o banner animado.

## 1. README: a ordem das seções

### 1.1 O topo, centralizado

Tudo dentro de `<div align="center">` (com linha em branco depois da abertura e antes do fechamento, senão o GitHub não lê o Markdown de dentro):

1. **Banner animado** `docs/banner.svg`, com `width="100%"`, no lugar do título em texto. Ele traz o nome, a frase curta e o fluxo do produto (o que entra, o que o projeto faz, o que sai), com bolinhas correndo pelos caminhos. Base para copiar: o `docs/banner.svg` deste repositório. Porquê: mostra o produto funcionando antes de explicar, e dá a mesma cara a todos os repositórios. Regras do arquivo:
   - A animação fica dentro do próprio SVG (`<animateMotion>`, `<animate>` ou `@keyframes`), sem script. Porquê: o GitHub mostra o SVG como imagem, e script não roda.
   - Claro e escuro com `@media (prefers-color-scheme:dark)`, e a animação some com `@media (prefers-reduced-motion:reduce)`. Porquê: movimento incomoda, e até faz mal, a parte das pessoas. Limite: dentro de `<img>`, como no README, o Chromium ignorou o `prefers-reduced-motion` no nosso teste (23/12/2026); por isso o movimento é sempre pequeno e lento, sem piscar.
   - Parado, o desenho continua completo: a animação só acrescenta.
   - O `alt` é `Nome: frase`, e o `<title>` do SVG começa com o mesmo `Nome:`. Porquê: com o nome só no desenho, leitor de tela e busca dependem do `alt` para saber que projeto é.
   - Sem número de versão no desenho. Porquê: a versão já está no selo, e seria mais um lugar para esquecer de mudar.
2. **Frase em negrito** dizendo o que faz e para quem. Porquê: a pessoa decide em 5 segundos se fica.
3. **Selos**: de 3 a 5, **estáticos** do shields.io (`https://img.shields.io/badge/<rótulo>-<valor>-<cor>`), com informação real: versão, requisito (Node, macOS, Claude Desktop), protocolo, licença. Porquê: selo dinâmico de release (`img.shields.io/github/v/release/...`) aparece quebrado ("no releases found") enquanto o repositório não tem release, e selo de enfeite não ajuda ninguém. Ao mudar a versão, mude o selo junto com o CHANGELOG.

O banner já mostra o fluxo, então o topo não precisa de outro diagrama. Print ou GIF do produto pode entrar depois dos selos; nesse caso use `<picture>` com o par claro/escuro.

```html
<div align="center">

<img src="docs/banner.svg" alt="Nome: frase curta. O que entra, o que o projeto faz e o que sai." width="100%">

**O que faz, para quem, em uma frase.**

[![Versão](https://img.shields.io/badge/vers%C3%A3o-1.2.3-blue)](CHANGELOG.md)
[![Node](https://img.shields.io/badge/node-%E2%89%A520-339933)](https://nodejs.org)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green)](LICENSE)

</div>
```

### 1.2 O corpo, nesta ordem

1. **Sumário** recolhido: `<details><summary>Sumário</summary>` com a lista de links das seções. Porquê: README longo fica navegável sem ocupar a primeira tela.
2. **Por que usar**: um parágrafo com o benefício concreto (o que a pessoa ganha, não como funciona) e **3 itens** com os diferenciais. Porquê: responde "isso é para mim?" antes de pedir qualquer esforço.
3. **Aviso de risco**, quando houver, em callout (`> [!WARNING]`). Honesto: o que pode dar errado e o que a pessoa precisa saber antes de instalar. Porquê: quem instala precisa saber antes, não depois. Extensão que usa cliente não oficial (WhatsApp, Instagram) sempre tem.
4. **Instalação**, curta, com `> [!NOTE]` dizendo o requisito (sistema, Node, conta). Para extensão, skill ou sistema que a pessoa instala, a forma principal é **"Instalar com um prompt"**: um bloco ` ```text ` para colar no Claude, apontando para o `INSTALL.md`. Depois, a **Instalação manual**, em até 3 passos.
5. **Uso**: exemplos de pedido em blocos ` ```text `, prontos para colar, um por bloco. Porquê: a pessoa copia e já vê funcionar.
6. **Tabela comparando modos ou opções**, quando o projeto tem mais de um jeito de usar (destinos, planos, tipos de instalação). Linhas: roda onde, usa em, melhor para, precisa de.
7. **Como é testado** (ou "Garantias"): o que é conferido antes de cada versão e o que isso prova, em tabela. Link para os testes.
8. **Estrutura do repositório**: bloco ` ```text ` com as pastas principais e uma frase para cada.
9. **Limites conhecidos**: o que não funciona ou ainda não foi testado, sem enfeitar. Porquê: honestidade evita issue e evita frustração.
10. **Contribuindo**: link para `CONTRIBUTING.md` e `CHANGELOG.md`; segurança com link para `SECURITY.md`.
11. **Licença**.

Seções opcionais (compatibilidade, quanto custa, onde ficam os dados, desconectar) entram entre "Como é testado" e "Estrutura do repositório".

Tom: português do Brasil, frases curtas, sem jargão. Escreva para leigo.

Os modelos prontos estão em `modelos/` (`extensao-mcp.md`, `skill.md`, `sistema-cloudflare.md`), com `{{MARCADORES}}` para trocar.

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
| `docs/banner.svg` | O banner animado do topo |

Porquê: é o mínimo do perfil de comunidade do GitHub, sem burocracia de projeto grande.

## 3. docs/ só se precisar

Além do `docs/banner.svg`: se o README passar de umas 400 linhas, mova para `docs/`, separado por tipo (Diátaxis): `tutorial/` (aprender fazendo), `passo-a-passo/` (resolver uma tarefa), `referencia/` (consultar), `explicacao/` (entender o porquê). Porquê: cada tipo de leitor procura num lugar.

## 4. Nada de dado pessoal

Testes, exemplos e prints usam dados fictícios: `example.com`, `fulano@example.com`, telefones `+55 11 90000-0000`, nomes como Ana e Beto. Porquê: repositório público fica para sempre, e os clones também.

## 5. Commits

E-mail do autor nos commits = o noreply do GitHub (`28064004+thaleslaray@users.noreply.github.com`). Porquê: o e-mail do commit é público e coletado por robôs de spam. Configure por repositório: `git config user.email 28064004+thaleslaray@users.noreply.github.com`.

## 6. Publicar

- Repositório que tem lado privado (o dono usa em produção, com dado dele): a cópia pública sai **só pela skill `liberar`**. Nunca copie à mão.
- Repositório novo nasce **privado**; vira público quando o dono disser.
- Versão: marca `vX.Y.Z`. O workflow `.github/workflows/release.yml` confere se a marca bate com a versão do projeto, roda o build e cria a release com o texto do CHANGELOG. Porquê: a release nunca sai com versão ou notas trocadas.
- Na mesma mudança que sobe a versão: CHANGELOG, selo de versão do README e o arquivo de versão do projeto.
