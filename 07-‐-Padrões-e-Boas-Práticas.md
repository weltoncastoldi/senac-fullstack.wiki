### 7.1 Nomenclatura
- **Classes**: PascalCase em português (`UsuarioController`)
- **Métodos**: PascalCase em português (`CriarUsuario`)
- **Propriedades**: PascalCase (`Nome`, `Email`)
- **Parâmetros**: camelCase (`nomeUsuario`)
- **Variáveis locais**: camelCase (`usuario`)

### 7.2 Documentação de Código
```csharp
/// <summary>
/// Representa um usuário do sistema MeuCorre.
/// Contém informações básicas e métodos para gerenciar dados pessoais.
/// </summary>
/// <remarks>
/// Esta entidade é utilizada para autenticação e controle de acesso.
/// Cada usuário pode ter suas próprias categorias e transações.
/// </remarks>
public class Usuario : BaseEntity
{
    /// <summary>
    /// Nome completo do usuário.
    /// Deve conter entre 2 e 100 caracteres.
    /// </summary>
    public string Nome { get; set; }
    
    /// <summary>
    /// Calcula a idade do usuário com base na data de nascimento.
    /// </summary>
    /// <returns>Idade em anos completos</returns>
    /// <example>
    /// var usuario = new Usuario { DataNascimento = new DateTime(2000, 5, 15) };
    /// var idade = usuario.CalcularIdade(); // Retorna 24 (em 2024)
    /// </example>
    public int CalcularIdade()
    {
        // Implementação...
    }
}
```

### 7.3 Tratamento de Erros
```csharp
/// <summary>
/// Middleware para tratamento centralizado de exceções.
/// Converte exceções do domínio em respostas HTTP apropriadas.
/// </summary>
public class TratamentoExcecaoMiddleware
{
    /// <summary>
    /// Processa requisições e captura exceções não tratadas.
    /// </summary>
    /// <param name="context">Contexto da requisição HTTP</param>
    public async Task InvokeAsync(HttpContext context)
    {
        try 
        {
            await _next(context);
        }
        catch (DomainException ex)
        {
            // Retorna BadRequest com mensagem de erro
        }
        catch (EntityNotFoundException ex)
        {
            // Retorna NotFound
        }
    }
}
```

### 7.4 Validações com FluentValidation
```csharp
/// <summary>
/// Validador para criação de usuários.
/// Define regras de negócio para dados de entrada.
/// </summary>
public class CriarUsuarioValidator : AbstractValidator<CriarUsuarioCommand>
{
    public CriarUsuarioValidator()
    {
        // Nome é obrigatório e deve ter entre 2 e 100 caracteres
        RuleFor(x => x.Nome)
            .NotEmpty().WithMessage("Nome é obrigatório")
            .Length(2, 100).WithMessage("Nome deve ter entre 2 e 100 caracteres");
            
        // Email deve ter formato válido
        RuleFor(x => x.Email)
            .NotEmpty().WithMessage("Email é obrigatório")
            .EmailAddress().WithMessage("Email deve ter formato válido");
    }
}
```

---