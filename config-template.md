# Plantilla de Configuración - SoluYa

Este archivo contiene todas las configuraciones necesarias que deben ser actualizadas antes de ejecutar el proyecto SoluYa.

## ⚠️ IMPORTANTE

**Antes de compartir el proyecto, asegúrate de:**
1. Reemplazar todas las cadenas de conexión reales con placeholders
2. Cambiar todas las claves JWT con valores seguros
3. Ocultar credenciales de Firebase y otros servicios
4. Remover tokens de API y claves privadas

## 🔧 Backend Configuration

### 1. Base de Datos (SoluYaBackend/src/SoluYa.API/appsettings.json)

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=YOUR_SERVER;Database=SoluYaDB;User Id=YOUR_USER;Password=YOUR_PASSWORD;Trusted_Connection=True;MultipleActiveResultSets=true"
  },
  "Jwt": {
    "Key": "YOUR_SECURE_JWT_KEY_HERE_MINIMUM_32_CHARACTERS_LONG",
    "Issuer": "https://soluya.com",
    "Audience": "https://soluya.com",
    "ExpirationMinutes": 60,
    "RefreshTokenExpirationDays": 7
  },
  "Serilog": {
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Warning",
        "System": "Warning"
      }
    },
    "WriteTo": [
      {
        "Name": "File",
        "Args": {
          "path": "logs/soluya-.txt",
          "rollingInterval": "Day",
          "retainedFileCountLimit": 30
        }
      }
    ]
  },
  "CORS": {
    "AllowedOrigins": [
      "http://localhost:4200",
      "https://soluya.com",
      "https://www.soluya.com"
    ]
  },
  "RateLimiting": {
    "PermitLimit": 100,
    "Window": "00:01:00",
    "SegmentsPerWindow": 10
  }
}
```

### 2. Configuración de Desarrollo (appsettings.Development.json)

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=SoluYaDB_Dev;Trusted_Connection=True;MultipleActiveResultSets=true"
  },
  "Jwt": {
    "Key": "dev-jwt-key-for-development-only-not-for-production",
    "Issuer": "https://dev.soluya.com",
    "Audience": "https://dev.soluya.com"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
      "Microsoft": "Information",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  }
}
```

### 3. Variables de Entorno de Producción

```bash
# Base de datos
ConnectionStrings__DefaultConnection=Server=prod-server.database.windows.net;Database=SoluYaDB;User Id=prod-user;Password=secure-password;

# JWT
Jwt__Key=your-very-secure-jwt-key-minimum-32-characters-long-for-production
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

## 🌐 Frontend Configuration

### 1. Desarrollo (SoluYaUI/src/environments/environment.ts)

```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:7202/api',
  signalRUrl: 'http://localhost:7202/hubs',
  version: '1.0.0',
  defaultLanguage: 'es',
  supportedLanguages: ['es', 'en'],
  enableDebug: true,
  logLevel: 'debug',
  // Firebase config (opcional para desarrollo)
  firebase: {
    apiKey: 'YOUR_FIREBASE_API_KEY',
    authDomain: 'YOUR_FIREBASE_AUTH_DOMAIN',
    projectId: 'YOUR_FIREBASE_PROJECT_ID',
    storageBucket: 'YOUR_FIREBASE_STORAGE_BUCKET',
    messagingSenderId: 'YOUR_FIREBASE_MESSAGING_SENDER_ID',
    appId: 'YOUR_FIREBASE_APP_ID'
  }
};
```

### 2. Producción (SoluYaUI/src/environments/environment.prod.ts)

```typescript
export const environment = {
  production: true,
  apiUrl: 'https://api.soluya.com/api',
  signalRUrl: 'https://api.soluya.com/hubs',
  version: '1.0.0',
  defaultLanguage: 'es',
  supportedLanguages: ['es', 'en'],
  enableDebug: false,
  logLevel: 'error',
  firebase: {
    apiKey: 'YOUR_FIREBASE_API_KEY',
    authDomain: 'soluya.firebaseapp.com',
    projectId: 'soluya',
    storageBucket: 'soluya.appspot.com',
    messagingSenderId: 'YOUR_FIREBASE_MESSAGING_SENDER_ID',
    appId: 'YOUR_FIREBASE_APP_ID'
  }
};
```

### 3. Configuración de PWA (SoluYaUI/ngsw-config.json)

```json
{
  "assetGroups": [
    {
      "name": "app",
      "installMode": "prefetch",
      "resources": {
        "files": [
          "/favicon.ico",
          "/index.html",
          "/manifest.webmanifest"
        ]
      }
    },
    {
      "name": "assets",
      "installMode": "lazy",
      "updateMode": "prefetch",
      "resources": {
        "files": [
          "/assets/**",
          "/*.(svg|cur|jpg|jpeg|png|apng|webp|avif|gif|otf|ttf|woff|woff2)"
        ]
      }
    }
  ],
  "dataGroups": [
    {
      "name": "api-freshness",
      "urls": [
        "/api/**"
      ],
      "cacheConfig": {
        "strategy": "freshness",
        "maxSize": 100,
        "maxAge": "3d",
        "timeout": "10s"
      }
    }
  ]
}
```

## 📱 Mobile App Configuration

### 1. Configuración General (SoluYaApp/SoluYaApp.Mobile/Resources/Raw/config.json)

```json
{
  "Development": {
    "ApiUrl": "http://localhost:7202/api",
    "SignalRUrl": "http://localhost:7202/hubs",
    "WebViewUrl": "http://localhost:4200",
    "EnableDebug": true
  },
  "Production": {
    "ApiUrl": "https://api.soluya.com/api",
    "SignalRUrl": "https://api.soluya.com/hubs",
    "WebViewUrl": "https://soluya.com",
    "EnableDebug": false
  }
}
```

### 2. Android Permisos (SoluYaApp/SoluYaApp.Mobile/Platforms/Android/AndroidManifest.xml)

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
  <uses-permission android:name="android.permission.INTERNET" />
  <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
  <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
  <uses-permission android:name="android.permission.CAMERA" />
  <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
  <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
  <uses-permission android:name="android.permission.WAKE_LOCK" />
  <uses-permission android:name="android.permission.VIBRATE" />
  
  <application android:allowBackup="true" android:icon="@mipmap/appicon" android:roundIcon="@mipmap/appicon_round" android:supportsRtl="true">
    <activity android:name="microsoft.maui.essentials.fileProvider" android:exported="false" android:grantUriPermissions="true" android:theme="@android:style/Theme.Translucent.NoTitleBar">
      <meta-data android:name="android.support.FILE_PROVIDER_PATHS" android:resource="@xml/file_paths" />
    </activity>
  </application>
</manifest>
```

