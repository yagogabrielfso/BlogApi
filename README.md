# BlogApi

![.NET 8](https://img.shields.io/badge/.NET-8-512BD4?logo=dotnet)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-Web_API-512BD4)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?logo=microsoftsqlserver&logoColor=white)

API REST de um blog: cadastro e autenticação de usuários, CRUD de postagens e um canal WebSocket para comunicação em tempo real.

## Funcionalidades
- Cadastro e autenticação de usuários
- Criação, listagem, edição e exclusão de postagens
- Validação das requisições com FluentValidation
- Mapeamento entre entidades e DTOs com AutoMapper
- Documentação interativa com Swagger, a partir dos comentários XML dos controllers
- Endpoint WebSocket (`/ws`) com uma página de teste em `websocket.html`

## Tecnologias
ASP.NET Core 8 · Entity Framework Core · SQL Server · AutoMapper · FluentValidation · Swagger · WebSockets

## Arquitetura

```
ApiBlog/
├── Controllers/   endpoints HTTP (Users e Posts)
├── Services/      regras de negócio, atrás de interfaces (IUserService, IPostService)
├── Data/          ApplicationDbContext (EF Core)
├── Models/        entidades
├── DTOs/          contratos de entrada e saída
├── Validators/    regras do FluentValidation
├── Mappings/      perfis do AutoMapper
├── Middlewares/   WebSocketMiddleware
└── Migrations/    migrações do EF Core
```

Os controllers dependem só das interfaces de serviço, registradas por injeção de dependência. As entidades nunca são expostas diretamente: entrada e saída passam por DTOs.

## Endpoints

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/api/users` | Cadastra um usuário |
| `POST` | `/api/users/auth` | Autentica um usuário |
| `GET` | `/api/users/{id}` | Busca um usuário |
| `GET` | `/api/posts` | Lista as postagens |
| `GET` | `/api/posts/{id}` | Busca uma postagem |
| `POST` | `/api/posts` | Cria uma postagem |
| `PUT` | `/api/posts/{id}` | Edita uma postagem |
| `DELETE` | `/api/posts/{id}` | Exclui uma postagem |

## Como rodar

Pré-requisitos: [.NET SDK 8](https://dotnet.microsoft.com/download/dotnet/8.0) e SQL Server (local ou em container).

```bash
git clone https://github.com/yagogabrielfso/BlogApi.git
cd BlogApi/ApiBlog

# ajuste a connection string em appsettings.json, se necessário
dotnet tool install --global dotnet-ef
dotnet ef database update
dotnet run
```

Com a aplicação rodando em ambiente de desenvolvimento, a documentação fica em `/swagger`.

## Próximos passos
- [ ] Guardar as senhas com hash (por exemplo, `PasswordHasher` do ASP.NET Core Identity)
- [ ] Emitir um token JWT na autenticação e proteger as rotas de escrita
- [ ] Usar o WebSocket para avisar os clientes quando uma postagem for criada
- [ ] Adicionar testes de unidade para os serviços
