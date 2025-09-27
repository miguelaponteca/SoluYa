# Guía de Troubleshooting - SoluYa

Esta guía contiene soluciones para los problemas más comunes que pueden surgir durante el desarrollo y deployment del proyecto SoluYa.

## 🔧 Backend Issues

### Problemas de Base de Datos

#### Error: "Cannot connect to database"
```bash
# Verificar que SQL Server esté ejecutándose
# Windows
net start MSSQLSERVER

# Linux/macOS
sudo systemctl start mssql-server

# Verificar conexión
sqlcmd -S localhost -U sa -P YourPassword
```

**Solución:**
1. Verificar que el servicio SQL Server esté ejecutándose
2. Verificar la cadena de conexión en `appsettings.json`
3. Verificar que el usuario tenga permisos de acceso
4. Verificar firewall y puertos (1433)

#### Error: "Migration failed"
```bash
# Verificar migraciones pendientes
dotnet ef migrations list --project src/SoluYa.Infrastructure --startup-project src/SoluYa.API

# Revertir última migración
dotnet ef database update PreviousMigrationName --project src/SoluYa.Infrastructure --startup-project src/SoluYa.API

# Eliminar base de datos y recrear
dotnet ef database drop --project src/SoluYa.Infrastructure --startup-project src/SoluYa.API
dotnet ef database update --project src/SoluYa.Infrastructure --startup-project src/SoluYa.API
```

**Solución:**
1. Verificar que no haya conflictos en las migraciones
2. Revertir a una migración estable
3. Recrear la base de datos si es necesario

### Problemas de Autenticación JWT

#### Error: "Invalid token"
```json
// Verificar configuración JWT en appsettings.json
{
  "Jwt": {
    "Key": "YOUR_SECURE_JWT_KEY_HERE_MINIMUM_32_CHARACTERS",
    "Issuer": "https://soluya.com",
    "Audience": "https://soluya.com"
  }
}
```

**Solución:**
1. Verificar que la clave JWT tenga al menos 32 caracteres
2. Verificar que Issuer y Audience coincidan
3. Verificar que el token no haya expirado
4. Regenerar tokens si es necesario

#### Error: "Token expired"
```csharp
// Verificar configuración de expiración
services.Configure<JwtSettings>(configuration.GetSection("Jwt"));
```

**Solución:**
1. Verificar configuración de expiración de tokens
2. Implementar refresh token automático
3. Verificar zona horaria del servidor

### Problemas de CORS

#### Error: "CORS policy blocked"
```csharp
// Verificar configuración CORS en Program.cs
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowSpecificOrigins",
        builder =>
        {
            builder.WithOrigins("http://localhost:4200", "https://soluya.com")
                   .AllowAnyMethod()
                   .AllowAnyHeader()
                   .AllowCredentials();
        });
});
```

**Solución:**
1. Verificar que las URLs estén permitidas en CORS
2. Verificar que el frontend esté usando la URL correcta
3. Verificar configuración de credenciales

### Problemas de SignalR

#### Error: "SignalR connection failed"
```javascript
// Verificar configuración del cliente
const connection = new HubConnectionBuilder()
    .withUrl("http://localhost:7202/hubs/chat")
    .build();
```

**Solución:**
1. Verificar que el hub esté configurado correctamente
2. Verificar que la URL del hub sea correcta
3. Verificar configuración de CORS para WebSockets
4. Verificar que el servidor esté ejecutándose

## 🌐 Frontend Issues

### Problemas de Build

#### Error: "Module not found"
```bash
# Limpiar cache y reinstalar dependencias
rm -rf node_modules package-lock.json
npm cache clean --force
npm install
```

**Solución:**
1. Limpiar cache de npm
2. Eliminar node_modules y reinstalar
3. Verificar versiones de dependencias
4. Verificar configuración de TypeScript

#### Error: "Angular CLI not found"
```bash
# Instalar Angular CLI globalmente
npm install -g @angular/cli

# Verificar instalación
ng version
```

**Solución:**
1. Instalar Angular CLI globalmente
2. Verificar PATH del sistema
3. Usar npx para ejecutar comandos localmente

### Problemas de Routing

#### Error: "Page not found"
```typescript
// Verificar configuración de rutas
const routes: Routes = [
  { path: '', redirectTo: '/home', pathMatch: 'full' },
  { path: '**', component: NotFoundComponent }
];
```

**Solución:**
1. Verificar configuración de rutas en `app-routing.module.ts`
2. Verificar que el servidor esté configurado para SPA
3. Verificar configuración de nginx/Apache

### Problemas de PWA

#### Error: "Service worker not registered"
```typescript
// Verificar registro del service worker
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/ngsw-worker.js')
    .then(registration => console.log('SW registered'))
    .catch(error => console.log('SW registration failed'));
}
```

**Solución:**
1. Verificar que el service worker esté incluido en el build
2. Verificar configuración de `ngsw-config.json`
3. Verificar que el servidor sirva archivos estáticos correctamente

## 📱 Mobile App Issues

### Problemas de MAUI

#### Error: "Workload not installed"
```bash
# Instalar workloads MAUI
dotnet workload install maui
dotnet workload install maui-android
dotnet workload install maui-ios
dotnet workload install maui-maccatalyst
dotnet workload install maui-windows
```

**Solución:**
1. Instalar todos los workloads necesarios
2. Verificar versión de .NET SDK
3. Verificar configuración de Visual Studio

