# ExpressJS — Base de API TypeScript

[🇺🇸 English](README.md) | [🇧🇷 Português](README.pt-BR.md)

Base mínima de API Express 4 escrita em TypeScript. Expõe uma rota de verificação de saúde e um endpoint de exemplo versionado.

## Endpoints

- `GET /` — retorna `{ "status": "ok" }`
- `GET /api/v1/hello` — retorna uma resposta JSON simples de hello world

## Tecnologias

- Node.js
- Express 4
- TypeScript
- CORS
- dotenv
- Nodemon

## Instalar e executar

```bash
yarn
yarn dev
```

O servidor utiliza a porta 3333 por padrão ou a porta informada pela variável de ambiente `PORT`.

## Compilar

```bash
yarn build
yarn start
```

A compilação utiliza a configuração TypeScript do repositório e o script de produção inicia os arquivos compilados.

## Configuração

O repositório inclui um exemplo `.env.example`. Copie-o para `.env` e configure os valores necessários. Não versione segredos reais.

## Status do projeto

Esta é uma pequena base/template de API, não uma aplicação comercial completa. É relacionada ao repositório `expressjs`, mas não inclui o módulo legado de rastreamento de eventos MySQL daquele repositório.

## Licença

Os metadados do pacote declaram MIT. Consulte os termos de licença do repositório antes de redistribuir.
