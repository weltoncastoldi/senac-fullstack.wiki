### 3.1 Domain (Domínio)
**Responsabilidade**: Contém as regras de negócio puras e entidades principais.

**Componentes**:
- **Entidades**: Usuario, Categoria, Transacao, Meta
- **Value Objects**: Periodo (para intervalos de datas)
- **Enums**: TipoTransacao, TipoMeta
- **Exceções**: DomainException, EntityNotFoundException
- **Serviços**: ICalculadoraFinanceiraService

**Características**:
- Não possui dependências externas
- Contém apenas regras de negócio essenciais
- Métodos simples e intuitivos
- Documentação completa em português

### 3.2 Application (Aplicação)
**Responsabilidade**: Orquestra os casos de uso e coordena operações.

**Padrões Implementados**:
- **CQRS**: Commands (escrita) e Queries (leitura) separados
- **Mediator Pattern**: MediatR para desacoplamento
- **Validation**: FluentValidation para validações
- **Mapping**: AutoMapper para conversões

**Estrutura de Use Cases**:
```
UseCases/
├── Usuarios/
│   ├── Commands/
│   │   ├── CriarUsuario/
│   │   ├── AtualizarUsuario/
│   │   └── DeletarUsuario/
│   └── Queries/
│       ├── ObterUsuario/
│       └── ListarUsuarios/
├── Categorias/ (mesma estrutura)
├── Transacoes/ (mesma estrutura)
└── Relatorios/
    └── Queries/
        ├── RelatorioSaldoMensal/
        ├── RelatorioGastosPorCategoria/
        └── RelatorioFluxoCaixa/
```

### 3.3 Infrastructure (Infraestrutura)
**Responsabilidade**: Implementa interfaces e integra com tecnologias externas.

**Componentes**:
- **DbContext**: Configuração do Entity Framework
- **Repositories**: Implementação de repositórios
- **Configurations**: Mapeamento EF das entidades
- **Services**: Implementação de serviços de domínio
- **Extensions**: Configuração de injeção de dependência

### 3.4 API (Apresentação)
**Responsabilidade**: Expõe endpoints REST e gerencia requisições HTTP.

**Recursos**:
- Controllers RESTful
- Swagger/OpenAPI para documentação
- Middleware de tratamento de erros
- Autenticação JWT
- Versionamento de API
- Logs estruturados

---