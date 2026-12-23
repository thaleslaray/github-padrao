<div align="center">

<img src="docs/banner.svg" alt="{{NOME}}: {{FRASE_CURTA}} {{O_QUE_O_FLUXO_MOSTRA}}" width="100%">

**{{O_QUE_FAZ_EM_UMA_FRASE}}**

[![Versão](https://img.shields.io/badge/vers%C3%A3o-{{VERSAO}}-blue)](CHANGELOG.md)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-skill-d97757)](#instalação-manual)
[![Sistemas](https://img.shields.io/badge/testado%20no-{{SISTEMAS_SELO}}-lightgrey)](#compatibilidade)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green)](LICENSE)

</div>

<details>
<summary>Sumário</summary>

- [Por que usar](#por-que-usar)
- [Aviso de risco](#aviso-de-risco)
- [Instalar com um prompt](#instalar-com-um-prompt)
- [Uso](#uso)
- [Como é testado](#como-é-testado)
- [Compatibilidade](#compatibilidade)
- [Instalação manual](#instalação-manual)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Limites conhecidos](#limites-conhecidos)
- [Contribuindo](#contribuindo)

</details>

## Por que usar

{{BENEFICIO_CONCRETO_EM_UM_PARAGRAFO}}

- {{DIFERENCIAL_1}}
- {{DIFERENCIAL_2}}
- {{DIFERENCIAL_3}}

## Aviso de risco

<!-- Só se houver risco real; senão apague esta seção e o link do sumário. -->

> [!WARNING]
> {{RISCO_HONESTO}}

## Instalar com um prompt

Abra o **Claude Desktop** na aba **Code** (ou o Claude Code no terminal), cole o texto abaixo e envie:

```text
Instale o {{NOME}} seguindo o guia
https://raw.githubusercontent.com/thaleslaray/{{REPO}}/main/INSTALL.md
Leia o guia inteiro antes de rodar qualquer comando e me diga o que vai fazer.
```

> [!NOTE]
> Precisa do Claude Code ou do Claude Desktop (aba Code). {{OUTRO_REQUISITO}} Prefere fazer à mão? Veja [Instalação manual](#instalação-manual).

## Uso

Peça em linguagem normal, no Claude Code ou na aba Code do Claude Desktop:

```text
{{PEDIDO_1}}
```

```text
{{PEDIDO_2}}
```

```text
{{PEDIDO_3}}
```

{{QUANDO_A_SKILL_PERGUNTA_ANTES: o que ela pergunta se você não disser.}}

<!-- Se houver mais de um modo (ex.: só leitura e com envio), coloque aqui a tabela:
| | {{MODO_A}} | {{MODO_B}} |
|---|---|---|
| O que faz | | |
| Melhor para | | |
| Precisa de | | |
-->

## Como é testado

| Teste | O que prova |
|---|---|
| {{TESTE_1}} | {{O_QUE_PROVA_1}} |
| {{TESTE_2}} | {{O_QUE_PROVA_2}} |

Os testes ficam em [`{{PASTA_DOS_TESTES}}`]({{PASTA_DOS_TESTES}}).

## Compatibilidade

Claude Code e Claude Desktop, no {{SISTEMAS}}.

## Instalação manual

```bash
git clone https://github.com/thaleslaray/{{REPO}}.git ~/.claude/skills/{{SKILL}}
```

Abra o Claude Code de novo: a skill aparece como `{{SKILL}}`. Para atualizar: `git -C ~/.claude/skills/{{SKILL}} pull`. No Claude Desktop sem terminal: baixe `{{SKILL}}.skill` da [última versão](https://github.com/thaleslaray/{{REPO}}/releases/latest) e envie em **Configurações > Capacidades > Skills**.

## Estrutura do repositório

```text
SKILL.md             instruções que o Claude segue
references/          leitura sob demanda
scripts/             scripts que a skill roda
{{PASTA_1}}          {{PARA_QUE_SERVE_1}}
{{PASTA_2}}          {{PARA_QUE_SERVE_2}}
INSTALL.md           guia que o agente segue no "Instalar com um prompt"
```

## Limites conhecidos

- {{LIMITE_1}}
- {{LIMITE_2}}

## Contribuindo

Veja [CONTRIBUTING.md](CONTRIBUTING.md). Mudanças estão em [CHANGELOG.md](CHANGELOG.md). Para avisar de uma falha de segurança, veja [SECURITY.md](SECURITY.md).

## Licença

[MIT](LICENSE), Thales Laray.
