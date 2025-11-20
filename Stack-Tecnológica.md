# 3. Especificação Técnica

Descrição detalhada da proposta, incluindo requisitos de software, protocolos, algoritmos, procedimentos, formatos de dados, etc.

## 3.1. Requisitos de Software

### Lista de Requisitos

#### Requisitos Funcionais (RF)

**RF01 - Acessar o Sistema**
- RF01.01 O sistema deve permitir que o usuário faça o login na plataforma com seus credenciais.
- RF01.02 O sistema deve validar as credenciais do usuário e conceder acesso apenas para os usuários que geraram o token.
- RF01.03 O sistema deve permitir o registro de novos usuários.
- RF01.04 O sistema deve fornecer mecanismo de renovação de tokens (refresh token).

**RF02 - Adicionar um Animal**
- RF02.01 O sistema deve permitir que o usuário cadastre um novo animal no sistema.
- RF02.02 O sistema deve permitir incluir dados do animal como, no mínimo: identificação (nome e número do brinco), data de nascimento, genitora, filho (caso exista), raça, sexo e informações de saúde (vacinas).
- RF02.03 O sistema deve permitir upload de fotos do animal.

**RF03 - Gerenciar o Animal**
- RF03.01 O sistema deve permitir que o usuário edite ou exclua as informações de um animal já cadastrado.
- RF03.02 O sistema deve oferecer a opção de exportar o histórico do animal em formato PDF.
- RF03.03 O sistema deve permitir buscar animais por diferentes critérios (número do brinco, nome, sexo, etc.).

**RF04 - Gerenciar Coleta de Leite**
- RF04.01 O sistema deve permitir que o usuário registre coletas de leite por animal.
- RF04.02 O sistema deve calcular estatísticas de produção de leite.
- RF04.03 O sistema deve identificar as top produtoras de leite.

**RF05 - Analisar Dashboards**
- RF05.01 O sistema deve fornecer dashboards com informações analíticas sobre os animais, como produção de leite, saúde geral, e tendências de desempenho.
- RF05.02 O sistema deve apresentar gráficos e visualizações de dados.

**RF06 - Inserir Informações do Animal**
- RF06.01 O sistema deve permitir que o usuário insira informações adicionais sobre o animal, como registros de vacinas, alimentação, tratamentos ou eventos, como nascimento de filhotes.

**RF07 - Registrar Peso do Animal por Mês/Semana**
- RF07.01 O sistema deve permitir que o usuário registre o peso do animal em intervalos regulares (mensal ou semanal).
- RF07.02 O sistema deve armazenar esses registros para acompanhamento do desenvolvimento do animal.
- RF07.03 O sistema deve permitir a edição ou exclusão desses registros.

**RF08 - Mudar de Lote**
- RF08.01 O sistema deve mudar automaticamente o lote ao qual um animal pertence dependendo da sua produção de leite.

**RF09 - Definir Data de Prenhez**
- RF09.01 O sistema deve permitir que o usuário registre a data de prenhez de uma vaca.
- RF09.02 O sistema deve notificar o usuário (via WhatsApp) quando a data de prenhez estiver próxima do parto, 20 dias antes.
- RF09.03 O sistema deve permitir visualizar as próximas vacas a parir.

**RF10 - Vender o Animal**
- RF10.01 O sistema deve permitir que o usuário registre a venda de um animal.
- RF10.02 O sistema deve atualizar o status do animal para "vendido" e registrar a data da venda.
- RF10.03 O sistema deve oferecer a opção de exportar o histórico do animal em PDF no momento da venda.
- RF10.04 O sistema deve permitir verificar o histórico de todas as vendas dentro do módulo de vendas.
- RF10.05 O sistema deve fornecer estatísticas e relatórios de vendas.

**RF11 - Cadastrar Vacinas**
- RF11.01 O sistema deve permitir que o usuário cadastre a vacina para que depois ela seja vinculada ao animal.
- RF11.02 O sistema deve permitir a pesquisa de vacinas por datas.

**RF12 - Gerenciar Fazendas**
- RF12.01 O sistema deve permitir que o usuário gerencie múltiplas fazendas.
- RF12.02 O sistema deve permitir a seleção de fazenda ativa.
- RF12.03 O sistema deve organizar as informações através de módulos dentro de um menu lateral (Dashboard, Vacas, Fornecedores, Vendas, Estoque).

**RF13 - Gerenciar Dívidas**
- RF13.01 O sistema deve permitir o cadastro e gerenciamento de dívidas.
- RF13.02 O sistema deve fornecer totais de dívidas por pessoa.
- RF13.03 O sistema deve permitir paginação de dívidas.

**RF14 - Sair da Plataforma**
- RF14.01 O sistema deve permitir que o usuário faça o logout da plataforma.
- RF14.02 O sistema deve invalidar os tokens de autenticação ao fazer logout.

#### Requisitos Não-Funcionais (RNF)

**RNF01 - Performance**
- RNF01.01 O sistema deve responder a requisições em menos de 2 segundos em condições normais de uso.
- RNF01.02 O sistema deve suportar múltiplos usuários simultâneos.
- RNF01.03 O sistema deve otimizar consultas ao banco de dados.

