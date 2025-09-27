# Guía de Deployment - SoluYa

Esta guía detalla el proceso de deployment para todos los componentes del proyecto SoluYa en diferentes ambientes.

## 🏗️ Arquitectura de Deployment

### Ambientes
- **Development** - Desarrollo local
- **Staging** - Pruebas y validación
- **Production** - Ambiente de producción

### Componentes
- **Backend API** - .NET Core 9
- **Frontend Web** - Angular 19
- **Mobile App** - .NET MAUI
- **Database** - SQL Server
- **Cache** - Redis (opcional)

## 🚀 Backend Deployment

### Docker Deployment

#### Dockerfile
```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS base
WORKDIR /app
EXPOSE 80
EXPOSE 443

FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src
COPY ["src/SoluYa.API/SoluYa.API.csproj", "src/SoluYa.API/"]
COPY ["src/SoluYa.Application/SoluYa.Application.csproj", "src/SoluYa.Application/"]
COPY ["src/SoluYa.Domain/SoluYa.Domain.csproj", "src/SoluYa.Domain/"]
COPY ["src/SoluYa.Infrastructure/SoluYa.Infrastructure.csproj", "src/SoluYa.Infrastructure/"]
RUN dotnet restore "src/SoluYa.API/SoluYa.API.csproj"
COPY . .
WORKDIR "/src/src/SoluYa.API"
RUN dotnet build "SoluYa.API.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "SoluYa.API.csproj" -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "SoluYa.API.dll"]
```

#### Docker Compose
```yaml
version: '3.8'
services:
  api:
    build: .
    ports:
      - "7202:80"
    environment:
      - ASPNETCORE_ENVIRONMENT=Production
      - ConnectionStrings__DefaultConnection=Server=db;Database=SoluYaDB;User Id=sa;Password=YourPassword123!
    depends_on:
      - db
      - redis

  db:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      - ACCEPT_EULA=Y
      - SA_PASSWORD=YourPassword123!
    ports:
      - "1433:1433"
    volumes:
      - sqlserver_data:/var/opt/mssql

  redis:
    image: redis:alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

volumes:
  sqlserver_data:
  redis_data:
```

### Azure Deployment

#### Azure App Service
```bash
# Login a Azure
az login

# Crear grupo de recursos
az group create --name SoluYa-RG --location eastus

# Crear plan de App Service
az appservice plan create --name SoluYa-Plan --resource-group SoluYa-RG --sku B1

# Crear App Service
az webapp create --name SoluYa-API --resource-group SoluYa-RG --plan SoluYa-Plan --runtime "DOTNETCORE:9.0"

# Configurar variables de entorno
az webapp config appsettings set --name SoluYa-API --resource-group SoluYa-RG --settings \
  ConnectionStrings__DefaultConnection="Server=your-server.database.windows.net;Database=SoluYaDB;User Id=your-user;Password=your-password" \
  Jwt__Key="your-production-jwt-key" \
  ASPNETCORE_ENVIRONMENT="Production"

# Deploy
az webapp deployment source config-zip --resource-group SoluYa-RG --name SoluYa-API --src ./publish.zip
```

#### Azure SQL Database
```bash
# Crear servidor SQL
az sql server create --name SoluYa-SQL --resource-group SoluYa-RG --location eastus --admin-user sqladmin --admin-password YourPassword123!

# Crear base de datos
az sql db create --resource-group SoluYa-RG --server SoluYa-SQL --name SoluYaDB --service-objective S0

# Configurar firewall
az sql server firewall-rule create --resource-group SoluYa-RG --server SoluYa-SQL --name AllowAzure --start-ip-address 0.0.0.0 --end-ip-address 0.0.0.0
```

### AWS Deployment

#### AWS ECS
```json
{
  "family": "soluya-api",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "256",
  "memory": "512",
  "containerDefinitions": [
    {
      "name": "soluya-api",
      "image": "your-registry/soluya-api:latest",
      "portMappings": [
        {
          "containerPort": 80,
          "protocol": "tcp"
        }
      ],
      "environment": [
        {
          "name": "ASPNETCORE_ENVIRONMENT",
          "value": "Production"
        }
      ],
      "secrets": [
        {
          "name": "ConnectionStrings__DefaultConnection",
          "valueFrom": "arn:aws:secretsmanager:region:account:secret:db-connection"
        }
      ]
    }
  ]
}
```

## 🌐 Frontend Deployment

### Build de Producción
```bash
# Navegar al directorio del frontend
cd SoluYaUI

# Instalar dependencias
npm install

# Build de producción
ng build --configuration=production

# Los archivos se generan en dist/soluya-ui/
```

