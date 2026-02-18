Aquí tienes el contenido para el archivo `docs/troubleshooting.md`, junto con un script automático para validar el entorno del proyecto:

---

# 🛠️ Troubleshooting y Validación de Entorno — Mi Tienda

Este documento contiene un script automático para verificar que el entorno de desarrollo esté correctamente configurado, tanto en frontend como en backend. También incluye recomendaciones para resolver errores comunes.

---

## ✅ Script de validación: `check-env.bat` (Windows)

```bat
@echo off
echo Validando entorno de Mi Tienda...

REM Verificar Node.js
node -v >nul 2>&1
IF ERRORLEVEL 1 (
    echo ❌ Node.js no está instalado.
) ELSE (
    echo ✅ Node.js está instalado: %node_version%
)

REM Verificar npm
npm -v >nul 2>&1
IF ERRORLEVEL 1 (
    echo ❌ npm no está instalado.
) ELSE (
    echo ✅ npm está instalado.
)

REM Verificar Docker
docker -v >nul 2>&1
IF ERRORLEVEL 1 (
    echo ❌ Docker no está instalado o no está en PATH.
) ELSE (
    echo ✅ Docker está disponible.
)

REM Verificar archivos clave
IF EXIST "frontend\vite.config.ts" (
    echo ✅ Vite configurado en frontend.
) ELSE (
    echo ⚠️ Falta vite.config.ts en frontend.
)

IF EXIST "backend\src\routes\auth.routes.ts" (
    echo ✅ Rutas de autenticación presentes en backend.
) ELSE (
    echo ⚠️ Falta auth.routes.ts en backend.
)

echo Validación completa.
pause
```

---

## 🧪 Alternativa para Linux/macOS: `make validate`

```makefile
validate:
	@echo "🔍 Validando entorno de Mi Tienda..."
	@which node || echo "❌ Node.js no está instalado"
	@which npm || echo "❌ npm no está instalado"
	@which docker || echo "❌ Docker no está instalado"
	@test -f frontend/vite.config.ts && echo "✅ Vite configurado" || echo "⚠️ Falta vite.config.ts"
	@test -f backend/src/routes/auth.routes.ts && echo "✅ Rutas de autenticación presentes" || echo "⚠️ Falta auth.routes.ts"
	@echo "✅ Validación completa"
```

---

## 🧯 Errores comunes y soluciones

| Error                          | Causa probable                     | Solución                                      |
| ------------------------------ | ---------------------------------- | --------------------------------------------- |
| `Cannot find module 'express'` | Falta instalación en backend       | Ejecuta `npm install` en `backend/`           |
| `vite: command not found`      | Vite no está instalado globalmente | Ejecuta `npm install vite` o usa script local |
| `JWT_SECRET is undefined`      | Falta variable en `.env`           | Agrega `JWT_SECRET=tu_clave` en `.env`        |
| `ECONNREFUSED` al conectar DB  | DB no está corriendo               | Verifica Docker o conexión local              |
| `401 Unauthorized`             | Token inválido o ausente           | Revisa headers y login en frontend            |

---

¿Quieres que te prepare también un script `make dev` para levantar frontend, backend y base de datos en paralelo con Docker o nodemon?
