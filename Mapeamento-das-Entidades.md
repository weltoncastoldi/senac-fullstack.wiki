# Mapeamento de Entidades do Projeto MeuCorre

Este documento detalha a estrutura e os relacionamentos entre as principais entidades do sistema MeuCorre.

---

## Diagrama de Entidade-Relacionamento (Conceitual)

```mermaid
erDiagram
    USUARIO ||--|{ CONTA : "possui"
    USUARIO ||--|{ CATEGORIA : "cria"
    USUARIO ||--|{ TRANSACAO : "realiza"
    USUARIO ||--|{ META : "define"

    CATEGORIA ||--|{ SUBCATEGORIA : "contém"
    CATEGORIA ||--|{ TRANSACAO : "classifica"

    SUBCATEGORIA ||--o{ TRANSACAO : "detalha"

    CONTA ||--|{ TRANSACAO : "registra"

    CONTA {
        int Id PK
        string Nome
        decimal SaldoInicial
        int UsuarioId FK
        string Tipo
        string Cor
        string Icone
        decimal LimiteCartao
        int DiaFechamento
        int DiaVencimento
    }

    USUARIO {
        int Id PK
        string Nome
        string Email
        string Senha
        date DataNascimento
    }

    CATEGORIA {
        int Id PK
        string Nome
        string Tipo
        int UsuarioId FK "Nullable"
    }

    SUBCATEGORIA {
        int Id PK
        string Nome
        int CategoriaId FK
    }

    TRANSACAO {
        int Id PK
        string Descricao
        decimal Valor
        date Data
        int ContaId FK
        int CategoriaId FK
        int SubcategoriaId FK "Nullable"
        int UsuarioId FK
    }

    META {
        int Id PK
        string Nome
        decimal ValorAlvo
        decimal ValorAtual
        date DataFinal
        string Tipo
        int UsuarioId FK
    }
```

---

## Detalhamento das Entidades

### 1. **Usuario**
Representa o usuário final do sistema. É a entidade central que se relaciona com quase todas as outras.

| Atributo | Tipo | Descrição | Chave |
| :--- | :--- | :--- | :--- |
| `Id` | `int` | Identificador único do usuário. | PK |
| `Nome` | `string` | Nome completo do usuário. | |
| `Email` | `string` | Endereço de e-mail (usado para login). Deve ser único. | |
| `Senha` | `string` | Senha hash para autenticação. | |
| `DataNascimento`| `DateTime` | Data de nascimento do usuário. | |

**Relacionamentos:**
- **1..N com `Conta`**: Um usuário pode ter várias contas.
- **1..N com `Categoria`**: Um usuário pode criar várias categorias personalizadas.
- **1..N com `Transacao`**: Um usuário realiza várias transações.
- **1..N com `Meta`**: Um usuário pode definir várias metas financeiras.

---

### 2. **Conta**
Representa as contas financeiras do usuário (carteira, conta corrente, cartão de crédito, etc.).

| Atributo | Tipo | Descrição | Chave |
| :--- | :--- | :--- | :--- |
| `Id` | `int` | Identificador único da conta. | PK |
| `UsuarioId` | `int` | Chave estrangeira para `Usuario`. | FK |
| `Nome` | `string` | Nome da conta (ex: "Carteira", "Conta Principal"). | |
| `SaldoInicial` | `decimal` | Saldo da conta no momento do cadastro. | |
| `Tipo` | `enum` | Tipo da conta (ex: `Dinheiro`, `ContaCorrente`, `CartaoCredito`). | |
| `Cor` | `string` | Cor para identificação visual da conta. | |
| `Icone` | `string` | Ícone para identificação visual. | |
| `LimiteCartao` | `decimal?` | Limite do cartão (apenas para `Tipo = CartaoCredito`). | |
| `DiaFechamento`| `int?` | Dia do fechamento da fatura (para `CartaoCredito`). | |
| `DiaVencimento`| `int?` | Dia do vencimento da fatura (para `CartaoCredito`). | |

