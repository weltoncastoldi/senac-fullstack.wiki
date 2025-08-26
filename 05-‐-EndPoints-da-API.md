### 5.1 Estrutura de URLs
```
Base URL: https://localhost:7001/api/v1
```

### 5.2 Grupos de Endpoints

#### Autenticação
```
POST /auth/registrar    # Criar conta
POST /auth/login        # Fazer login
POST /auth/refresh      # Renovar token
```

#### Usuários
```
GET    /usuarios/perfil       # Obter perfil do usuário logado
PUT    /usuarios/perfil       # Atualizar perfil
PUT    /usuarios/senha        # Alterar senha
DELETE /usuarios/conta        # Excluir conta
```

#### Categorias
```
GET    /categorias           # Listar categorias (padrão + usuário)
POST   /categorias           # Criar categoria personalizada
PUT    /categorias/{id}      # Atualizar categoria
DELETE /categorias/{id}      # Excluir categoria
GET    /categorias/{id}      # Obter categoria específica
```

#### Transações
```
GET    /transacoes                    # Listar transações com filtros
POST   /transacoes                    # Criar transação
PUT    /transacoes/{id}               # Atualizar transação
DELETE /transacoes/{id}               # Excluir transação
GET    /transacoes/{id}               # Obter transação específica
GET    /transacoes/periodo/{inicio}/{fim}  # Transações por período
```

#### Relatórios
```
GET /relatorios/saldo-atual          # Saldo atual do usuário
GET /relatorios/saldo-mensal/{mes}/{ano}  # Saldo do mês
GET /relatorios/gastos-categoria     # Gastos por categoria
GET /relatorios/fluxo-caixa/{periodo} # Fluxo de caixa
```
