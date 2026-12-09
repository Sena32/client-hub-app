<div align="center">

# Client Hub App

**Front-end em React e TypeScript para cadastro de clientes, com login JWT e mapa pelo CEP, consumindo a Client Hub API.**

![Linguagem](https://img.shields.io/github/languages/top/Sena32/client-hub-app)
![Status](https://img.shields.io/badge/status-estudo-yellow)

[Documentação](docs/) · [Reportar problema](https://github.com/Sena32/client-hub-app/issues)

</div>

## Sobre

Aplicação feita em 2021 como desafio técnico. Ela consome a [client-hub-api](https://github.com/Sena32/client-hub-api) (Django REST) para autenticar usuários com JWT e gerenciar clientes, e mostra no mapa o endereço buscado pelo CEP.

## Funcionalidades

- Login com JWT e cadastro de usuário
- Listagem, cadastro, edição e exclusão de clientes
- Busca de coordenadas pelo CEP (Google Geocoding) e exibição no mapa
- Token enviado automaticamente nas requisições, com logout em respostas 401 e 403

## Stack

React 17 · TypeScript · Redux + Redux-Saga · Formik · styled-components · React-Bootstrap · Material-UI · Axios · google-map-react

## Como rodar

Pré-requisitos: Node.js e a [client-hub-api](https://github.com/Sena32/client-hub-api) rodando em `http://localhost:8000`.

```bash
yarn install   # ou npm install
yarn start     # abre em https://localhost:3000
```

Variáveis de ambiente e configuração do mapa em [docs/SETUP.md](docs/SETUP.md).

## Testes

Ainda não há testes automatizados. Próximo passo: testes das sagas e do formulário de cliente com Testing Library.

## Documentação

- [Arquitetura](docs/ARCHITECTURE.md): rotas, estado com Redux-Saga, integração com a API e pontos de atenção
- [Setup](docs/SETUP.md): variáveis de ambiente, chave do Google Maps e execução

## O que estudei aqui

- React com TypeScript e estado global com Redux-Saga (padrão ducks)
- Autenticação JWT no front-end com interceptor do Axios
- Formulários com Formik e integração com mapas e geocodificação
- Integração entre front-end e uma API Django REST

## Roadmap

- [x] Login, cadastro de usuário e CRUD de clientes
- [x] Mapa a partir do CEP
- [ ] Ler a chave do Google Maps só de variável de ambiente e tirar o `.env` do repositório
- [ ] Corrigir a sessão que se perde ao recarregar a página e o usuário fixo no `AuthProvider`
- [ ] Tratar CEP sem resultado e não engolir erros no interceptor
- [ ] Remover sobras de template (módulo `books` e barra lateral duplicada)
- [ ] Testes e migração do Create React App para Vite

---
<div align="center">

Feito por <a href="https://github.com/Sena32">Ailton Sena</a>

[![GitHub Badge](https://img.shields.io/badge/Ailton_Sena-000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Sena32/)
[![Linkedin Badge](https://img.shields.io/badge/Ailton_Sena-000?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ailtonsenap/)

</div>
