

## 🛍️ Mi Tienda — E-commerce moderno con React + Node

**Mi Tienda** es una aplicación web de comercio electrónico construida con tecnologías modernas de frontend y backend. Permite explorar productos, agregarlos al carrito, autenticarse con JWT y gestionar pedidos desde un panel administrativo.

---

### 🚀 Tecnologías utilizadas

#### Frontend
- [React 18](https://react.dev/)
- [Vite](https://vitejs.dev/)
- [TypeScript](https://www.typescriptlang.org/)
- [TailwindCSS](https://tailwindcss.com/) o Material UI
- [React Router v6](https://reactrouter.com/)
- Zustand [(zustand-demo.pmnd.rs in Bing)](https://www.bing.com/search?q="https%3A%2F%2Fzustand-demo.pmnd.rs%2F") o Redux Toolkit

#### Backend
- [Node.js](https://nodejs.org/)
- [Express](https://expressjs.com/) o [NestJS](https://nestjs.com/)
- [JWT](https://jwt.io/) para autenticación
- [Prisma](https://www.prisma.io/) + PostgreSQL o MongoDB

#### Infraestructura
- [Docker](https://www.docker.com/)
- [CI/CD con GitHub Actions](https://docs.github.com/en/actions)
- [Swagger](https://swagger.io/) para documentación de API

---

### 📁 Estructura del proyecto

```
mi-tienda/
├── frontend/
│   └── src/components, pages, router, store, services
├── backend/
│   └── src/controllers, routes, models, middleware
├── docker/
├── docs/
└── README.md
```
mi-tienda/
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── layouts/
│   │   ├── pages/
│   │   ├── router/
│   │   ├── services/
│   │   ├── store/
│   │   └── utils/
│   ├── index.html
│   ├── vite.config.ts
│   └── tsconfig.json
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/
│   │   └── utils/
│   ├── package.json
│   └── tsconfig.json
│
├── docker/
│   ├── docker-compose.yml
│   └── Dockerfile
│
├── docs/
│   ├── arquitectura.md
│   └── autenticacion.md
│
└── README.md
---

### 🧪 Scripts de desarrollo

#### Frontend
```bash
cd frontend
npm install
npm run dev
```

#### Backend
```bash
cd backend
npm install
npm run dev
```

#### Docker (opcional)
```bash
docker-compose up --build
```

---

### 🔐 Autenticación

- Registro y login con JWT
- Rutas protegidas para usuarios y administradores
- Middleware de validación en backend

---

### 📦 Funcionalidades

- Catálogo visual de productos
- Carrito de compras con total dinámico
- Panel de administración
- Rutas protegidas con JWT
- API RESTful con validaciones

---

### 📚 Documentación

- API documentada con Swagger
- Diagramas de arquitectura y flujo de autenticación
- Checklists de despliegue y troubleshooting

---

¿Quieres que te genere también el contenido para el archivo `docs/arquitectura.md` con explicación celebratoria del diagrama?