### Nginx Configuration
```nginx
server {
    listen 80;
    server_name soluya.com www.soluya.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name soluya.com www.soluya.com;

    ssl_certificate /etc/letsencrypt/live/soluya.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/soluya.com/privkey.pem;

    root /var/www/soluya-ui;
    index index.html;

    # Gzip compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css text/xml text/javascript application/javascript application/xml+rss application/json;

    # Cache static assets
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Angular routing
    location / {
        try_files $uri $uri/ /index.html;
    }

    # API proxy
    location /api/ {
        proxy_pass http://localhost:7202/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

    # SignalR proxy
    location /hubs/ {
        proxy_pass http://localhost:7202/hubs/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

### Azure Static Web Apps
```yaml
# .github/workflows/azure-static-web-apps.yml
name: Deploy to Azure Static Web Apps

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  build_and_deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          
      - name: Install dependencies
        run: npm install
        
      - name: Build
        run: npm run build:prod
        
      - name: Deploy
        uses: Azure/static-web-apps-deploy@v1
        with:
          azure_static_web_apps_api_token: ${{ secrets.AZURE_STATIC_WEB_APPS_API_TOKEN }}
          repo_token: ${{ secrets.GITHUB_TOKEN }}
          action: "upload"
          app_location: "/"
          output_location: "dist/soluya-ui"
```

### AWS S3 + CloudFront
```bash
# Crear bucket S3
aws s3 mb s3://soluya-ui

# Configurar bucket para hosting estático
aws s3 website s3://soluya-ui --index-document index.html --error-document index.html

# Subir archivos
aws s3 sync dist/soluya-ui s3://soluya-ui --delete

# Crear distribución CloudFront
aws cloudfront create-distribution \
  --distribution-config file://cloudfront-config.json
```

## 📱 Mobile App Deployment

### Android

#### Google Play Store
```bash
# Build AAB
dotnet build -c Release -f net9.0-android -p:AndroidPackageFormat=aab

# Firmar APK/AAB
jarsigner -verbose -sigalg SHA256withRSA -digestalg SHA-256 -keystore my-release-key.keystore app-release.aab alias_name

# Optimizar APK
zipalign -v 4 app-release.aab app-release-aligned.aab
```

#### Firebase App Distribution
```bash
# Instalar Firebase CLI
npm install -g firebase-tools

# Login a Firebase
firebase login

# Configurar proyecto
firebase init

# Subir build
firebase appdistribution:distribute app-release.apk \
  --app FIREBASE_APP_ID \
  --groups "testers" \
  --release-notes "Nueva versión con mejoras"
```

### iOS

#### App Store Connect
```bash
# Build para distribución
dotnet build -c Release -f net9.0-ios

# Crear archivo IPA
xcrun -sdk iphoneos PackageApplication \
  -v "bin/Release/net9.0-ios/ios-build/MyApp.app" \
  -o "MyApp.ipa" \
  --sign "iPhone Distribution: Your Name" \
  --embed "YourApp.mobileprovision"
```

#### TestFlight
```bash
# Subir a TestFlight usando Xcode
# 1. Archive en Xcode
# 2. Distribute App
# 3. App Store Connect
# 4. TestFlight
```

### Windows

#### Microsoft Store
```bash
# Build MSIX
dotnet build -c Release -f net9.0-windows10.0.19041.0

# Crear paquete MSIX
makeappx pack /d "bin/Release/net9.0-windows10.0.19041.0" /p "SoluYa.msix"

# Firmar paquete
signtool sign /fd SHA256 /a /t http://timestamp.digicert.com SoluYa.msix
```

## 🔧 Configuración de Producción

### Variables de Entorno

#### Backend
```bash
# Base de datos
ConnectionStrings__DefaultConnection=Server=prod-server;Database=SoluYaDB;User Id=prod-user;Password=secure-password;

# JWT
Jwt__Key=your-very-secure-jwt-key-minimum-32-characters
Jwt__Issuer=https://api.soluya.com
Jwt__Audience=https://soluya.com

# Logging
Serilog__MinimumLevel__Default=Warning
Serilog__WriteTo__0__Name=File
Serilog__WriteTo__0__Args__path=logs/soluya-.txt
Serilog__WriteTo__0__Args__rollingInterval=Day

