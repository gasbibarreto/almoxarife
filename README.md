# Almoxarife - Sistema de Controle de Estoque

Um sistema de controle de estoque desenvolvido com Vue.js 3 e Vite.

## 📋 Descrição

Almoxarife é uma aplicação web para gerenciamento de estoque que permite:
- Controle de materiais e produtos
- Registro de entradas e saídas
- Dashboard com visão geral do estoque
- Interface moderna e responsiva

## 🚀 Tecnologias Utilizadas

- **Vue.js 3** - Framework JavaScript progressivo
- **Vite** - Build tool e dev server
- **CSS3** - Estilização moderna com Flexbox e Grid
- **HTML5** - Estrutura semântica

## 📦 Instalação

1. Clone o repositório:
```bash
git clone [url-do-repositorio]
cd almoxarife
```

2. Instale as dependências:
```bash
npm install
```

## 🛠️ Desenvolvimento

Para iniciar o servidor de desenvolvimento:

```bash
npm run dev
```

A aplicação estará disponível em `http://localhost:5173` (ou outra porta disponível).

## 🏗️ Build para Produção

Para criar uma versão otimizada para produção:

```bash
npm run build
```

Para visualizar a build de produção:

```bash
npm run preview
```

## 📁 Estrutura do Projeto

```
almoxarife/
├── src/
│   ├── components/
│   │   ├── Dashboard.vue      # Página principal do dashboard
│   │   ├── Login.vue          # Componente de login
│   │   └── Sidebar.vue        # Barra lateral de navegação
│   ├── assets/
│   │   ├── base.css           # Estilos base
│   │   └── main.css           # Estilos principais
│   ├── App.vue                # Componente raiz
│   └── main.js                # Ponto de entrada
├── public/
│   └── favicon.ico
├── index.html
├── package.json
└── vite.config.js
```

## 🎨 Funcionalidades

### Dashboard
- Visão geral do estoque
- Cards com estatísticas principais
- Tabela de últimos registros
- Layout responsivo

### Sidebar
- Navegação entre seções
- Design moderno com cores azuis
- Posicionamento sticky

### Login
- Formulário de autenticação
- Validação de campos obrigatórios

## 🔧 Configuração

### Vite
O projeto usa Vite como build tool. Para customizar a configuração, edite o arquivo `vite.config.js`.

### Estilos
Os estilos estão organizados em:
- `src/assets/base.css` - Variáveis CSS e estilos base
- `src/assets/main.css` - Estilos globais da aplicação
- Componentes individuais com `<style scoped>`

## 📱 Responsividade

A aplicação é totalmente responsiva e funciona bem em:
- Desktop (1024px+)
- Tablet (768px - 1023px)
- Mobile (< 768px)

## 🚀 Deploy

Para fazer deploy da aplicação:

1. Execute o build de produção:
```bash
npm run build
```

2. Os arquivos otimizados estarão na pasta `dist/`

3. Faça upload dos arquivos da pasta `dist/` para seu servidor web

## 🤝 Contribuição

1. Faça um fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request


---

Desenvolvido com ❤️ usando Vue.js 3
