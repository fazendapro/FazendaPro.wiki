## 3.3. Stack Tecnológica

### Linguagens de Programação

**Backend:**
- **Go 1.24.2**: Linguagem principal para desenvolvimento do backend, escolhida por sua performance, simplicidade e excelente suporte para concorrência.

**Frontend:**
- **TypeScript 5.7.2**: Superset do JavaScript que adiciona tipagem estática, melhorando a manutenibilidade e reduzindo erros em tempo de desenvolvimento.

### Frameworks e Bibliotecas

**Backend:**

- **Chi Router v5.2.2**: Roteador HTTP leve e rápido para Go, utilizado para definir rotas e middlewares
- **GORM v1.30.0**: ORM (Object-Relational Mapping) para Go, facilitando operações com banco de dados
- **PostgreSQL Driver (gorm.io/driver/postgres)**: Driver para conexão com PostgreSQL
- **JWT (golang-jwt/jwt/v5)**: Biblioteca para geração e validação de tokens JWT
- **Bcrypt (golang.org/x/crypto)**: Biblioteca para hash de senhas
- **Sentry (getsentry/sentry-go)**: Monitoramento de erros e exceções
- **Godotenv (joho/godotenv)**: Gerenciamento de variáveis de ambiente

**Frontend:**

- **React 19.0.0**: Biblioteca JavaScript para construção de interfaces de usuário
- **React Router v7.4.0**: Roteamento para aplicações React
- **Vite 6.2.0**: Build tool e dev server extremamente rápido
- **Ant Design (antd) v5.24.2**: Biblioteca de componentes UI
- **Axios v1.8.4**: Cliente HTTP para fazer requisições à API
- **React Hook Form v7.54.2**: Biblioteca para gerenciamento de formulários
- **Yup v1.6.1**: Biblioteca para validação de schemas
- **React Query**: Gerenciamento de estado do servidor (implícito através de hooks customizados)
- **React Toastify v11.0.5**: Notificações toast
- **Chart.js v4.5.0 + React-Chartjs-2 v5.3.0**: Gráficos e visualizações
- **i18next v25.4.1 + React-i18next v15.4.1**: Internacionalização
- **jsPDF v3.0.3 + jsPDF-AutoTable v5.0.2**: Geração de PDFs
- **JWT-Decode v4.0.0**: Decodificação de tokens JWT no cliente

### Banco de Dados

- **PostgreSQL 15**: Sistema de gerenciamento de banco de dados relacional, escolhido por sua robustez, suporte a transações complexas e excelente performance.

### Ferramentas de Desenvolvimento e Gestão de Projeto

**Controle de Versão:**
- **Git**: Sistema de controle de versão distribuído
- **GitHub**: Plataforma de hospedagem de código e colaboração

**CI/CD:**
- **GitHub Actions**: Automação de workflows, testes e deploy

**Containerização:**
- **Docker**: Containerização de aplicações
- **Docker Compose**: Orquestração de containers multi-serviço

**Build e Deploy:**
- **Dokploy**: Plataforma de deploy (configurada via `dokploy.yml`)
- **Nginx**: Servidor web e reverse proxy para produção

**Desenvolvimento:**
- **Cursor**: Editor de código com IA
- **ESLint**: Linter para JavaScript/TypeScript
- **Vitest**: Framework de testes para frontend
- **Jest**: Framework de testes (configurado para alguns testes)
- **Testing Library**: Utilitários para testes de componentes React

**Monitoramento e Qualidade:**
- **Sentry**: Monitoramento de erros em produção
- **Coverage Tools**: Ferramentas de cobertura de código (Vitest Coverage, Go coverage)

**Documentação:**
- **Markdown**: Documentação do projeto
- **GitHub Wiki**: Documentação colaborativa (mencionado nos requisitos)