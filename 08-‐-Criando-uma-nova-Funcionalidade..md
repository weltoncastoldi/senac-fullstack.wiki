# Implementando a Feature de Subcategoria

Este guia irá ajudá-lo a adicionar a funcionalidade de Subcategorias ao sistema MeuCorre, seguindo a arquitetura Clean Architecture que estamos utilizando.

Uma subcategoria será uma categoria que está associada a outra categoria "pai".

## Passo a Passo

Siga os passos abaixo, implementando as alterações em cada camada da aplicação:

### 1. Camada de Domínio (MeuCorre.Domain)

Nesta camada, você definirá a entidade `Subcategoria` e, se necessário, fará ajustes na entidade `Categoria`.

- **Criar a Entidade `Subcategoria`:**
  - Crie um novo arquivo `Subcategoria.cs` na pasta `Entities`.
  - A entidade `Subcategoria` deve herdar de `BaseEntity`.
  - Propriedades necessárias:
    - `Nome`: string (Nome da subcategoria)
    - `Descricao`: string? (Descrição opcional)
    - `CategoriaPaiId`: Guid (Chave estrangeira para a categoria pai)
    - `UsuarioId`: Guid? (Chave estrangeira para o usuário, permitindo subcategorias padrão ou do usuário)
    - `Ativo`: bool (Indica se a subcategoria está ativa)
    - `DataCriacao`: DateTime
    - `DataAtualizacao`: DateTime?
  - Adicione um construtor para criação da subcategoria e um construtor vazio para o EF Core.
  - Adicione métodos de domínio relevantes, como `Atualizar`.

- **(Opcional) Ajustar a Entidade `Categoria`:**
  - Se você quiser ter uma propriedade de navegação na entidade `Categoria` para acessar suas subcategorias filhas, adicione:
    - `public ICollection<Subcategoria> Subcategorias { get; set; }`

### 2. Camada de Aplicação (MeuCorre.Application)

Aqui, você definirá os DTOs, as interfaces de repositório e os Casos de Uso (Commands e Queries) para as operações de Subcategoria.

- **Criar DTOs para Subcategoria:**
  - Crie um novo arquivo `SubcategoriaDto.cs` na pasta `DTOs`.
  - Este DTO deve espelhar as propriedades relevantes da entidade `Subcategoria`.

- **Criar a Interface do Repositório de Subcategoria:**
  - Crie um novo arquivo `ISubcategoriaRepository.cs` na pasta `Interfaces`.
  - Defina os métodos de acesso a dados para as operações de Subcategoria (CRUD, listar por categoria pai, listar por usuário, verificar nome existente para o usuário/categoria pai).

- **Criar Casos de Uso (Commands e Queries) para Subcategoria:**
  - Na pasta `UseCases`, crie uma nova pasta `Subcategorias`.
  - Dentro de `Subcategorias`, crie as pastas `Commands` e `Queries`.
  - Para cada operação (Listar, Obter, Criar, Atualizar, Excluir), crie o Command/Query correspondente e seu Handler:
    - `ListarSubcategoriasQuery.cs` e `ListarSubcategoriasQueryHandler.cs` (pode precisar de parâmetros para filtrar por categoria pai ou usuário)
    - `ObterSubcategoriaQuery.cs` e `ObterSubcategoriaQueryHandler.cs`
    - `CriarSubcategoriaCommand.cs` e `CriarSubcategoriaCommandHandler.cs`
    - `AtualizarSubcategoriaCommand.cs` e `AtualizarSubcategoriaCommandHandler.cs`
    - `ExcluirSubcategoriaCommand.cs` e `ExcluirSubcategoriaCommandHandler.cs`
  - Lembre-se de que os Handlers usarão o `ISubcategoriaRepository`, o `IMapper` e, futuramente, o `IUnitOfWork`.

- **Criar Validadores para Commands de Subcategoria:**
  - Na pasta `Validators`, crie validadores para os Commands que precisam de validação de entrada (ex: `CriarSubcategoriaCommandValidator.cs`). Utilize o FluentValidation.

