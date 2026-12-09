# Arquitetura: Client Hub App

## Visão geral

SPA em **React 17 + TypeScript** criada com Create React App. O estado dos clientes e usuários fica no Redux, e as chamadas à API são feitas por sagas do Redux-Saga. A autenticação usa Context API e guarda o token JWT no Local Storage; um interceptor do Axios envia o token em todas as requisições.

```mermaid
flowchart LR
    Browser[Navegador] --> Routes[Rotas<br/>SignRoutes e PrivateRoutes]
    Routes --> Auth[Context de autenticação<br/>contexts/auth.tsx]
    Routes --> Pages[Páginas<br/>Login, Users, Client]
    Pages --> Store[Redux store<br/>ducks/clients, ducks/users]
    Store --> Sagas[Sagas]
    Sagas --> Api[services/api.ts<br/>Axios + Bearer token]
    Api --> Backend[(client-hub-api<br/>Django REST)]
    Pages --> Google[Google Geocoding<br/>e google-map-react]
```

## Rotas

| Rota | Página | Acesso |
|---|---|---|
| `/Login` | Login | público |
| `/Account` | Cadastro de usuário | público |
| `/app` e `/app/clients` | Listagem de clientes | privado |
| `/app/clients/new` | Cadastro de cliente | privado |
| `/app/clients/update/:id` | Edição de cliente | privado |

## Módulos

| Módulo | Responsabilidade | Pasta |
|---|---|---|
| Rotas | Rotas públicas e privadas (`AuthRoute`) | `src/routes` |
| Autenticação | Login, sessão e token | `src/contexts/auth.tsx`, `src/services/auth.ts` |
| API | Cliente Axios com interceptors | `src/services/api.ts` |
| Store | Actions, reducers e sagas de clientes e usuários | `src/store/ducks` |
| Páginas | Login, cadastro de usuário e telas de cliente | `src/pages` |
| Componentes | Mapa, formulários, tabela, modal e outros | `src/components` |
| Layout | Barra superior, barra lateral e rodapé | `src/layout` |

## Integração com a API

A URL base vem de `REACT_APP_API_HOST` (padrão `http://localhost:8000/`). Os endpoints usados são os da [client-hub-api](https://github.com/Sena32/client-hub-api): `token/`, `register/` e `clients/`.

## Pontos de atenção

- A chave do Google Maps está escrita no código (`src/components/Map/index.tsx` e `src/pages/Client/components/CreateForm/index.tsx`) e no `.env` versionado. Ela precisa ser revogada ou restringida e lida só de variável de ambiente.
- A sessão se perde ao recarregar a página, e o `AuthProvider` usa um usuário fixo.
- O interceptor de resposta registra o erro e o engole, então as telas não recebem a falha.
- Sobras de template: o módulo `books` em `store/ducks` e as pastas `layout/SideBar` e `layout/siderbar`.
- Não há testes.
