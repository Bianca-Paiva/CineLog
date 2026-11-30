# CineLog 🎬

O **CineLog** é um aplicativo desenvolvido com React Native e Expo para organizar e explorar um catálogo de filmes, séries e animes. A aplicação apresenta os títulos por categoria e permite visualizar informações detalhadas de cada obra.

## ✨ Funcionalidades

- Catálogo dividido em **filmes, séries e animes**.
- Filtro para visualizar todos os títulos ou apenas uma categoria.
- Cards com título, ano, gênero e representação visual.
- Tela de detalhes com gênero, ano e sinopse.
- Modal com animação para apresentar os detalhes do item selecionado.
- Interface com tema escuro.

## 🛠️ Tecnologias utilizadas

- **React Native:** desenvolvimento da interface mobile.
- **JavaScript:** lógica da aplicação.
- **Expo:** ambiente e ferramentas para executar o aplicativo.
- **React Hooks (useState):** gerenciamento dos estados de seleção e filtro.
- **Expo Status Bar:** configuração da barra de status.

## 📁 Estrutura do projeto

```text
CineLog/
├── assets/
│   ├── android-icon-background.png
│   ├── android-icon-foreground.png
│   ├── android-icon-monochrome.png
│   ├── favicon.png
│   ├── icon.png
│   └── splash-icon.png
├── components/
│   ├── Botao.js
│   ├── CartaoFilme.js
│   ├── Emblema.js
│   ├── ModalDetalhes.js
│   └── Titulo.js
├── App.js
├── app.json
├── index.js
├── package.json
└── README.md
```

## 🚀 Como executar o projeto

### Pré-requisitos

- Node.js instalado.
- npm.
- Expo Go no celular ou emulador Android/iOS configurado.

### Instalação

1. Clone o repositório:

```bash
git clone https://github.com/Bianca-Paiva/CineLog.git
```

2. Entre na pasta do projeto:

```bash
cd CineLog
```

3. Instale as dependências:

```bash
npm install
```

4. Inicie o Expo:

```bash
npx expo start
```

5. Escaneie o QR Code com o Expo Go ou execute em um emulador compatível.

## 📚 Organização dos componentes

- **App.js:** mantém o catálogo, controla o filtro de categorias e o item selecionado.
- **CartaoFilme.js:** apresenta as informações resumidas de cada título.
- **ModalDetalhes.js:** exibe os detalhes e a sinopse do título selecionado.
- **Botao.js:** componente reutilizável de botão.
- **Emblema.js:** apresenta o gênero em formato de etiqueta.
- **Titulo.js:** exibe os títulos das seções.

## 📝 Sobre os dados

Os títulos e suas informações estão cadastrados diretamente em uma lista local no arquivo `App.js`. O projeto não utiliza, no estado atual, uma API externa ou banco de dados.

---

Desenvolvido por [Bianca Paiva](https://github.com/Bianca-Paiva).
