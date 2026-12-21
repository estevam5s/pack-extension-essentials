<p align="center">
  <img src="assets/nodejs-logo.png" alt="Logo Pack Essentials" width="128">
</p>

<h1 align="center">Pack Essentials</h1>

<p align="center">Todas as minhas extensões de produtividade para JavaScript e Node.js em um pacote.</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pack-extension-essentials"><img alt="Visual Studio Marketplace" src="https://img.shields.io/badge/Marketplace-0.0.2-0078D4"></a>
  <a href="https://github.com/estevam5s/pack-extension-essentials/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/estevam5s/pack-extension-essentials/actions/workflows/ci.yml/badge.svg"></a>
  <img alt="VS Code" src="https://img.shields.io/badge/VS%20Code-1.30.0%2B-2C2C32">
  <img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-2C2C32">
</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pack-extension-essentials">Marketplace</a> ·
  <a href="https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.pack-extension-essentials">Encaixe</a> ·
  <a href="CHANGELOG.md">Mudanças</a> ·
  <a href="https://github.com/estevam5s/pack-extension-essentials/issues">Problemas</a>
</p>

Instala os atalhos de NestJS, Fastify, Apollo e JavaScript, o tema do NestJS e os commits com emoji.

## Índice

- [Instalação](#instalação)
- [Como usar](#como-usar)
- [O que vem no pacote](#o-que-vem-no-pacote)
- [Desenvolvimento](#desenvolvimento)
- [Publicação e CI](#publicação-e-ci)
- [Problemas e sugestões](#problemas-e-sugestões)
- [Licença](#licença)

## Instalação

No VS Code, abra o painel de extensões (`Ctrl+Shift+X`), procure por **Pack Essentials** e clique em **Instalar**. Pelo terminal:

```bash
code --install-extension EstevamSouza.pack-extension-essentials
```

Também dá para baixar o `.vsix` nas [releases](https://github.com/estevam5s/pack-extension-essentials/releases) ou na [página da extensão na Encaixe](https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.pack-extension-essentials) e usar **Instalar do VSIX** no menu do painel de extensões.

## Como usar

1. Instale o pacote.
2. As extensões da lista abaixo são instaladas junto.
3. Para tirar uma delas, desinstale só ela no painel de extensões.

## O que vem no pacote

| Extensão | Identificador |
|---|---|
| [NestJS Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nestjs-snippets-for-vscode) | `EstevamSouza.nestjs-snippets-for-vscode` |
| [Emoji Commits](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.the-best-commited-for-vscode) | `EstevamSouza.the-best-commited-for-vscode` |
| [Ultimate Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.js-ultimate-snippets) | `EstevamSouza.js-ultimate-snippets` |
| [NestJS Full Color Theme](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nestjs-codes-vscode-theme) | `EstevamSouza.nestjs-codes-vscode-theme` |
| [Fastify Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.fastify-snippets-for-vscode) | `EstevamSouza.fastify-snippets-for-vscode` |
| [C and C++ Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.csnippetsforvscode) | `EstevamSouza.csnippetsforvscode` |
| [Apollo Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.apollo-snippets) | `EstevamSouza.apollo-snippets` |

## Desenvolvimento

```bash
git clone https://github.com/estevam5s/pack-extension-essentials.git
cd pack-extension-essentials
node scripts/verificar.mjs   # confere arquivos, JSON, comandos e chaves esquecidas
npm run empacotar             # gera o .vsix
```

Para testar no editor, abra a pasta no VS Code e aperte `F5`, ou instale o `.vsix` gerado com `code --install-extension pack-extension-essentials-0.0.2.vsix`.

## Publicação e CI

Cada envio para a `main` passa pelo [GitHub Actions](.github/workflows/ci.yml): confere a extensão e gera o pacote.

Uma tag de versão publica:

```bash
npm version patch            # sobe a versão e cria a tag
git push --follow-tags
```

Se a versão do `package.json` ainda não saiu, crie só a tag: `git tag v0.0.2 && git push origin v0.0.2`.

O fluxo envia o `.vsix` e o código para a [Encaixe](https://lojaextensoes.sysresearch.com.br), que publica no Visual Studio Marketplace, e cria a release aqui com o pacote anexado. O repositório não guarda senha: a loja confere a identidade que o próprio GitHub assina em cada execução e só aceita a extensão deste repositório. Antes de criar a tag, escreva a versão nova no [CHANGELOG.md](CHANGELOG.md).

## Problemas e sugestões

Abra uma [issue](https://github.com/estevam5s/pack-extension-essentials/issues) com a versão do VS Code, o que você fez e o que esperava ver. O que mudou em cada versão está no [CHANGELOG.md](CHANGELOG.md).

## Licença

[MIT](LICENSE). O pacote parte de um projeto MIT de Hermes Gjini (afractal). O aviso original está no arquivo de licença.
