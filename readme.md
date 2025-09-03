# Projeto Nuxt

Este é um projeto desenvolvido com [Nuxt.js](https://nuxt.com/), um framework Vue.js para aplicações web modernas.

## Pré-requisitos

Antes de começar, certifique-se de ter instalado em sua máquina:

- [Node.js](https://nodejs.org/) (versão 18.x ou superior)
- [npm](https://www.npmjs.com/) ou [yarn](https://yarnpkg.com/) ou [pnpm](https://pnpm.io/)

## Instalando o Framework Nuxt

### Instalação Global (Recomendado)
Para usar o Nuxt CLI globalmente:

```bash
# npm
npm install -g nuxi@latest

# yarn
yarn global add nuxi@latest

# pnpm
pnpm add -g nuxi@latest
```

### Verificar Instalação
Para verificar se o Nuxt foi instalado corretamente:

```bash
nuxi --version
```

### Adicionando o Nuxt a um Projeto Vue Existente
Para adicionar o Nuxt a um projeto Vue existente:

```bash
# npm
npm install nuxt@latest

# yarn
yarn add nuxt@latest

# pnpm
pnpm add nuxt@latest
```

## Criando um Novo Projeto Nuxt

Para criar um novo projeto Nuxt do zero:

```bash
# npm
npx nuxi@latest init <nome-do-projeto>

# yarn
yarn dlx nuxi@latest init <nome-do-projeto>

# pnpm
pnpm dlx nuxi@latest init <nome-do-projeto>
```

Depois navegue até o diretório do projeto:
```bash
cd <nome-do-projeto>
```

## Instalação

### Para um projeto existente:

1. Clone o repositório:
```bash
git clone <url-do-repositorio>
cd <nome-do-projeto>
```

2. Instale as dependências:

```bash
# npm
npm install

# yarn
yarn install

# pnpm
pnpm install
```

## Scripts Disponíveis

### Desenvolvimento
Para iniciar o servidor de desenvolvimento:

```bash
# npm
npm run dev

# yarn
yarn dev

# pnpm
pnpm dev
```

O projeto estará disponível em `http://localhost:3000`

### Build
Para gerar a versão de produção:

```bash
# npm
npm run build

# yarn
yarn build

# pnpm
pnpm build
```

### Preview
Para visualizar a versão de produção localmente:

```bash
# npm
npm run preview

# yarn
yarn preview

# pnpm
pnpm preview
```

### Análise
Para analisar o bundle de produção:

```bash
# npm
npm run analyze

# yarn
yarn analyze

# pnpm
pnpm analyze
```

## Estrutura do Projeto

```
.
├── assets/          # Recursos não compilados (SCSS, imagens, etc.)
├── components/      # Componentes Vue reutilizáveis
├── composables/     # Composables do Vue
├── layouts/         # Layouts da aplicação
├── middleware/      # Middleware personalizado
├── pages/           # Páginas da aplicação (roteamento automático)
├── plugins/         # Plugins do Nuxt
├── public/          # Arquivos estáticos
├── server/          # API routes do servidor
├── utils/           # Funções utilitárias
├── nuxt.config.ts   # Configuração do Nuxt
└── package.json     # Dependências e scripts
```

## Tecnologias Utilizadas

- [Nuxt 3](https://nuxt.com/)
- [Vue 3](https://vuejs.org/)
- [TypeScript](https://www.typescriptlang.org/)
- [Tailwind CSS](https://tailwindcss.com/) (se aplicável)

## Documentação

Para mais informações sobre o Nuxt.js, consulte a [documentação oficial](https://nuxt.com/docs).

## Licença

Este projeto está sob a licença MIT.