### 3. iOS Permisos (SoluYaApp/SoluYaApp.Mobile/Platforms/iOS/Info.plist)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>NSCameraUsageDescription</key>
  <string>Esta app necesita acceso a la cámara para tomar fotos de servicios</string>
  <key>NSLocationWhenInUseUsageDescription</key>
  <string>Esta app necesita acceso a la ubicación para encontrar técnicos cercanos</string>
  <key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
  <string>Esta app necesita acceso a la ubicación para encontrar técnicos cercanos</string>
  <key>NSPhotoLibraryUsageDescription</key>
  <string>Esta app necesita acceso a la galería para seleccionar fotos</string>
  <key>NSMicrophoneUsageDescription</key>
  <string>Esta app necesita acceso al micrófono para grabaciones de audio</string>
</dict>
</plist>
```

## 🔐 Configuración de Seguridad

### 1. Generar Clave JWT Segura

```bash
# Usando OpenSSL
openssl rand -base64 32

# Usando PowerShell
[System.Web.Security.Membership]::GeneratePassword(32, 10)

# Usando Node.js
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
```

### 2. Configuración de Firebase

1. Crear proyecto en [Firebase Console](https://console.firebase.google.com/)
2. Obtener configuración del proyecto
3. Actualizar `environment.prod.ts` con las credenciales
4. Configurar Firebase Cloud Messaging para notificaciones push

### 3. Configuración de SSL/TLS

```bash
# Generar certificado SSL con Let's Encrypt
sudo certbot --nginx -d soluya.com -d www.soluya.com

# Configurar renovación automática
sudo crontab -e
# Agregar: 0 12 * * * /usr/bin/certbot renew --quiet
```

## 🚀 Configuración de Deployment

### 1. Docker Compose (docker-compose.yml)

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

### 2. Nginx Configuration (nginx.conf)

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

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://localhost:7202/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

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

## 📋 Checklist de Configuración

### Antes de Ejecutar el Proyecto

- [ ] Configurar cadena de conexión de base de datos
- [ ] Generar y configurar clave JWT segura
- [ ] Configurar URLs de API en frontend
- [ ] Configurar Firebase (si se usa)
- [ ] Configurar permisos de plataforma móvil
- [ ] Verificar configuración de CORS
- [ ] Configurar variables de entorno de producción
- [ ] Verificar configuración de SSL/TLS
- [ ] Configurar logging y monitoreo
- [ ] Verificar configuración de rate limiting

### Antes de Compartir el Proyecto

- [ ] Reemplazar cadenas de conexión reales con placeholders
- [ ] Cambiar claves JWT con valores seguros
- [ ] Ocultar credenciales de Firebase
- [ ] Remover tokens de API y claves privadas
- [ ] Verificar que no haya información sensible en logs
- [ ] Actualizar documentación con instrucciones de configuración

---

**Nota**: Esta plantilla debe ser actualizada según las necesidades específicas del proyecto y las mejores prácticas de seguridad.
