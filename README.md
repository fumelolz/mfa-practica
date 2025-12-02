# Práctica MFA - Autenticación Multifactor con TOTP

Sistema de autenticación multifactor (MFA) utilizando códigos temporales TOTP con Google Authenticator.

## Objetivo

Implementar un sistema de autenticación de dos factores utilizando Node.js, Express y TOTP.

## Instalación

```bash
npm install
```

## Ejecución

Iniciar el servidor:

```bash
node server.js
```

El servidor estará disponible en `http://localhost:4000`

Luego abre el archivo `index.html` en tu navegador.

## Uso

1. Abre `index.html` en tu navegador
2. Haz clic en "Generar Código QR"
3. Escanea el código QR con Google Authenticator
4. Ingresa el código de 6 dígitos que muestra la app
5. Haz clic en "Validar Token"

## Endpoints

**GET /generate** - Genera un nuevo secreto TOTP y devuelve el código QR

**POST /validate** - Valida un token TOTP

## Notas

- El secreto se almacena en memoria y se pierde al reiniciar el servidor
- En producción, almacena el secreto en una base de datos
- Cada token es válido durante 30 segundos
