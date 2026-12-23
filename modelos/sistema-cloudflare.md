<div align="center">

<img src="docs/banner.svg" alt="{{NOME}}: {{FRASE_CURTA}} {{O_QUE_O_FLUXO_MOSTRA}}" width="100%">

**{{O_QUE_FAZ_EM_UMA_FRASE}}**

[![Versão](https://img.shields.io/badge/vers%C3%A3o-{{VERSAO}}-blue)](CHANGELOG.md)
[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-f38020)](https://developers.cloudflare.com/workers/)
[![Node](https://img.shields.io/badge/node-%E2%89%A5{{NODE}}-339933)](https://nodejs.org)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green)](LICENSE)

</div>

<details>
<summary>Sumário</summary>

- [Por que usar](#por-que-usar)
- [Instalar com um prompt](#instalar-com-um-prompt)
- [Uso](#uso)
- [Quanto custa](#quanto-custa)
- [Como é testado](#como-é-testado)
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

<!-- Se houver risco real (dado de terceiros, cobrança, API não oficial), coloque aqui:
## Aviso de risco

> [!WARNING]
> {{RISCO_HONESTO}}
-->

## Instalar com um prompt

Abra o **Claude Desktop** na aba **Code** (ou o Claude Code no terminal), cole o texto abaixo e envie:

```text
Instale o {{NOME}} seguindo o guia
https://raw.githubusercontent.com/thaleslaray/{{REPO}}/main/INSTALL.md
Leia o guia inteiro antes de rodar qualquer comando e me diga o que vai fazer.
```

> [!NOTE]
> Precisa de uma conta Cloudflare (o plano gratuito serve) e Node {{NODE}} ou mais novo. Prefere fazer à mão? Veja [Instalação manual](#instalação-manual).

## Uso

{{ONDE_SE_USA: no navegador, no claude.ai, pelo endereço que aparece no fim da instalação.}}

```text
{{PEDIDO_1}}
```

```text
{{PEDIDO_2}}
```

<!-- Se houver mais de um modo ou plano, coloque aqui a tabela:
| | {{MODO_A}} | {{MODO_B}} |
|---|---|---|
| Roda onde | | |
| Melhor para | | |
| Precisa de | | |
-->

## Quanto custa

{{CUSTO_HONESTO}} Recursos usados: {{RECURSOS: D1, R2, KV}}.

## Como é testado

| Teste | O que prova |
|---|---|
| {{TESTE_1}} | {{O_QUE_PROVA_1}} |
| {{TESTE_2}} | {{O_QUE_PROVA_2}} |

## Instalação manual

1. Tenha uma conta Cloudflare (o plano gratuito serve: {{LIMITES}}).
2. `npm install` e `npx wrangler login`.
3. `npm run deploy`. O endereço aparece no fim.

## Estrutura do repositório

```text
src/                 o Worker
wrangler.jsonc       configuração da Cloudflare
{{PASTA_1}}          {{PARA_QUE_SERVE_1}}
INSTALL.md           guia que o agente segue no "Instalar com um prompt"
```

## Limites conhecidos

- {{LIMITE_1}}
- {{LIMITE_2}}

## Contribuindo

Veja [CONTRIBUTING.md](CONTRIBUTING.md). Mudanças estão em [CHANGELOG.md](CHANGELOG.md). Para avisar de uma falha de segurança, veja [SECURITY.md](SECURITY.md).

## Licença

[MIT](LICENSE), Thales Laray.
