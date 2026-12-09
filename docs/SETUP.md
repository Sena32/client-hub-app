# Setup: Client Hub App

## Pré-requisitos

| Ferramenta | Versão | Como verificar |
|---|---|---|
| Node.js | 14+ | `node --version` |
| yarn ou npm | qualquer recente | `yarn --version` |
| client-hub-api | rodando em `http://localhost:8000` | veja o [setup da API](https://github.com/Sena32/client-hub-api/blob/master/docs/SETUP.md) |

## Variáveis de ambiente

O projeto lê um arquivo `.env` na raiz. O Create React App só expõe ao navegador as variáveis que começam com `REACT_APP_`.

| Variável | Obrigatória | Descrição | Exemplo |
|---|---|---|---|
| `REACT_APP_API_HOST` | não | URL da client-hub-api | `http://localhost:8000/` |
| `API_KEY_GOOGLE_MAP` | sim, para o mapa | Chave do Google Maps (Maps JavaScript API e Geocoding API) | `<sua-chave>` |
| `API_KEY_FACEBOOK` | não | Chave do login com Facebook (não usada hoje) | `<sua-chave>` |

Hoje o código não lê `API_KEY_GOOGLE_MAP`: a chave está escrita nos componentes do mapa e do formulário. Para usar a sua, troque os dois pontos por `process.env.REACT_APP_GOOGLE_MAPS_KEY` e renomeie a variável. No Google Cloud, restrinja a chave por referenciador HTTP e pelas APIs usadas.

## Rodando localmente

```bash
git clone https://github.com/Sena32/client-hub-app.git
cd client-hub-app
yarn install
yarn start
```

O `start` usa HTTPS (`HTTPS=true`), então o endereço é https://localhost:3000. O navegador vai avisar sobre o certificado local.

## Comandos

| Comando | Uso |
|---|---|
| `yarn start` | Servidor de desenvolvimento com HTTPS |
| `yarn build` | Build de produção em `build/` |
| `yarn test` | Testes (ainda não há) |

## Problemas comuns

| Sintoma | Solução |
|---|---|
| Login falha ou a lista vem vazia | Confira se a client-hub-api está rodando e se `REACT_APP_API_HOST` aponta para ela. |
| Erro de CORS | Libere `https://localhost:3000` em `CORS_ALLOWED_ORIGINS` na API. |
| O mapa não carrega | A chave do Google está inválida ou restrita; configure a sua como descrito acima. |
| A sessão some ao recarregar | Bug conhecido (registrado no roadmap). |