**RNF02 - Usabilidade**
- RNF02.01 A interface deve ser intuitiva e fácil de usar.
- RNF02.02 O sistema deve ser responsivo e funcionar em dispositivos móveis e desktop.
- RNF02.03 O sistema deve fornecer feedback visual adequado para todas as ações do usuário.

**RNF03 - Segurança**
- RNF03.01 O sistema deve criptografar senhas usando algoritmo Bcrypt.
- RNF03.02 O sistema deve implementar autenticação baseada em JWT.
- RNF03.03 O sistema deve validar e sanitizar todas as entradas do usuário.
- RNF03.04 O sistema deve implementar CORS adequadamente.
- RNF03.05 O sistema deve proteger contra SQL Injection através do uso de ORM.

**RNF04 - Internacionalização**
- RNF04.01 O sistema deve suportar múltiplos idiomas (PT-BR, EN-US, ES-ES).
- RNF04.02 O sistema deve permitir a troca de idioma dinamicamente.

**RNF05 - Manutenibilidade**
- RNF05.01 O código deve seguir padrões de arquitetura em camadas.
- RNF05.02 O código deve ser testável e incluir testes unitários e de integração.
- RNF05.03 O código deve seguir princípios SOLID.

**RNF06 - Escalabilidade**
- RNF06.01 O sistema deve ser projetado para permitir crescimento futuro.
- RNF06.02 O sistema deve utilizar arquitetura que facilite a adição de novas funcionalidades.

**RNF07 - Confiabilidade**
- RNF07.01 O sistema deve tratar erros de forma adequada.
- RNF07.02 O sistema deve implementar logging para auditoria e debugging.
- RNF07.03 O sistema deve ter mecanismos de monitoramento de erros (Sentry).

### Representação dos Requisitos

Os Requisitos Funcionais são representados por meio de um Diagrama de Casos de Uso (UML), que ilustra as interações entre os atores (usuários) e o sistema, mostrando as principais funcionalidades disponíveis.

## 3.2. Considerações de Design

### Visão Inicial da Arquitetura

O projeto FazendaPro utiliza uma **arquitetura em camadas (3-tier)** que separa as responsabilidades em três níveis principais:

1. **Handlers** - Camada de apresentação/API (recebe requisições HTTP)
2. **Services** - Camada de lógica de negócio (aplica regras de negócio)
3. **Repositories** - Camada de acesso a dados (operações com banco de dados)

Esta arquitetura facilita a manutenção, testabilidade e escalabilidade do código, seguindo os princípios SOLID e separação de responsabilidades.

**Fluxo de Dados:**
```
Request HTTP → Handler → Service → Repository → Database
                ↓         ↓          ↓
              Response ← Response ← Response
```

### Padrões de Arquitetura

**Arquitetura em Camadas (3-Tier Architecture)**
- Separação clara de responsabilidades entre camadas
- Facilita manutenção e testabilidade
- Permite evolução independente de cada camada

**Padrão Factory**
- Utilizado para criação centralizada de instâncias de repositories e services
- Facilita injeção de dependências
- Permite criação de mocks para testes

**Padrão Repository**
- Abstrai o acesso ao banco de dados
- Permite trocar implementações sem afetar a lógica de negócio
- Facilita testes unitários

**Inversão de Dependência**
- Services dependem de interfaces, não de implementações concretas
- Repositories implementam interfaces definidas
- Facilita criação de mocks e testes

### Modelos C4

#### Nível 1: Contexto
O sistema FazendaPro é uma aplicação web que permite a gestão de fazendas leiteiras, conectando produtores rurais (usuários) com um sistema de gestão completo através de uma interface web.

#### Nível 2: Contêineres
- **Frontend (React)**: Interface do usuário responsiva, construída com React e TypeScript
- **Backend API (Go)**: API RESTful que processa requisições e aplica regras de negócio
- **Banco de Dados (PostgreSQL)**: Armazena todos os dados da aplicação
- **Nginx**: Servidor web para servir o frontend em produção

#### Nível 3: Componentes

**Backend:**
- **Handlers**: Recebem e processam requisições HTTP (`animal.go`, `auth.go`, `milk_collection.go`, etc.)
- **Services**: Contêm a lógica de negócio (`animal_service.go`, `user_service.go`, etc.)
- **Repositories**: Acessam o banco de dados (`animal_repository.go`, `user_repository.go`, etc.)
- **Models**: Definem a estrutura de dados (GORM models)
- **Middleware**: Funcionalidades transversais (autenticação, CORS)

**Frontend:**
- **Pages**: Componentes de página (Dashboard, AnimalTable, Login, etc.)
- **Components**: Componentes reutilizáveis (Sidebar, Spinner, Forms, etc.)
- **Contexts**: Gerenciamento de estado global (AuthContext, FarmContext, SaleContext)
- **Hooks**: Lógica reutilizável (useFarm, useModal, useSale, etc.)
- **Services**: Comunicação com a API (axios services)

#### Nível 4: Código
Detalhamento das classes, funções e estruturas de dados específicas implementadas em cada componente.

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

