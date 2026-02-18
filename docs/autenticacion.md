Aquí tienes el contenido para el archivo `docs/autenticacion.md`, con el flujo completo de login, token y rutas protegidas explicado de forma clara y celebratoria:

---

# 🔐 Autenticación con JWT — Mi Tienda

Este documento describe el flujo de autenticación en **Mi Tienda**, basado en **JSON Web Tokens (JWT)**. El objetivo es garantizar seguridad, modularidad y escalabilidad en el acceso a rutas protegidas.

---

## 🧩 Flujo de autenticación

### 1. **Registro (Signup)**
- El usuario envía sus datos (nombre, email, contraseña) al endpoint `/api/auth/signup`.
- El backend valida la información y guarda el usuario en la base de datos.
- La contraseña se encripta con **bcrypt** antes de almacenarse.

### 2. **Login**
- El usuario envía credenciales al endpoint `/api/auth/login`.
- El backend valida las credenciales contra la base de datos.
- Si son correctas, genera un **token JWT** firmado con una clave secreta.
- El token incluye información como:
  ```json
  {
    "id": "123",
    "email": "usuario@mitienda.com",
    "role": "cliente",
    "exp": 1700000000
  }
  ```

### 3. **Entrega del token**
- El backend responde al frontend con el token JWT.
- El frontend lo guarda en **localStorage** o **cookies seguras**.

### 4. **Acceso a rutas protegidas**
- Cada vez que el usuario accede a una ruta protegida (ejemplo: `/api/cart`, `/api/orders`), el frontend envía el token en el **header Authorization**:
  ```
  Authorization: Bearer <token>
  ```

### 5. **Validación en backend**
- El middleware del backend intercepta la petición.
- Verifica la firma y validez del token.
- Si el token es válido, permite el acceso a la ruta.
- Si no, responde con un error `401 Unauthorized`.

### 6. **Roles y permisos**
- El token puede incluir un campo `role` (ejemplo: `admin`, `cliente`).
- El backend valida que el rol tenga permisos para acceder a la ruta solicitada.
- Ejemplo: solo `admin` puede acceder a `/api/admin/products`.

---

## 📂 Ejemplo de middleware en Express

```ts
import jwt from 'jsonwebtoken';

export const verificarToken = (req, res, next) => {
  const authHeader = req.headers['authorization'];
  const token = authHeader && authHeader.split(' ')[1];

  if (!token) return res.status(401).json({ mensaje: 'Token requerido' });

  jwt.verify(token, process.env.JWT_SECRET, (err, usuario) => {
    if (err) return res.status(403).json({ mensaje: 'Token inválido' });
    req.usuario = usuario;
    next();
  });
};
```

---

## 🎯 Beneficios de este flujo

- **Seguridad:** contraseñas encriptadas y tokens firmados.
- **Escalabilidad:** fácil integración con microservicios.
- **Flexibilidad:** roles y permisos personalizables.
- **Experiencia de usuario:** login persistente sin necesidad de reautenticación constante.

---

¿Quieres que prepare también un **diagrama visual del flujo de autenticación JWT** (login → token → rutas protegidas → validación en backend) para complementar este documento?
