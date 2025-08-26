### 4.1 Entidades Principais

#### Usuario
```csharp
- Id: Guid (PK)
- Nome: string(100)
- Email: string(255) (único)
- Senha: string (hash)
- DataNascimento: DateTime
- Ativo: bool
- DataCriacao: DateTime
- DataAtualizacao: DateTime?
```

#### Categoria
```csharp
- Id: Guid (PK)
- Nome: string(50)
- Descricao: string(200)?
- Tipo: TipoTransacao (enum)
- Cor: string(7)? (hex)
- Icone: string(20)?
- UsuarioId: Guid? (FK - null = categoria padrão)
- Ativo: bool
- DataCriacao: DateTime
- DataAtualizacao: DateTime?
```

#### Transacao
```csharp
- Id: Guid (PK)
- Descricao: string(100)
- Valor: decimal(10,2)
- Data: DateTime
- Observacoes: string(500)?
- UsuarioId: Guid (FK)
- CategoriaId: Guid (FK)
- DataCriacao: DateTime
- DataAtualizacao: DateTime?
```

### 4.2 Relacionamentos
- Usuario 1:N Categoria (categorias personalizadas)
- Usuario 1:N Transacao
- Categoria 1:N Transacao

---