# RFD - Requisitos Funcionais e Definição de Entidades
## Sistema MeuCorre - Controle Financeiro Pessoal

### Versão: 1.0
### Data: 25/08/2025
### Autor: Equipe de Desenvolvimento SENAC

---

## 1. ENTIDADE: USUARIO

### 1.1 Descrição
Representa os usuários jovens que utilizarão o aplicativo para controle financeiro pessoal.

### 1.2 Atributos
| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| Id | Guid | Sim | Identificador único do usuário |
| Nome | string(100) | Sim | Nome completo do usuário |
| Email | string(255) | Sim | Email único para login |
| Senha | string | Sim | Senha criptografada |
| DataNascimento | DateTime | Sim | Data de nascimento (validar idade mínima) |
| DataCriacao | DateTime | Sim | Data de criação da conta |
| DataAtualizacao | DateTime? | Não | Última atualização dos dados |
| Ativo | bool | Sim | Status da conta (padrão: true) |

### 1.3 Regras de Negócio
- Email deve ser único no sistema
- Idade mínima de 13 anos
- Senha deve ter no mínimo 6 caracteres
- Nome deve ter entre 2 e 100 caracteres
- Email deve ter formato válido

### 1.4 Relacionamentos
- Um usuário possui muitas transações (1:N)
- Um usuário pode ter muitas categorias personalizadas (1:N)

---

## 2. ENTIDADE: CATEGORIA

### 2.1 Descrição
Representa as categorias de receitas e despesas para classificar as transações financeiras.

### 2.2 Atributos
| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| Id | Guid | Sim | Identificador único da categoria |
| Nome | string(50) | Sim | Nome da categoria |
| Descricao | string(200) | Não | Descrição detalhada da categoria |
| Tipo | enum | Sim | RECEITA ou DESPESA |
| Cor | string(7) | Não | Cor em hexadecimal para UI (#FFFFFF) |
| Icone | string(20) | Não | Nome do ícone para UI |
| UsuarioId | Guid? | Não | ID do usuário (null = categoria padrão) |
| DataCriacao | DateTime | Sim | Data de criação |
| Ativo | bool | Sim | Status da categoria (padrão: true) |

### 2.3 Regras de Negócio
- Nome deve ser único por usuário e tipo
- Categorias padrão do sistema (UsuarioId = null) não podem ser editadas
- Cor deve estar no formato hexadecimal válido
- Nome deve ter entre 2 e 50 caracteres

### 2.4 Relacionamentos
- Uma categoria pertence a um usuário ou é padrão do sistema (N:1)
- Uma categoria possui muitas transações (1:N)

### 2.5 Categorias Padrão Sugeridas
**DESPESAS:**
- Alimentação, Transporte, Educação, Lazer, Saúde, Vestuário, Outros

**RECEITAS:**
- Mesada, Trabalho, Presente, Venda, Outros

---

## 3. ENTIDADE: TRANSACAO

### 3.1 Descrição
Representa as movimentações financeiras (receitas e despesas) dos usuários.

### 3.2 Atributos
| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| Id | Guid | Sim | Identificador único da transação |
| Descricao | string(100) | Sim | Descrição da transação |
| Valor | decimal(10,2) | Sim | Valor da transação (sempre positivo) |
| Data | DateTime | Sim | Data da transação |
| Observacoes | string(500) | Não | Observações adicionais |
| UsuarioId | Guid | Sim | ID do usuário proprietário |
| CategoriaId | Guid | Sim | ID da categoria |
| DataCriacao | DateTime | Sim | Data de criação do registro |
| DataAtualizacao | DateTime? | Não | Última atualização |

### 3.3 Regras de Negócio
- Valor deve ser sempre positivo (> 0)
- Data não pode ser futura (> hoje)
- Data não pode ser anterior a 1 ano
- Descrição deve ter entre 3 e 100 caracteres
- Usuário só pode acessar suas próprias transações

### 3.4 Relacionamentos
- Uma transação pertence a um usuário (N:1)
- Uma transação pertence a uma categoria (N:1)

---

## 4. ENTIDADE: META (OPCIONAL - VERSÃO FUTURA)

### 4.1 Descrição
Representa metas financeiras que os usuários podem estabelecer (economia, gastos máximos por categoria, etc.).

### 4.2 Atributos
| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| Id | Guid | Sim | Identificador único da meta |
| Nome | string(100) | Sim | Nome da meta |
| Descricao | string(200) | Não | Descrição da meta |
| ValorMeta | decimal(10,2) | Sim | Valor objetivo da meta |
| ValorAtual | decimal(10,2) | Sim | Valor atual (padrão: 0) |
| DataInicio | DateTime | Sim | Data de início da meta |
| DataFim | DateTime | Sim | Data limite da meta |
| TipoMeta | enum | Sim | ECONOMIA, LIMITE_GASTO |
| CategoriaId | Guid? | Não | Categoria específica (para limite de gasto) |
| UsuarioId | Guid | Sim | ID do usuário |
| Ativa | bool | Sim | Status da meta |
| DataCriacao | DateTime | Sim | Data de criação |

### 4.3 Regras de Negócio
- Data fim deve ser posterior à data início
- Valor meta deve ser positivo
- Meta de limite de gasto deve ter categoria associada
- Usuário só pode ter uma meta ativa por categoria

---

## 5. ENUMERAÇÕES

### 5.1 TipoTransacao
```csharp
public enum TipoTransacao
{
    Receita = 1,
    Despesa = 2
}
```

### 5.2 TipoMeta (Para versão futura)
```csharp
public enum TipoMeta
{
    Economia = 1,
    LimiteGasto = 2
}
```

---

## 6. ÍNDICES SUGERIDOS

### 6.1 Performance
- Usuario: Email (único)
- Categoria: UsuarioId + Nome + Tipo (único composto)
- Transacao: UsuarioId + Data (para consultas por período)
- Transacao: CategoriaId (para relatórios por categoria)

---

## 7. VALIDAÇÕES GERAIS

### 7.1 Campos Obrigatórios
Todos os campos marcados como obrigatórios devem ser validados tanto no frontend quanto no backend.

### 7.2 Formatações
- Valores monetários: sempre com 2 casas decimais
- Datas: formato ISO 8601 (YYYY-MM-DD)
- Cores: formato hexadecimal (#RRGGBB)

### 7.3 Segurança
- Senhas devem ser criptografadas (hash + salt)
- Validação de propriedade de dados por usuário
- Sanitização de inputs para prevenir XSS e SQL Injection

---

## 8. CONSIDERAÇÕES PARA IMPLEMENTAÇÃO

### 8.1 Ordem de Desenvolvimento
1. Usuario (base para autenticação)
2. Categoria (criar categorias padrão via seed)
3. Transacao (funcionalidade principal)
4. Meta (feature adicional para versão 2.0)

### 8.2 Migrations
Planejar migrations incrementais para facilitar atualizações futuras sem perder dados.

### 8.3 Dados Iniciais (Seed)
- Categorias padrão do sistema
- Usuário administrador (para testes)

---

*Este documento serve como base para implementação das entidades no Entity Framework Core e deve ser atualizado conforme evolução do projeto.*