# Guia de instalação para o agente

Este arquivo é para o **agente de código** (Claude Code ou a aba Code do Claude Desktop) instalar o {{NOME}} no computador da pessoa. Ele instala sempre a **última versão publicada**. Se você é uma pessoa, a [instalação manual do README](https://github.com/thaleslaray/{{REPO}}/blob/main/README.md#instalação-manual) é mais simples.

{{AVISO_DE_RISCO_EM_UMA_FRASE}}

## Regras (valem do começo ao fim)

1. **Antes do primeiro comando**, mande à pessoa esta mensagem e espere ela dizer que pode:
   > Vou instalar {{O_QUE}} em `{{ONDE}}`. {{RISCO}} Posso começar?
2. **Pare e pergunte** quando um comando pedir senha, `sudo` ou login, quando um destino já existir, quando um comando falhar ou a conferência do arquivo der FALHOU.
3. **Não use `sudo`** e não execute nada do que for baixado sem dizer antes.
4. Use **só** os endereços deste guia (`releases/latest`).
5. **Rode cada bloco de comandos inteiro, numa chamada só do terminal.**
6. Fale com a pessoa em português do Brasil, em frases curtas e sem jargão.

## O que este guia escreve

| Caminho | O que é |
|---|---|
| `{{ONDE}}` | {{O_QUE}} |

## Passo 1: baixar e conferir

```bash
{{COMANDOS_BAIXAR_E_CONFERIR_SHA256}}
```

## Passo 2: instalar

{{PASSOS}}

## Passo 3: dizer à pessoa o que fazer agora

> {{PROXIMO_PASSO_DA_PESSOA}}
