# SoluYa - Plataforma de Servicios Técnicos

SoluYa es una plataforma completa para conectar clientes con técnicos especializados, facilitando la gestión de servicios técnicos con funcionalidades avanzadas como chat en tiempo real, pagos seguros, y sistema de calificaciones.

## 🏗️ Arquitectura del Proyecto

El proyecto está dividido en tres componentes principales:

- **SoluYaBackend** - API REST en .NET Core 9 con Clean Architecture
- **SoluYaUI** - Frontend en Angular 19 con PWA
- **SoluYaApp** - Aplicación móvil en .NET MAUI

## 📋 Prerrequisitos

### Software Requerido

- **.NET 9 SDK** - [Descargar aquí](https://dotnet.microsoft.com/download/dotnet/9.0)
- **Node.js 18+** - [Descargar aquí](https://nodejs.org/)
- **SQL Server** (LocalDB, Express, o Developer Edition)
- **Visual Studio 2022** o **Visual Studio Code**
- **Angular CLI** - `npm install -g @angular/cli`

### Verificación de Instalación

```bash
# Verificar .NET
dotnet --version

# Verificar Node.js
node --version
npm --version

# Verificar Angular CLI
ng version
```

## 🚀 Configuración Inicial

### 1. Clonar el Repositorio

```bash
git clone <repository-url>
cd Uniandes
```

### 2. Configurar Base de Datos

1. Abrir SQL Server Management Studio o usar Visual Studio
2. Crear una nueva base de datos llamada `SoluYaDB`
3. Ejecutar las migraciones del backend (ver instrucciones en SoluYaBackend/README.md)

### 3. Configurar Variables de Entorno

#### Backend (.NET)
- Copiar `SoluYaBackend/src/SoluYa.API/appsettings.json` a `appsettings.Development.json`
- Actualizar la cadena de conexión y configuración JWT

#### Frontend (Angular)
- Actualizar URLs en `SoluYaUI/src/environments/environment.ts`
- Configurar Firebase para notificaciones push

#### App Móvil (MAUI)
- Configurar URLs en `SoluYaApp/SoluYaApp.Mobile/Resources/Raw/config.json`

## 📁 Estructura del Proyecto

```
Uniandes/
├── SoluYaBackend/          # API REST (.NET Core 9)
│   ├── src/
│   │   ├── SoluYa.API/     # Capa de presentación
│   │   ├── SoluYa.Application/  # Lógica de aplicación
│   │   ├── SoluYa.Domain/  # Entidades y reglas de negocio
│   │   └── SoluYa.Infrastructure/  # Persistencia y servicios externos
│   └── README.md
├── SoluYaUI/               # Frontend (Angular 19)
│   ├── src/
│   │   ├── app/
│   │   ├── assets/
│   │   └── environments/
│   └── README.md
├── SoluYaApp/              # App Móvil (.NET MAUI)
│   ├── SoluYaApp.Mobile/
│   └── README.md
└── README.md               # Este archivo
```

## 🔧 Configuración por Componente

### Backend (SoluYaBackend)
- **Puerto**: 7202
- **Base de datos**: SQL Server
- **Autenticación**: JWT + Refresh Tokens
- **Documentación**: Swagger en `/swagger`

Ver [SoluYaBackend/README.md](SoluYaBackend/README.md) para instrucciones detalladas.

### Frontend (SoluYaUI)
- **Puerto**: 4200
- **Framework**: Angular 19
- **UI**: Angular Material
- **Estado**: NgRx
- **PWA**: Habilitado

Ver [SoluYaUI/README.md](SoluYaUI/README.md) para instrucciones detalladas.

### App Móvil (SoluYaApp)
- **Framework**: .NET MAUI
- **Plataformas**: Android, iOS, Windows, macOS
- **Integración**: WebView con Angular

Ver [SoluYaApp/README.md](SoluYaApp/README.md) para instrucciones detalladas.

## 🏃‍♂️ Ejecutar el Proyecto

### Desarrollo Local

1. **Iniciar Backend**:
   ```bash
   cd SoluYaBackend
   dotnet run --project src/SoluYa.API
   ```

2. **Iniciar Frontend**:
   ```bash
   cd SoluYaUI
   npm install
   ng serve
   ```

3. **Iniciar App Móvil** (opcional):
   ```bash
   cd SoluYaApp
   dotnet build
   dotnet run --project SoluYaApp.Mobile
   ```

### URLs de Acceso

- **API Backend**: http://localhost:7202
- **Swagger**: http://localhost:7202/swagger
- **Frontend**: http://localhost:4200
- **App Móvil**: Se ejecuta localmente

## 🔐 Configuración de Seguridad

### Variables Sensibles

Antes de compartir el proyecto, asegúrate de:

1. **Eliminar cadenas de conexión reales**
2. **Reemplazar claves JWT con placeholders**
3. **Ocultar credenciales de Firebase**
4. **Remover tokens de API externos**

### Archivos de Configuración

- `appsettings.json` - Configuración del backend
- `environment.ts` - Variables de entorno del frontend
- `config.json` - Configuración de la app móvil

## 📚 Documentación Adicional

- [Guía de Desarrollo](docs/development-guide.md)
- [API Documentation](docs/api-documentation.md)
- [Deployment Guide](docs/deployment-guide.md)
- [Troubleshooting](docs/troubleshooting.md)

## 🤝 Contribución

1. Fork el proyecto
2. Crear una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abrir un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

## 📞 Soporte

Para soporte técnico o preguntas:
- Email: soporte@soluya.com
- Documentación: [docs.soluya.com](https://docs.soluya.com)
- Issues: [GitHub Issues](https://github.com/soluya/issues)

---

**Nota**: Este proyecto está en desarrollo activo. Algunas funcionalidades pueden estar en construcción.
