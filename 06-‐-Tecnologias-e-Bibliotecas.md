### 6.1 Principais Dependências

#### MeuCorre.Domain
- Nenhuma dependência externa (regra da Clean Architecture)

#### MeuCorre.Application
```xml
<PackageReference Include="AutoMapper" Version="12.0.1" />
<PackageReference Include="FluentValidation" Version="11.8.0" />
<PackageReference Include="MediatR" Version="12.2.0" />
```

#### MeuCorre.Infrastructure
```xml
<PackageReference Include="Microsoft.EntityFrameworkCore" Version="8.0.0" />
<PackageReference Include="Pomelo.EntityFrameworkCore.MySql" Version="8.0.0" />
<PackageReference Include="Microsoft.EntityFrameworkCore.Tools" Version="8.0.0" />
```

#### MeuCorre.API
```xml
<PackageReference Include="Microsoft.AspNetCore.Authentication.JwtBearer" Version="8.0.0" />
<PackageReference Include="Swashbuckle.AspNetCore" Version="6.5.0" />
<PackageReference Include="Serilog.AspNetCore" Version="8.0.0" />
```

### 6.2 Configuração do MySQL
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=MeuCorreDB;Uid=root;Pwd=senha;charset=utf8mb4;"
  }
}
```