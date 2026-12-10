# {{NOME}}

**{{O_QUE_FAZ_EM_UMA_FRASE}}**

[![Licença MIT](https://img.shields.io/github/license/thaleslaray/{{REPO}})](LICENSE)
[![Versão](https://img.shields.io/github/v/release/thaleslaray/{{REPO}})](https://github.com/thaleslaray/{{REPO}}/releases/latest)
[![Testado no Cloudflare](https://img.shields.io/badge/testado%20no-Cloudflare-lightgrey)](#compatibilidade)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/imagens/demo-escuro.png">
  <img alt="{{O_QUE_A_IMAGEM_MOSTRA}}" src="docs/imagens/demo-claro.png">
</picture>

## Aviso de risco

> [!WARNING]
> {{RISCO_HONESTO}}

## Instalar com um prompt

Abra o **Claude Desktop** na aba **Code** (ou o Claude Code no terminal), cole o texto abaixo e envie:

```text
Instale o {{NOME}} seguindo o guia
https://raw.githubusercontent.com/thaleslaray/{{REPO}}/main/INSTALL.md
Leia o guia inteiro antes de rodar qualquer comando e me diga o que vai fazer.
```

> Prefere fazer à mão? Veja [Instalação manual](#instalação-manual).

## O que dá para fazer

- {{FUNCAO_1}}
- {{FUNCAO_2}}

## Instalação manual

1. Tenha uma conta Cloudflare (o plano gratuito serve: {{LIMITES}}).
2. `npm install` e `npx wrangler login`.
3. `npm run deploy`. O endereço aparece no fim.

## Quanto custa

{{CUSTO_HONESTO}}

## Compatibilidade

Cloudflare Workers ({{RECURSOS: D1, R2, KV}}).

## Segurança

Para avisar de uma falha, veja [SECURITY.md](SECURITY.md). O que mudou em cada versão está no [CHANGELOG.md](CHANGELOG.md).

## Licença

[MIT](LICENSE), Thales Laray.