#### Error: "WebView not loading"
```csharp
// Verificar configuración del WebView
webView.Source = new UrlWebViewSource
{
    Url = "http://localhost:4200"
};
```

**Solución:**
1. Verificar que Angular esté ejecutándose
2. Verificar URL del WebView
3. Verificar configuración de red
4. Verificar permisos de internet

### Problemas de Permisos

#### Error: "Permission denied"
```xml
<!-- Verificar permisos en AndroidManifest.xml -->
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.CAMERA" />
```

**Solución:**
1. Verificar que los permisos estén declarados
2. Solicitar permisos en tiempo de ejecución
3. Verificar configuración de Info.plist (iOS)

## 🔍 Debugging

### Backend Debugging

#### Habilitar Logs Detallados
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
      "Microsoft": "Information",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  }
}
```

#### Usar Swagger para Testing
```bash
# Acceder a Swagger UI
http://localhost:7202/swagger
```

### Frontend Debugging

#### Habilitar Logs de Desarrollo
```typescript
// environment.ts
export const environment = {
  production: false,
  enableDebug: true,
  logLevel: 'debug'
};
```

#### Usar Chrome DevTools
1. Abrir DevTools (F12)
2. Verificar Console para errores
3. Verificar Network para requests fallidos
4. Verificar Application para storage

### Mobile Debugging

#### Android Debugging
```bash
# Ver logs de Android
adb logcat

# Filtrar logs de la app
adb logcat | grep "SoluYa"
```

#### iOS Debugging
1. Usar Xcode para debugging
2. Verificar Console en Xcode
3. Usar Safari Web Inspector para WebView

## 🚀 Performance Issues

### Backend Performance

#### Problemas de Base de Datos
```sql
-- Verificar queries lentas
SELECT TOP 10 
    qs.sql_handle,
    qs.execution_count,
    qs.total_elapsed_time / qs.execution_count as avg_elapsed_time,
    SUBSTRING(qt.text, (qs.statement_start_offset/2)+1,
        ((CASE qs.statement_end_offset
            WHEN -1 THEN DATALENGTH(qt.text)
            ELSE qs.statement_end_offset
        END - qs.statement_start_offset)/2) + 1) as statement_text
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) qt
ORDER BY avg_elapsed_time DESC;
```

**Solución:**
1. Optimizar queries con índices
2. Implementar caching
3. Usar paginación
4. Optimizar Entity Framework queries

#### Problemas de Memoria
```csharp
// Implementar disposición de recursos
using (var scope = serviceProvider.CreateScope())
{
    var service = scope.ServiceProvider.GetRequiredService<IMyService>();
    await service.DoSomethingAsync();
}
```

### Frontend Performance

#### Problemas de Bundle Size
```bash
# Analizar bundle
npm run analyze

# Optimizar imports
import { Component } from '@angular/core'; // ✅
import * as moment from 'moment'; // ❌
```

**Solución:**
1. Usar lazy loading
2. Optimizar imports
3. Implementar tree shaking
4. Usar CDN para librerías grandes

## 🔒 Security Issues

### Problemas de Autenticación

#### Error: "Invalid credentials"
```csharp
// Verificar hashing de contraseñas
var hashedPassword = _passwordHasher.HashPassword(user, password);
var result = _passwordHasher.VerifyHashedPassword(user, hashedPassword, password);
```

**Solución:**
1. Verificar algoritmo de hashing
2. Verificar salt y pepper
3. Implementar rate limiting
4. Verificar logs de autenticación

### Problemas de Autorización

#### Error: "Access denied"
```csharp
// Verificar roles y permisos
[Authorize(Roles = "Technician")]
public async Task<IActionResult> GetTechnicianData()
{
    // Implementation
}
```

**Solución:**
1. Verificar configuración de roles
2. Verificar claims del usuario
3. Verificar políticas de autorización
4. Verificar middleware de autenticación

## 📞 Getting Help

### Recursos Útiles

1. **Documentación Oficial**
   - [.NET Core Documentation](https://docs.microsoft.com/en-us/dotnet/core/)
   - [Angular Documentation](https://angular.io/docs)
   - [MAUI Documentation](https://docs.microsoft.com/en-us/dotnet/maui/)

2. **Stack Overflow**
   - Buscar problemas similares
   - Usar tags específicos: `dotnet-core`, `angular`, `maui`

3. **GitHub Issues**
   - Crear issue con detalles específicos
   - Incluir logs y configuración
   - Proporcionar pasos para reproducir

### Información para Reportar Problemas

Al reportar un problema, incluir:

1. **Descripción del problema**
2. **Pasos para reproducir**
3. **Comportamiento esperado vs actual**
4. **Logs de error**
5. **Configuración del sistema**
6. **Versiones de software**

### Ejemplo de Reporte
```
**Problema**: Error de conexión a base de datos

**Descripción**: La aplicación no puede conectarse a SQL Server

**Pasos para reproducir**:
1. Ejecutar `dotnet run`
2. Intentar acceder a /api/users
3. Error 500 en la respuesta

**Logs**:
[Error] Connection failed: Server=localhost;Database=SoluYaDB

**Configuración**:
- .NET 9.0
- SQL Server 2022
- Windows 11

**Comportamiento esperado**: Conexión exitosa a la base de datos
```

---

**Nota**: Esta guía debe ser actualizada regularmente con nuevos problemas y soluciones encontradas durante el desarrollo.