**Relacionamentos:**
- **N..1 com `Usuario`**: Uma conta pertence a um único usuário.
- **1..N com `Transacao`**: Uma conta pode ter várias transações.

---

### 3. **Categoria**
Usada para classificar receitas e despesas. Existem categorias padrão (`UsuarioId` = nulo) e personalizadas (associadas a um usuário).

| Atributo | Tipo | Descrição | Chave |
| :--- | :--- | :--- | :--- |
| `Id` | `int` | Identificador único da categoria. | PK |
| `UsuarioId` | `int?`| Chave estrangeira para `Usuario`. Nulo para categorias padrão. | FK |
| `Nome` | `string` | Nome da categoria (ex: "Alimentação", "Salário"). | |
| `Tipo` | `enum` | Se é uma categoria de `Receita` or `Despesa`. | |

**Relacionamentos:**
- **N..1 com `Usuario`**: Uma categoria personalizada pertence a um usuário.
- **1..N com `Subcategoria`**: Uma categoria pode ter várias subcategorias.
- **1..N com `Transacao`**: Uma categoria pode classificar várias transações.

---

### 4. **Subcategoria**
Um detalhamento opcional dentro de uma `Categoria`.

| Atributo | Tipo | Descrição | Chave |
| :--- | :--- | :--- | :--- |
| `Id` | `int` | Identificador único da subcategoria. | PK |
| `CategoriaId` | `int` | Chave estrangeira para `Categoria`. | FK |
| `Nome` | `string` | Nome da subcategoria (ex: "Restaurante", "Supermercado"). | |

**Relacionamentos:**
- **N..1 com `Categoria`**: Uma subcategoria pertence a uma única categoria.
- **1..N com `Transacao`**: Uma subcategoria pode detalhar várias transações.

---

### 5. **Transacao**
O registro de qualquer movimentação financeira (receita, despesa ou transferência).

| Atributo | Tipo | Descrição | Chave |
| :--- | :--- | :--- | :--- |
| `Id` | `int` | Identificador único da transação. | PK |
| `UsuarioId`| `int` | Chave estrangeira para `Usuario`. | FK |
| `ContaId` | `int` | Chave estrangeira para a `Conta` onde a transação ocorreu. | FK |
| `CategoriaId`| `int` | Chave estrangeira para a `Categoria` da transação. | FK |
| `SubcategoriaId`| `int?` | Chave estrangeira opcional para `Subcategoria`. | FK |
| `Descricao` | `string` | Descrição da transação (ex: "Almoço no restaurante X"). | |
| `Valor` | `decimal`| O valor da transação. | |
| `Data` | `DateTime` | Data em que a transação foi realizada. | |
| `Tipo` | `enum` | `Receita` ou `Despesa`. | |

**Relacionamentos:**
- **N..1 com `Usuario`**: Pertence a um usuário.
- **N..1 com `Conta`**: Registrada em uma conta.
- **N..1 com `Categoria`**: Classificada em uma categoria.
- **N..1 com `Subcategoria` (Opcional)**: Detalhada em uma subcategoria.

---

### 6. **Meta**
Representa os objetivos financeiros que o usuário deseja alcançar.

| Atributo | Tipo | Descrição | Chave |
| :--- | :--- | :--- | :--- |
| `Id` | `int` | Identificador único da meta. | PK |
| `UsuarioId` | `int` | Chave estrangeira para `Usuario`. | FK |
| `Nome` | `string` | Nome da meta (ex: "Viagem para a Europa", "Comprar Carro"). | |
| `ValorAlvo`| `decimal`| O valor que o usuário deseja alcançar. | |
| `ValorAtual`| `decimal`| O valor que já foi economizado para a meta. | |
| `DataFinal`| `DateTime`| Prazo final para alcançar a meta. | |
| `Tipo` | `enum` | Tipo de meta (ex: `Economia`, `QuitacaoDivida`). | |

**Relacionamentos:**
- **N..1 com `Usuario`**: Uma meta pertence a um único usuário.
