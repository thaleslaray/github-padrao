# Padrão GitHub

**O modelo que todo repositório do Thales segue: README na mesma ordem, os arquivos certos e release automática.**

[![Licença MIT](https://img.shields.io/github/license/thaleslaray/github-padrao)](LICENSE)
[![Versão](https://img.shields.io/github/v/release/thaleslaray/github-padrao)](https://github.com/thaleslaray/github-padrao/releases/latest)
[![Testado no macOS](https://img.shields.io/badge/testado%20no-macOS-lightgrey)](#compatibilidade)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/imagens/demo-escuro.svg">
  <img alt="A conferência de um repositório: o que está no padrão e o que falta" src="docs/imagens/demo-claro.svg">
</picture>

> [!NOTE]
> As regras estão em [PADRAO.md](PADRAO.md). Este README só explica como usar.

## Instalar

Há dois jeitos de usar o padrão.

**Repositório novo.** Clique em **Use this template**, no alto desta página, e escolha um nome. O repositório nasce com tudo daqui. Depois troque o README por um dos modelos de `modelos/`.

**Repositório que já existe.** Com a skill `padrao-github` instalada, peça ao Claude:

```text
Confere se o meu repositório ~/Projetos/meu-repo está no padrão.
```

O Claude mostra o que falta e só muda alguma coisa com o seu sim.

## O que vem aqui

| Arquivo | Para quê |
|---|---|
| [PADRAO.md](PADRAO.md) | As regras, com o porquê de cada uma |
| `modelos/extensao-mcp.md` | README de extensão do Claude Desktop |
| `modelos/skill.md` | README de skill |
| `modelos/sistema-cloudflare.md` | README de sistema na Cloudflare |
| `modelos/INSTALL.md` | Guia de "Instalar com um prompt" |
| `modelos/SECURITY.md`, `CHANGELOG.md`, `CONTRIBUTING.md` | Os outros arquivos obrigatórios |
| `.github/workflows/release.yml` | Release automática pela marca `vX.Y.Z` |

Nos modelos, troque cada `{{MARCADOR}}` pelo texto do seu projeto.

## Release automática

Abra `.github/workflows/release.yml` e preencha o bloco `env`: o arquivo com a versão (ex.: `package.json`), o comando de build e os anexos. Depois:

```bash
git tag v1.2.3 && git push origin v1.2.3
```

Se a marca não bater com a versão, ou o CHANGELOG não tiver a seção `## 1.2.3`, a release não sai.

## Compatibilidade

Testado no macOS com GitHub Actions. A conferência roda em Node 18 ou mais novo.

## Segurança

Para avisar de uma falha, veja [SECURITY.md](SECURITY.md). O que mudou em cada versão está no [CHANGELOG.md](CHANGELOG.md).

## Licença

[MIT](LICENSE), Thales Laray.
