# Guía de Desarrollo - SoluYa

Esta guía contiene las mejores prácticas, estándares de código y flujo de trabajo para el desarrollo del proyecto SoluYa.

## 📋 Estándares de Código

### Backend (.NET Core)

#### Convenciones de Nomenclatura
```csharp
// Clases y métodos - PascalCase
public class UserService
{
    public async Task<UserDto> GetUserByIdAsync(int id)
    {
        // Implementation
    }
}

// Variables y parámetros - camelCase
public async Task<UserDto> CreateUserAsync(CreateUserCommand command)
{
    var newUser = await _userRepository.CreateAsync(command);
    return _mapper.Map<UserDto>(newUser);
}

// Constantes - UPPER_CASE
public const string DEFAULT_TIMEZONE = "UTC";
```

#### Estructura de Archivos
```
Features/
├── Users/
│   ├── Commands/
│   │   ├── CreateUser/
│   │   │   ├── CreateUserCommand.cs
│   │   │   ├── CreateUserCommandHandler.cs
│   │   │   └── CreateUserCommandValidator.cs
│   │   └── UpdateUser/
│   └── Queries/
│       ├── GetUserById/
│       └── GetUsers/
```

#### Patrones de Diseño
- **CQRS** - Separar comandos y consultas
- **Repository Pattern** - Abstracción de acceso a datos
- **Unit of Work** - Transacciones de base de datos
- **Dependency Injection** - Inyección de dependencias

### Frontend (Angular)

#### Convenciones de Nomenclatura
```typescript
// Componentes - PascalCase
export class UserProfileComponent {
  // Properties - camelCase
  public userName: string;
  private _isLoading: boolean = false;

  // Methods - camelCase
  public async loadUserData(): Promise<void> {
    // Implementation
  }
}

// Interfaces - PascalCase con prefijo I
export interface IUser {
  id: number;
  name: string;
  email: string;
}

// Enums - PascalCase
export enum UserRole {
  Client = 'client',
  Technician = 'technician'
}
```

#### Estructura de Archivos
```
features/
├── auth/
│   ├── components/
│   │   ├── login/
│   │   └── register/
│   ├── services/
│   ├── guards/
│   └── auth.module.ts
├── client/
│   ├── components/
│   ├── services/
│   └── client.module.ts
└── technician/
    ├── components/
    ├── services/
    └── technician.module.ts
```

## 🔄 Flujo de Trabajo Git

