# Ao Redor dos EUA — React (Around The U.S.)

Projeto do curso de Desenvolvimento Front-end da TripleTen (Sprints 13 e 14).

O site "Ao Redor dos EUA" foi portado do JavaScript puro para o **React**: a marcação foi convertida em JSX e dividida em componentes funcionais, e o aplicativo se conecta à API para carregar e enviar dados (perfil, avatar, cartões, curtidas e exclusões).

## Funcionalidades

- Dados do usuário e cartões carregados da API do "EUA Afora" ao montar o aplicativo (uma única solicitação de cada).
- Contexto `CurrentUserContext` com o usuário atual, usado em `Main`, `Card` e nos pop-ups.
- Editar perfil (componentes controlados, valores iniciais vindos do usuário atual) e alterar avatar (usando `ref`).
- Adicionar novo cartão — ele aparece no início da lista.
- Curtir e remover curtida; a interface é atualizada pelo estado, sem manipular o DOM.
- Excluir cartão (apenas os do próprio usuário) com pop-up de confirmação "Tem certeza?".
- Pop-up de imagem ampliada; todos os pop-ups fecham pelo ícone de fechar.
- Layout responsivo (320 px a 1280 px) com a metodologia BEM.

## Tecnologias

- React 19 (componentes funcionais, JSX, hooks `useState`, `useEffect`, `useContext` e `useRef`, Context API)
- Vite
- CSS3 com BEM (Flexbox e Grid)
- ESLint

## Estrutura

```
src/
  main.jsx            ponto de entrada
  index.css           importa os estilos dos blocos
  blocks/  images/  vendor/
public/
  favicon.svg         ícone do site (servido pelo Vite)
  contexts/CurrentUserContext.js
  utils/api.js        classe Api e instância exportada
  components/
    App.jsx           estado (usuário, cartões, pop-up) e solicitações à API
    Header/Header.jsx
    Footer/Footer.jsx
    Main/Main.jsx
    Main/components/Card/Card.jsx
    Main/components/Popup/Popup.jsx
    Main/components/Popup/components/
      NewCard/  EditProfile/  EditAvatar/  ImagePopup/  RemoveCard/
```

## Como executar

```bash
npm install
npm run dev
```

O projeto abre em `http://localhost:3000`.

## Configuração do token

A API do "EUA Afora" exige um token pessoal. Crie um arquivo `.env` na raiz do projeto (veja o `.env.example`) com:

```
VITE_API_TOKEN=seu_token_da_api_aqui
```
