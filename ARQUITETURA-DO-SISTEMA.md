### 2.1 Estrutura de Camadas (Clean Architecture)

```
MeuCorre.sln
├── src/
│   ├── MeuCorre.Domain/              # Camada de Domínio
│   │   ├── Entities/                 # Entidades de negócio
│   │   ├── Enums/                    # Enumerações
│   │   ├── ValueObjects/             # Objetos de valor
│   │   ├── Services/                 # Serviços de domínio (interfaces)
│   │   ├── Exceptions/               # Exceções de domínio
│   │   └── Common/                   # Classes base e utilitários
│   │
│   ├── MeuCorre.Application/         # Camada de Aplicação
│   │   ├── UseCases/                 # Casos de uso (CQRS)
│   │   │   ├── Usuarios/             # CRUDs e operações de usuário
│   │   │   ├── Categorias/           # CRUDs e operações de categoria
│   │   │   ├── Transacoes/           # CRUDs e operações de transação
│   │   │   └── Relatorios/           # Relatórios financeiros
│   │   ├── DTOs/                     # Objetos de transferência
│   │   ├── Interfaces/               # Interfaces de repositórios
│   │   ├── Validators/               # Validações com FluentValidation
│   │   ├── Mappers/                  # AutoMapper profiles
│   │   └── Common/                   # Utilitários da aplicação
│   │
│   ├── MeuCorre.Infrastructure/      # Camada de Infraestrutura
│   │   ├── Data/                     # Contexto do EF Core
│   │   │   ├── Context/              # DbContext
│   │   │   ├── Configurations/       # Configurações das entidades
│   │   │   ├── Migrations/           # Migrations do EF
│   │   │   └── Seeds/                # Dados iniciais
│   │   ├── Repositories/             # Implementações dos repositórios
│   │   ├── Services/                 # Implementações de serviços externos
│   │   └── Extensions/               # Extensões para DI
│   │
│   └── MeuCorre.API/                 # Camada de Apresentação
│       ├── Controllers/              # Controllers da API
│       ├── Middlewares/              # Middlewares customizados
│       ├── Filters/                  # Filtros de ação
│       ├── Extensions/               # Extensões para configuração
│       ├── Configurations/           # Configurações da API
│       └── Program.cs                # Ponto de entrada
│
└── tests/
    ├── MeuCorre.Domain.Tests/        # Testes de domínio
    ├── MeuCorre.Application.Tests/   # Testes de aplicação
    └── MeuCorre.API.Tests/          # Testes de integração
```

### 2.2 Fluxo de Dependências
```
API → Application → Domain
  ↓       ↓
Infrastructure ←----┘
```

**Regra Fundamental**: Camadas internas não conhecem camadas externas.