### Ramas
- **main** - Código de producción
- **develop** - Código de desarrollo
- **feature/*** - Nuevas características
- **bugfix/*** - Corrección de bugs
- **hotfix/*** - Correcciones urgentes

### Commits
```bash
# Formato: tipo(alcance): descripción

feat(auth): add JWT authentication
fix(api): resolve CORS issue
docs(readme): update installation guide
refactor(services): improve error handling
test(users): add unit tests for user service
```

### Pull Requests
1. Crear rama desde `develop`
2. Desarrollar funcionalidad
3. Ejecutar tests
4. Crear Pull Request
5. Code Review
6. Merge a `develop`

## 🧪 Testing

### Backend Testing

#### Unit Tests
```csharp
[TestFixture]
public class UserServiceTests
{
    private Mock<IUserRepository> _mockRepository;
    private UserService _userService;

    [SetUp]
    public void Setup()
    {
        _mockRepository = new Mock<IUserRepository>();
        _userService = new UserService(_mockRepository.Object);
    }

    [Test]
    public async Task GetUserById_ValidId_ReturnsUser()
    {
        // Arrange
        var userId = 1;
        var expectedUser = new User { Id = userId, Name = "Test User" };
        _mockRepository.Setup(r => r.GetByIdAsync(userId))
                      .ReturnsAsync(expectedUser);

        // Act
        var result = await _userService.GetUserByIdAsync(userId);

        // Assert
        Assert.That(result, Is.EqualTo(expectedUser));
    }
}
```

#### Integration Tests
```csharp
[TestFixture]
public class UserControllerIntegrationTests
{
    private TestServer _server;
    private HttpClient _client;

    [SetUp]
    public void Setup()
    {
        var builder = new WebHostBuilder()
            .UseStartup<TestStartup>();
        _server = new TestServer(builder);
        _client = _server.CreateClient();
    }

    [Test]
    public async Task GetUsers_ReturnsOkResult()
    {
        // Act
        var response = await _client.GetAsync("/api/users");

        // Assert
        Assert.That(response.StatusCode, Is.EqualTo(HttpStatusCode.OK));
    }
}
```

### Frontend Testing

#### Unit Tests
```typescript
describe('UserService', () => {
  let service: UserService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [UserService]
    });
    service = TestBed.inject(UserService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  it('should retrieve users', () => {
    const mockUsers = [
      { id: 1, name: 'User 1' },
      { id: 2, name: 'User 2' }
    ];

    service.getUsers().subscribe(users => {
      expect(users).toEqual(mockUsers);
    });

    const req = httpMock.expectOne('/api/users');
    expect(req.request.method).toBe('GET');
    req.flush(mockUsers);
  });
});
```

#### E2E Tests
```typescript
describe('User Authentication', () => {
  it('should login successfully', () => {
    cy.visit('/login');
    cy.get('[data-cy=email]').type('user@example.com');
    cy.get('[data-cy=password]').type('password123');
    cy.get('[data-cy=login-button]').click();
    cy.url().should('include', '/dashboard');
  });
});
```

## 🔧 Configuración de Desarrollo

### Backend

#### appsettings.Development.json
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=SoluYaDB_Dev;Trusted_Connection=True;MultipleActiveResultSets=true"
  },
  "Jwt": {
    "Key": "dev-jwt-key-for-development-only",
    "Issuer": "https://dev.soluya.com",
    "Audience": "https://dev.soluya.com"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
      "Microsoft": "Information"
    }
  }
}
```

#### launchSettings.json
```json
{
  "profiles": {
    "SoluYa.API": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "launchUrl": "swagger",
      "applicationUrl": "https://localhost:7202;http://localhost:7201",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```

### Frontend

#### environment.ts
```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:7202/api',
  signalRUrl: 'http://localhost:7202/hubs',
  version: '1.0.0',
  defaultLanguage: 'es',
  supportedLanguages: ['es', 'en'],
  enableDebug: true,
  logLevel: 'debug'
};
```

## 📊 Monitoreo y Logging

### Backend Logging
```csharp
public class UserService
{
    private readonly ILogger<UserService> _logger;

    public UserService(ILogger<UserService> logger)
    {
        _logger = logger;
    }

    public async Task<User> GetUserByIdAsync(int id)
    {
        _logger.LogInformation("Getting user with ID: {UserId}", id);
        
        try
        {
            var user = await _userRepository.GetByIdAsync(id);
            _logger.LogInformation("User retrieved successfully: {UserId}", id);
            return user;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error retrieving user with ID: {UserId}", id);
            throw;
        }
    }
}
```

### Frontend Logging
```typescript
export class LoggingService {
  private logLevel: string = environment.logLevel;

  info(message: string, data?: any): void {
    if (this.shouldLog('info')) {
      console.log(`[INFO] ${message}`, data);
    }
  }

  error(message: string, error?: any): void {
    if (this.shouldLog('error')) {
      console.error(`[ERROR] ${message}`, error);
    }
  }

  private shouldLog(level: string): boolean {
    const levels = ['debug', 'info', 'warn', 'error'];
    return levels.indexOf(level) >= levels.indexOf(this.logLevel);
  }
}
```

## 🔒 Seguridad

### Backend Security
- Validación de entrada con FluentValidation
- Autenticación JWT con refresh tokens
- Autorización basada en roles
- Rate limiting para prevenir abuso
- CORS configurado correctamente

### Frontend Security
- Sanitización de datos de entrada
- Validación en cliente y servidor
- Almacenamiento seguro de tokens
- HTTPS en producción
- Content Security Policy

## 🚀 Performance

### Backend Optimization
- Caching con Redis
- Paginación en consultas
- Lazy loading de entidades
- Compresión de respuestas
- Async/await en operaciones I/O

### Frontend Optimization
- Lazy loading de módulos
- OnPush change detection
- Virtual scrolling para listas grandes
- Service worker para cache
- Bundle optimization

## 📚 Recursos Adicionales

### Documentación
- [.NET Core Best Practices](https://docs.microsoft.com/en-us/dotnet/core/)
- [Angular Style Guide](https://angular.io/guide/styleguide)
- [MAUI Documentation](https://docs.microsoft.com/en-us/dotnet/maui/)

### Herramientas
- **SonarQube** - Análisis de calidad de código
- **StyleCop** - Análisis de estilo C#
- **ESLint** - Análisis de estilo TypeScript
- **Prettier** - Formateo de código

---

**Nota**: Esta guía debe ser actualizada regularmente para reflejar las mejores prácticas actuales y los estándares del equipo.