- **Atualizar o Mapping Profile:**
  - No arquivo `Mappers/MappingProfile.cs`, adicione o mapeamento entre a entidade `Subcategoria` e o `SubcategoriaDto`.

### 3. Camada de Infraestrutura (MeuCorre.Infrastructure)

Nesta camada, você implementará a interface do repositório e a configuração do Entity Framework para a entidade `Subcategoria`.

- **Criar a Configuração do Entity Framework para `Subcategoria`:**
  - Crie um novo arquivo `SubcategoriaConfiguration.cs` na pasta `Data/Configurations`.
  - Esta classe deve implementar `IEntityTypeConfiguration<Subcategoria>`.
  - Configure o mapeamento da entidade `Subcategoria` para o banco de dados, incluindo chaves primárias, propriedades, índices (ex: nome único por categoria pai e usuário) e o relacionamento com `Categoria`.

- **Criar a Implementação do Repositório de Subcategoria:**
  - Crie um novo arquivo `SubcategoriaRepository.cs` na pasta `Repositories`.
  - Esta classe deve implementar a interface `ISubcategoriaRepository`.
  - Utilize o `ApplicationDbContext` para acessar o banco de dados e implementar os métodos definidos na interface.

- **Registrar o Repositório na Injeção de Dependência:**
  - No arquivo `Extensions/InfrastructureDependencyInjection.cs`, adicione o registro para `ISubcategoriaRepository` e `SubcategoriaRepository`.

- **(Opcional) Ajustar o DbContext:**
  - Se você adicionou a propriedade de navegação `Subcategorias` na entidade `Categoria`, verifique se o mapeamento no `CategoriaConfiguration` está correto.

### 4. Camada de Apresentação (MeuCorre.API)

Nesta camada, você criará o Controller para os endpoints de Subcategoria.

- **Criar o Controller de Subcategoria:**
  - Crie um novo arquivo `SubcategoriasController.cs` na pasta `Controllers`.
  - Esta classe deve herdar de `ControllerBase` e usar os atributos `[ApiController]` e `[Route]`.
  - Injete o `IMediator` no construtor.
  - Crie os endpoints HTTP (GET, POST, PUT, DELETE) que correspondem aos Casos de Uso de Subcategoria.
  - Em cada endpoint, utilize o `_mediator.Send()` para enviar o Command ou Query apropriado.
  - Lembre-se de lidar com os retornos (Ok, CreatedAtAction, NoContent) e considerar a aplicação futura de `[Authorize]`.

### 5. Configuração e Testes

- **(Futuramente) Atualizar Program.cs:**
  - Uma vez que a limitação de escrita no `Program.cs` seja resolvida, você precisaria:
    - Garantir que o `ApplicationDbContext` inclua o `DbSet<Subcategoria>`. (Se você adicionou a entidade diretamente, o EF Core a descobrirá, mas é bom ter o DbSet explícito).
    - Configurar o Swagger para os novos endpoints, incluindo a documentação XML se você a adicionou.

- **Criar Migração do Entity Framework:**
  - Abra o terminal na pasta `src/MeuCorre.API/`.
  - Execute o comando para adicionar uma nova migração: `dotnet ef migrations add AdicionarTabelaSubcategoria --project ../MeuCorre.Infrastructure --startup-project .`
  - Revise o código da migração gerada.
  - Execute o comando para aplicar a migração ao banco de dados: `dotnet ef database update --project ../MeuCorre.Infrastructure --startup-project .`

- **Implementar Seed de Subcategorias (Opcional):**
  - Se você tiver subcategorias padrão ou dados iniciais, adicione a lógica correspondente na pasta `Data/Seeds` da Infraestrutura.

- **Escrever Testes:**
  - Adicione testes unitários para os Handlers na camada Application.
  - Adicione testes de integração para os endpoints no `SubcategoriasController`.

- **Testar a API:**
  - Execute a aplicação (`dotnet run --project src/MeuCorre.API/`).
  - Utilize o Swagger UI ou uma ferramenta como Postman para testar os novos endpoints de Subcategoria.

---

Use este guia para criar as outras funcionalidades, repare que após ter uma arquitetura definida, ficou muitos mais fácil criar novas funcionalidades para nosso sistema.

Boa sorte! 