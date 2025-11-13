## 🚀 Guia Moderno: Angular & Consumo de API

### 📋 O que você vai aprender

1.  Configuração do ambiente (instalação).
2.  Estrutura de pastas profissional.
3.  Configuração do cliente HTTP (Moderno/Standalone).
4.  Criação de Tipagem, Serviço e Componente.

-----

### Passo 1: Preparando o Terreno (Para Leigos)

Antes de construir a casa, precisamos das ferramentas. O Angular precisa de um "motor" para rodar no seu computador, chamado Node.js.

1.  **Instale o Node.js:**

      * Acesse [[nodejs.org](https://nodejs.org/)](https://nodejs.org/).
      * Baixe a versão **LTS** (Long Term Support). Ela é a mais estável.
      * Instale clicando em "Next" até o fim.

2.  **Instale o Angular CLI (A caixa de ferramentas):**

      * Abra o terminal do seu computador (CMD no Windows ou Terminal no Mac/Linux).
      * Digite o comando abaixo e aperte Enter:
        ```bash
        npm install -g @angular/cli
        ```

3.  **Crie o Projeto:**

      * No terminal, navegue até a pasta onde quer o projeto e digite:
        ```bash
        ng new meu-app-angular
        ```
      * Se perguntar sobre CSS, escolha **SCSS** ou **CSS**.
      * Se perguntar sobre SSR (Server-Side Rendering), pode colocar **No** para começar simples.

-----

### Passo 2: Estrutura de Pastas (Melhores Práticas)

Não jogue todo o código na raiz. Vamos organizar como um profissional. Dentro da pasta `src/app`, vamos criar a seguinte estrutura:

  * 📂 **app**
      * 📂 **core** (Coisas essenciais que rodam o app, ex: configurações globais)
      * 📂 **models** (Onde definimos "o que" são os dados, ex: O que é um Usuário?)
      * 📂 **services** (A lógica pesada e comunicação com API)
      * 📂 **pages** (Ou components, onde fica o que o usuário vê)

-----

### Passo 3: Configurando o HttpClient (Moderno)

Nas versões modernas (v17/18/19+), não usamos mais o `app.module.ts`. Usamos a configuração standalone.

Abra o arquivo `src/app/app.config.ts`:

```typescript
import { ApplicationConfig, provideZoneChangeDetection } from '@angular/core';
import { provideRouter } from '@angular/router';
import { routes } from './app.routes';

// 1. Importe o provideHttpClient
import { provideHttpClient } from '@angular/common/http';

export const appConfig: ApplicationConfig = {
  providers: [
    provideZoneChangeDetection({ eventCoalescing: true }),
    provideRouter(routes),
    
    // 2. Adicione esta linha. Ela habilita o "poder" de fazer requisições HTTP em todo o app.
    provideHttpClient() 
  ]
};
```

-----

### Passo 4: O Código (Explicado para Juniors)

Vamos criar um exemplo onde consumimos uma lista de usuários de uma API falsa (`jsonplaceholder`).

#### A. O Modelo (Interface)

*Arquivo: `src/app/models/user.interface.ts`*

Isso serve para o TypeScript te ajudar. Ele garante que você não tente acessar um dado que não existe.

```typescript
// Define o "formato" do objeto que virá da API.
export interface User {
  id: number;
  name: string;
  email: string;
  website: string;
}
```

#### B. O Serviço (Service)

*Arquivo: `src/app/services/user.service.ts`*

O Serviço é o "garçom". O componente pede os dados, o serviço vai na API (cozinha), busca e traz de volta.

```typescript
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';
import { User } from '../models/user.interface';

// @Injectable: Diz ao Angular que essa classe pode ser injetada em outros lugares.
// providedIn: 'root' significa que existe apenas UMA instância desse serviço para o app todo (Singleton).
@Injectable({
  providedIn: 'root'
})
export class UserService {
  
  // URL da API que vamos consumir
  private apiUrl = 'https://jsonplaceholder.typicode.com/users';

  // INJEÇÃO DE DEPENDÊNCIA MODERNA:
  // Ao invés do construtor, usamos 'inject()'. É mais limpo e fácil de ler.
  private http = inject(HttpClient);

  /**
   * Método para buscar todos os usuários.
   * Retorna um Observable<User[]>.
   * Pense no Observable como um "cano" de água. Os dados (água) virão por ele no futuro.
   */
  getUsers(): Observable<User[]> {
    // O <User[]> avisa ao TS que a resposta será uma Lista de Usuários.
    return this.http.get<User[]>(this.apiUrl);
  }
}
```

#### C. O Componente (Component)

*Arquivo: `src/app/pages/user-list/user-list.component.ts`*

Aqui usamos **Signals** (o futuro do gerenciamento de estado no Angular) e a nova sintaxe de template (`@for`).

```typescript
import { Component, inject, OnInit, signal } from '@angular/core';
import { CommonModule } from '@angular/common';
import { UserService } from '../../services/user.service';
import { User } from '../../models/user.interface';

@Component({
  selector: 'app-user-list',
  standalone: true, // Indica que este componente não precisa de um NgModule
  imports: [CommonModule], // Importamos módulos necessários aqui
  template: `
    <div class="container">
      <h2>Lista de Usuários</h2>

      @if (errorMessage()) {
        <div class="error">{{ errorMessage() }}</div>
      }

      @if (users().length === 0 && !errorMessage()) {
        <p>Carregando usuários...</p>
      }

      <ul class="user-list">
        @for (user of users(); track user.id) {
          <li class="user-card">
            <strong>{{ user.name }}</strong> <br>
            <small>{{ user.email }}</small>
          </li>
        }
      </ul>
    </div>
  `,
  styles: [`
    .container { padding: 20px; font-family: sans-serif; }
    .user-list { list-style: none; padding: 0; }
    .user-card { 
      background: #f4f4f4; 
      margin-bottom: 10px; 
      padding: 10px; 
      border-radius: 5px; 
    }
    .error { color: red; background: #ffd2d2; padding: 10px; }
  `]
})
export class UserListComponent implements OnInit {
  
  // Injetamos o serviço criado anteriormente
  private userService = inject(UserService);

  // SIGNALS:
  // A maneira moderna de guardar dados. Quando o signal muda, o Angular
  // atualiza a tela "cirurgicamente", sem precisar checar tudo.
  // Inicializamos com uma lista vazia [].
  users = signal<User[]>([]);
  errorMessage = signal<string>('');

  // ngOnInit: Método executado assim que o componente "nasce".
  ngOnInit(): void {
    this.loadUsers();
  }

  loadUsers() {
    // Assinamos (subscribe) o Observable do serviço.
    // O Observable "envia" os dados e nós pegamos aqui.
    this.userService.getUsers().subscribe({
      
      // 'next': Ocorre quando dá tudo certo e os dados chegam.
      next: (data) => {
        // Atualizamos o Signal com os dados recebidos. A tela muda automaticamente.
        this.users.set(data);
      },
      
      // 'error': Ocorre se a API falhar (ex: servidor desligado).
      error: (err) => {
        console.error('Ocorreu um erro', err);
        this.errorMessage.set('Não foi possível carregar os usuários.');
      }
    });
  }
}
```

-----

### Passo 5: Exibindo na Tela

Para finalizar, vá no arquivo `src/app/app.component.ts`, importe o seu novo componente e coloque ele no HTML:

```typescript
import { Component } from '@angular/core';
import { UserListComponent } from './pages/user-list/user-list.component'; // Importe aqui

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [UserListComponent], // Adicione aos imports
  template: `
    <h1>Meu App Angular 20</h1>
    <hr>
    <app-user-list></app-user-list> `
})
export class AppComponent {}
```

-----

### 💡 Resumo das Melhores Práticas Utilizadas

1.  **Standalone Components:** Remove a complexidade de Módulos (`NgModules`). É o padrão atual.
2.  **Inject Function:** Usar `inject()` em vez de construtores deixa o código mais legível e fácil de testar.
3.  **Signals:** Usados para armazenar o estado (`users` e `errorMessage`). Melhora a performance de renderização.
4.  **Control Flow (`@if`, `@for`):** Nova sintaxe de template que é mais performática e legível que as antigas diretivas estruturais.
5.  **Tipagem Forte:** Uso de Interfaces (`User`) para garantir integridade dos dados.

Gostaria que eu gerasse um arquivo de **Teste Unitário (Spec)** simples para explicar como testar esse serviço que acabamos de criar?