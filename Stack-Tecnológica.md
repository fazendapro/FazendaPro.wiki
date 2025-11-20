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

## 3.4. Considerações de Segurança

### Autenticação e Autorização

**Autenticação JWT:**
- Tokens JWT com expiração de 24 horas para access tokens
- Refresh tokens com validade de 7 dias armazenados no banco de dados
- Algoritmo HS256 para assinatura de tokens
- Tokens incluem informações do usuário (ID, email, farm_id)
- Middleware de autenticação valida tokens em todas as rotas protegidas

**Gerenciamento de Senhas:**
- Senhas armazenadas com hash Bcrypt (custo 12)
- Salt único para cada senha
- Senhas nunca retornadas nas respostas da API
- Validação de credenciais antes de gerar tokens

**Session Management:**
- Refresh tokens podem ser revogados através de logout
- Invalidação de sessões através da remoção de refresh tokens

### Criptografia e Proteção de Dados

**Dados Sensíveis:**
- Variáveis de ambiente para configurações sensíveis (JWT secret, credenciais de banco)
- Arquivo `.env` não versionado no controle de código
- Credenciais de banco de dados não expostas no código

**Comunicação:**
- HTTPS recomendado para produção (configurável via Nginx)
- Headers de segurança configurados no Nginx

### Proteção contra Vulnerabilidades Web

**SQL Injection:**
- Uso de ORM (GORM) com prepared statements
- Parâmetros sempre passados de forma segura
- Queries não construídas através de concatenação de strings

**Cross-Site Scripting (XSS):**
- Sanitização de dados de entrada
- Content Security Policy configurada no Nginx
- React automaticamente escapa conteúdo renderizado

**Cross-Site Request Forgery (CSRF):**
- Tokens CSRF implementados no frontend (contexto csrf-token)
- Validação de origem das requisições

**Input Validation:**
- Validação de dados no backend (handlers)
- Validação de schemas no frontend (Yup)
- Validação de tipos através de TypeScript

**CORS (Cross-Origin Resource Sharing):**
- Middleware CORS configurado no backend
- Controle de origens permitidas
- Headers CORS configuráveis via variáveis de ambiente

### Logs de Auditoria e Monitoramento

**Monitoramento de Erros:**
- Integração com Sentry para captura de erros em produção
- Logging estruturado no backend
- Rastreamento de erros com contexto completo

**Auditoria:**
- Timestamps automáticos (CreatedAt, UpdatedAt) em todos os modelos
- Histórico de alterações através de campos de auditoria
- Logs de operações críticas

### Boas Práticas Implementadas

1. **Princípio do Menor Privilégio**: Usuários têm acesso apenas aos dados de suas fazendas
2. **Validação em Múltiplas Camadas**: Validação no frontend e backend
3. **Tratamento de Erros**: Erros tratados de forma adequada sem expor informações sensíveis
4. **Headers de Segurança**: Configuração de headers de segurança no Nginx
5. **Separação de Ambientes**: Diferentes configurações para desenvolvimento e produção
6. **Backup e Recuperação**: Estrutura preparada para backups do banco de dados

### Vulnerabilidades Mitigadas

- **Força Bruta**: Rate limiting pode ser implementado (não explicitamente configurado, mas estrutura permite)
- **Token Replay**: Tokens com expiração curta e refresh tokens revogáveis
- **Man-in-the-Middle**: HTTPS recomendado para produção
- **Exposição de Dados**: Dados sensíveis não retornados nas respostas
- **Injeção de Código**: Uso de ORM e validação de entrada