# CORS
AllowedOrigins__0=https://soluya.com
AllowedOrigins__1=https://www.soluya.com
```

#### Frontend
```typescript
// environment.prod.ts
export const environment = {
  production: true,
  apiUrl: 'https://api.soluya.com/api',
  signalRUrl: 'https://api.soluya.com/hubs',
  firebase: {
    apiKey: 'YOUR_FIREBASE_API_KEY',
    authDomain: 'soluya.firebaseapp.com',
    projectId: 'soluya',
    storageBucket: 'soluya.appspot.com',
    messagingSenderId: '123456789',
    appId: '1:123456789:web:abcdef'
  }
};
```

### SSL/TLS Configuration

#### Let's Encrypt
```bash
# Instalar Certbot
sudo apt-get install certbot python3-certbot-nginx

# Obtener certificado
sudo certbot --nginx -d soluya.com -d www.soluya.com

# Renovar automáticamente
sudo crontab -e
# Agregar: 0 12 * * * /usr/bin/certbot renew --quiet
```

#### Azure Application Gateway
```json
{
  "sslCertificates": [
    {
      "name": "soluya-ssl-cert",
      "properties": {
        "data": "base64-encoded-certificate",
        "password": "certificate-password"
      }
    }
  ]
}
```

## 📊 Monitoreo y Logging

### Application Insights
```csharp
// Program.cs
builder.Services.AddApplicationInsightsTelemetry();

// appsettings.json
{
  "ApplicationInsights": {
    "ConnectionString": "YOUR_APP_INSIGHTS_CONNECTION_STRING"
  }
}
```

### Log Analytics
```csharp
// Configurar Serilog para Azure Log Analytics
Log.Logger = new LoggerConfiguration()
    .WriteTo.AzureAnalytics(workspaceId: "your-workspace-id", authenticationId: "your-auth-id")
    .CreateLogger();
```

### Health Checks
```csharp
// Program.cs
builder.Services.AddHealthChecks()
    .AddSqlServer(Configuration.GetConnectionString("DefaultConnection"))
    .AddRedis(Configuration.GetConnectionString("Redis"));

app.MapHealthChecks("/health");
```

## 🔒 Seguridad

### Firewall Configuration
```bash
# UFW (Ubuntu)
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 22/tcp
sudo ufw enable

# Azure NSG
az network nsg rule create \
  --resource-group SoluYa-RG \
  --nsg-name SoluYa-NSG \
  --name Allow-HTTP \
  --protocol tcp \
  --priority 100 \
  --destination-port-range 80
```

### Database Security
```sql
-- Crear usuario con permisos limitados
CREATE LOGIN soluya_user WITH PASSWORD = 'StrongPassword123!';
CREATE USER soluya_user FOR LOGIN soluya_user;

-- Asignar permisos específicos
GRANT SELECT, INSERT, UPDATE, DELETE ON SCHEMA::dbo TO soluya_user;
DENY CREATE, ALTER, DROP ON SCHEMA::dbo TO soluya_user;
```

## 🚀 CI/CD Pipeline

### GitHub Actions
```yaml
name: Deploy SoluYa

on:
  push:
    branches: [ main ]

jobs:
  deploy-backend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup .NET
        uses: actions/setup-dotnet@v3
        with:
          dotnet-version: '9.0.x'
          
      - name: Build and test
        run: |
          dotnet restore
          dotnet build --no-restore
          dotnet test --no-build --verbosity normal
          
      - name: Deploy to Azure
        run: |
          dotnet publish -c Release -o ./publish
          az webapp deployment source config-zip --resource-group SoluYa-RG --name SoluYa-API --src ./publish.zip

  deploy-frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          
      - name: Install dependencies
        run: npm install
        
      - name: Build
        run: npm run build:prod
        
      - name: Deploy to Azure Static Web Apps
        uses: Azure/static-web-apps-deploy@v1
        with:
          azure_static_web_apps_api_token: ${{ secrets.AZURE_STATIC_WEB_APPS_API_TOKEN }}
          repo_token: ${{ secrets.GITHUB_TOKEN }}
          action: "upload"
          app_location: "/"
          output_location: "dist/soluya-ui"
```

## 🔍 Troubleshooting

### Problemas Comunes

1. **Error de conexión a base de datos**
   - Verificar firewall
   - Verificar cadena de conexión
   - Verificar permisos de usuario

2. **Error de CORS**
   - Verificar configuración de CORS en backend
   - Verificar URLs permitidas

3. **Error de SSL**
   - Verificar certificado
   - Verificar configuración de nginx
   - Verificar redirecciones

4. **Error de build**
   - Verificar versiones de SDK
   - Verificar dependencias
   - Verificar configuración de ambiente

---

**Nota**: Esta guía debe ser actualizada según las necesidades específicas del proyecto y las mejores prácticas de la industria.
