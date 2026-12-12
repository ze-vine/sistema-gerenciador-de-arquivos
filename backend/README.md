# Sistema Gerenciador de Arquivos — Back-end (NestJS)

> **Nota:** Este repositório contém a estrutura completa da aplicação, porém esta documentação e os testes apresentados focam exclusivamente na **API Back-end**.

API RESTful desenvolvida em **NestJS** para gerenciamento hierárquico de pastas e preparação segura de uploads em nuvem, com autenticação baseada em cookies `HttpOnly`, paginação por cursor e integração com o **Cloudinary**.

---

## Estrutura do Repositório

```text
├── backend/   # API REST em NestJS, Prisma ORM, PostgreSQL e Cloudinary (foco desta entrega)
└── frontend/  # Interface web do projeto
```

## Tecnologias Utilizadas

- Framework: NestJS (Node.js / TypeScript)
- Banco de Dados: PostgreSQL
- ORM: Prisma ORM
- Segurança e Autenticação: JWT em Cookies HttpOnly, controle de sessão/blacklist no logout e Guards de autorização
- Armazenamento em Nuvem: Cloudinary (geração de assinatura segura para upload)

## Decisões Técnicas e Arquitetura

- Autenticação com Cookies HttpOnly: O token JWT é armazenado diretamente em cookies HttpOnly pelo servidor em vez de ser exposto no localStorage, reduzindo a superfície de ataque contra falhas de XSS.
- Controle de Sessão e Blacklist: Rotas protegidas validam o token enviado via cookie e rejeitam requisições sem autenticação, com token inválido ou após logout (401 Unauthorized), registrando tokens revogados na tabela TokenBlacklist.
- Paginação por Cursor: A listagem de pastas e itens utiliza paginação baseada em cursor, evitando deslocamentos de registros durante inserções ou remoções frequentes.
- Upload Assinado (Cloudinary): A API gera os parâmetros e a assinatura criptográfica necessários para envio direto do arquivo ao Cloudinary sem expor a API_SECRET ao cliente.

## Como Executar o Back-end Localmente

### Pré-requisitos

- Node.js (v18 ou superior)
- PostgreSQL (v17 ou v18)
- Conta gratuita no Cloudinary
- Insomnia ou Postman para testar os endpoints

### Passo a Passo

1. Clone o repositório e acesse a pasta do back-end:

```Bash
git clone [https://github.com/ze-vine/sistema-gerenciador-de-arquivos.git](https://github.com/ze-vine/sistema-gerenciador-de-arquivos.git)
cd sistema-gerenciador-de-arquivos/backend
```

2. Instale as dependências:

```Bash
npm install
```

3. Configure as variáveis de ambiente:

Crie um arquivo .env na pasta backend (baseado no .env.example) e preencha com os dados do seu ambiente:

```Snippet de código
DATABASE_URL="postgresql://postgres:SUA_SENHA@localhost:5432/gerenciador_de_arquivos?schema=public"
JWT_SECRET="sua_chave_secreta_jwt"

CLOUDINARY_CLOUD_NAME="seu_cloud_name"
CLOUDINARY_API_KEY="sua_api_key"
CLOUDINARY_API_SECRET="seu_api_secret"
CLOUDINARY_URL_UPLOAD="https://api.cloudinary.com/v1_1/seu_cloud_name/auto/upload"
```

4. Execute as migrações do banco de dados:

Certifique-se de que o banco gerenciador_de_arquivos existe no PostgreSQL e rode:

```Bash
npx prisma generate
npx prisma migrate dev
```

4. Inicie o servidor em modo de desenvolvimento:

```Bash
npm run start:dev
```

A API estará disponível em http://localhost:3000.

### Como Testar a API?

1. Cadastro e Login: Crie um usuário (POST /users) e realize login (POST /auth). O cookie access_token será salvo automaticamente na sessão do cliente HTTP.
2. Validação de Segurança e Logout: Teste o bloqueio de acesso sem autenticação ou com token inválido (401 Unauthorized) e verifique o registro de revogação no logout (TokenBlacklist).
3. Gestão de Pastas: Com a sessão autenticada, execute criação de pastas e subpastas (POST /folders), atualização (PATCH /folders/:id), listagem com paginação por cursor e exclusão (DELETE /folders/:id).
4. Assinatura e Upload no Cloudinary: Chame a rota de geração de assinatura (POST /files/upload) e utilize os parâmetros retornados para enviar o arquivo ao endpoint do Cloudinary.

## Evidências de Funcionamento

### Cadastro de Usuário (201 Created)

![Rota de criação de usuários](../docs/img/rota-criacao-usuario.png)

### Obtenção de Usuário a partir do ID (200 OK)

![Rota de obtenção do usuário](../docs/img/rota-obter-usuário.png)

### Atualizar Usuário (200 OK)

![Rota de atualização do usuário](../docs/img/rota-atualizar-usuario.png)

### Cadastro de Exclusão do Usuário (200 OK)

![Rota de exclusão de usuários](../docs/img/rota-apagar-usuario.png)

### Autenticação via Cookie (access_token em localhost)

![Rota de login](../docs/img/rota-sucesso-login.png)
![Token salvo com cookies](../docs/img/token-armazenado-via-cookies.png)

### Controle de Sessão / Blacklist no Banco (TokenBlacklist)

![Blacklist](../docs/img/blacklist.png)

### Erro com token inválido (401 Unauthorized)

![Erro com token inválido](../docs/img/token-invalido.png)

### Criação de Pasta e Subpasta (201 Created)

![Criação de pasta e subpasta](../docs/img/rota-criacao-subpasta.png)

### Atualização e Exclusão de Pasta (200 OK)

![Atualização de pasta](../docs/img/rota-atualizacao-pasta.png)
![Exclusão de pasta](../docs/img/rota-exclusao-pasta.png)

### Geração de Assinatura e Upload no Cloudinary

![Geração de assinatura para o cloudinary](../docs/img/rota-geracao-assinatura.png)
![Upload para o cloudinary](../docs/img/rota-envio-arquivo-cloudinary.png)

## Melhorias Futuras

- Configuração de ambiente de produção para ativação automática do webhook de persistência de metadados do Cloudinary.