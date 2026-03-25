# Microsservico Conversor de Requisicao de Cabecalho

Projeto do freeCodeCamp para construir um microsservico em Node.js/Express que retorna informacoes do cabecalho HTTP da requisicao atual.

## O que este exercicio pede

Ao acessar a rota `/api/whoami`, a aplicacao deve responder em JSON com:

- `ipaddress`: o IP do cliente
- `language`: o valor do header `Accept-Language`
- `software`: o valor do header `User-Agent`

Exemplo de resposta:

```json
{
  "ipaddress": "203.0.113.7",
  "language": "pt-BR,pt;q=0.9",
  "software": "Mozilla/5.0 (Windows NT 10.0; Win64; x64)"
}
```

## O que entendemos do desafio

Esse projeto valida se sabemos:

- subir uma API simples com Express
- trabalhar com rotas HTTP
- ler headers da requisicao
- devolver JSON no formato esperado pelo avaliador do freeCodeCamp
- preparar a aplicacao para rodar em ambiente com proxy ou deploy

Em outras palavras, o foco nao e interface, banco de dados ou autenticacao. O foco e entender a requisicao HTTP e responder exatamente no contrato pedido.

## Implementacao deste projeto

Nesta versao:

- a rota principal `GET /api/whoami` ja esta implementada
- o app usa `trust proxy` para lidar melhor com plataformas de deploy
- a pagina inicial mostra a descricao do desafio e um preview da resposta da API

## Como rodar localmente

Instale as dependencias:

```bash
npm install
```

No PowerShell desta maquina, se `npm` estiver bloqueado pela Execution Policy, use:

```bash
npm.cmd install
npm.cmd start
```

Depois abra:

```text
http://localhost:3000
```

Endpoint da API:

```text
http://localhost:3000/api/whoami
```

## Deploy

Pode fazer deploy em qualquer plataforma que rode Node.js, como:

- Render
- Railway
- Glitch
- Vercel

Depois do deploy, teste a URL publica no verificador do freeCodeCamp.

## Estrutura principal

- `index.js`: servidor Express e rota da API
- `views/index.html`: pagina inicial com explicacao e exemplo
- `public/style.css`: estilos da interface

## Observacao

O avaliador do freeCodeCamp espera o comportamento da rota `/api/whoami`. Melhorias visuais ajudam na apresentacao, mas o mais importante para aprovacao continua sendo a resposta correta do endpoint.
