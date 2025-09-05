# 🚀 Guia de Adição de Novos Recursos no MeuCorre

Este guia serve como um passo a passo para adicionar novas funcionalidades ao projeto, seguindo os princípios da **Clean Architecture**. Usaremos a feature de **Subcategoria** como exemplo prático.

---

## 🏛️ Arquitetura em Camadas

O projeto é dividido em quatro camadas principais. Ao adicionar um novo recurso, você tocará em arquivos de todas elas, garantindo que as responsabilidades permaneçam separadas.

1.  `MeuCorre.Domain`: Contém as regras de negócio e as entidades.
2.  `MeuCorre.Application`: Orquestra os fluxos de dados e a lógica da aplicação.
3.  `MeuCorre.Infrastructure`: Implementa o acesso a dados, serviços externos, etc.
4.  `MeuCorre.API`: Expõe a funcionalidade para o mundo externo (clientes, apps).

---

## 📋 Passo a Passo para Implementar um Novo Recurso

### 1. Camada de Domínio (`src/MeuCorre.Domain`)

É o coração da sua aplicação. Aqui você define a estrutura de dados e as regras essenciais do negócio.

-   **Entidade:** Crie a classe que representa o seu novo recurso.
    -   **Onde:** `src/MeuCorre.Domain/Entities/`
    -   **Exemplo:** Crie o arquivo `Subcategoria.cs`.
    -   **O que fazer:** Defina as propriedades da entidade (ex: `Id`, `Nome`, `CategoriaId`). Se aplicável, herde de `BaseEntity`.

-   **Interface do Repositório:** Defina o "contrato" que a camada de aplicação usará para acessar os dados.
    -   **Onde:** `src/MeuCorre.Domain/Interfaces/Repositories/`
    -   **Exemplo:** Crie o arquivo `ISubcategoriaRepository.cs`.
    -   **O que fazer:** Defina os métodos necessários para a manipulação da entidade (ex: `GetByIdAsync`, `ListAsync`, `AddAsync`, `UpdateAsync`, `DeleteAsync`).

### 2. Camada de Aplicação (`src/MeuCorre.Application`)

Orquestra as ações. Ela não contém lógica de negócio, mas coordena as interações entre o domínio e a infraestrutura.

-   **DTO (Data Transfer Object):** Crie um objeto para transferir dados de forma segura entre as camadas.
    -   **Onde:** `src/MeuCorre.Application/DTOs/`
    -   **Exemplo:** Crie o arquivo `SubcategoriaDto.cs`.
    -   **O que fazer:** Crie uma classe com as propriedades que serão expostas pela API.

-   **Mapeamento:** Configure o AutoMapper para converter a Entidade em DTO e vice-versa.
    -   **Onde:** `src/MeuCorre.Application/Mappers/MappingProfile.cs`
    -   **O que fazer:** Adicione `CreateMap<Subcategoria, SubcategoriaDto>().ReverseMap();` no construtor.

-   **Casos de Uso (Commands e Queries):** Para cada operação, crie um Caso de Uso.
    -   **Onde:** `src/MeuCorre.Application/UseCases/`
    -   **O que fazer:** Crie uma pasta para seu recurso (ex: `Subcategorias`). Dentro dela, crie subpastas para `Commands` (escrita) e `Queries` (leitura).
    -   **Exemplo (Criar Subcategoria):**
        1.  **Command:** `UseCases/Subcategorias/Commands/CriarSubcategoria/CriarSubcategoriaCommand.cs` (contém os dados para a criação).
        2.  **Handler:** `UseCases/Subcategorias/Commands/CriarSubcategoria/CriarSubcategoriaCommandHandler.cs` (contém a lógica para processar o command).
    -   **Repita o padrão para as outras operações:** `Atualizar`, `Excluir`, `Listar`, `ObterPorId`.

### 3. Camada de Infraestrutura (`src/MeuCorre.Infrastructure`)

Implementa os detalhes técnicos, como acesso ao banco de dados.

-   **Repositório (Implementação):** Crie a classe concreta que implementa a interface do repositório.
    -   **Onde:** `src/MeuCorre.Infrastructure/Data/Repositories/`
    -   **Exemplo:** Crie `SubcategoriaRepository.cs`.
    -   **O que fazer:** Implemente os métodos da `ISubcategoriaRepository` usando o `ApplicationDbContext` (Entity Framework).

-   **Configuração da Entidade (Fluent API):** Configure como a entidade será mapeada para uma tabela no banco.
    -   **Onde:** `src/MeuCorre.Infrastructure/Data/Configurations/`
    -   **Exemplo:** Crie `SubcategoriaConfiguration.cs`.
    -   **O que fazer:** Configure nome da tabela, chaves, índices e relacionamentos.

-   **DbContext:** Registre sua nova entidade no contexto do banco de dados.
    -   **Onde:** `src/MeuCorre.Infrastructure/Data/Context/ApplicationDbContext.cs`
    -   **O que fazer:** Adicione um `DbSet` para sua entidade: `public DbSet<Subcategoria> Subcategorias { get; set; }`.

-   **Injeção de Dependência:** Registre o novo repositório para que ele possa ser injetado em outras classes.
    -   **Onde:** `src/MeuCorre.Infrastructure/Extensions/InfrastructureDependencyInjection.cs`
    -   **O que fazer:** Adicione `services.AddScoped<ISubcategoriaRepository, SubcategoriaRepository>();`.

-   **Database Migration:** Aplique as mudanças no banco de dados.
    -   **O que fazer:** No terminal, na pasta do projeto de infraestrutura, execute:
        1.  `dotnet ef migrations add NomeDaSuaMigration`
        2.  `dotnet ef database update`

### 4. Camada da API (`src/MeuCorre.API`)

É a porta de entrada para as requisições externas.

-   **Controller:** Crie o endpoint que expõe os casos de uso da camada de aplicação.
    -   **Onde:** `src/MeuCorre.API/Controllers/`
    -   **Exemplo:** Crie `SubcategoriasController.cs`.
    -   **O que fazer:** Crie os métodos para cada ação HTTP (`GET`, `POST`, `PUT`, `DELETE`). Injete o `IMediator` para enviar os `Commands` e `Queries` para seus respectivos `Handlers`.

---

Seguindo estes passos, você manterá o código organizado, testável e fácil de dar manutenção! ✨