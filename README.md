# 🚀 Sistema de Gestión de Productos

Proyecto Final desarrollado con Java, Spring Boot y MySQL.

## 📖 Descripción

Aplicación web para la gestión de productos desarrollada utilizando Spring Boot, Spring Data JPA y MySQL.

El sistema permite administrar productos mediante operaciones CRUD completas, almacenando la información de forma persistente en una base de datos MySQL.

Además incluye una interfaz web desarrollada con HTML, CSS y JavaScript que consume la API REST mediante Fetch.

---

## 🛠 Tecnologías Utilizadas

- Java
- Spring Boot
- Spring Data JPA
- Hibernate
- MySQL
- Maven
- HTML
- CSS
- JavaScript
- REST API

---

## 🏗 Arquitectura

```text
Controller
    ↓
Service
    ↓
Repository
    ↓
MySQL Database
```

---

## 📂 Estructura del Proyecto

```text
src/main/java/com/techlab/gestion_productos

├── controller
│   └── ProductoController
│
├── service
│   └── ProductoService
│
├── repository
│   └── ProductoRepository
│
├── model
│   └── Producto
│
└── GestionProductosApplication
```

---

## 📌 Funcionalidades

### Productos

✅ Obtener todos los productos

✅ Obtener producto por ID

✅ Crear productos

✅ Actualizar productos

✅ Eliminar productos

### Base de Datos

✅ Persistencia con MySQL

✅ Creación automática de tablas mediante Hibernate

### API REST

✅ GET

✅ POST

✅ PUT

✅ DELETE

### Frontend

✅ Formulario de carga de productos

✅ Listado dinámico

✅ Consumo de API mediante Fetch

---

## 🔗 Endpoints

### Obtener todos los productos

```http
GET /api/productos
```

### Obtener producto por ID

```http
GET /api/productos/{id}
```

### Crear producto

```http
POST /api/productos
```

### Actualizar producto

```http
PUT /api/productos/{id}
```

### Eliminar producto

```http
DELETE /api/productos/{id}
```

---

## 🗄 Base de Datos

```sql
CREATE DATABASE gestion_productos;
```

Tabla generada automáticamente:

```sql
productos
```

---

## ▶ Ejecución

1. Configurar MySQL.
2. Crear la base de datos.
3. Configurar application.properties.
4. Ejecutar:

```text
GestionProductosApplication
```

5. Acceder a:

```text
http://localhost:8080
```

---

## 📚 Conceptos Aplicados

- Programación Orientada a Objetos
- Spring Boot
- Spring Data JPA
- Hibernate
- MySQL
- API REST
- Arquitectura en capas
- Inyección de Dependencias
- Persistencia de Datos

---

## 👨‍💻 Autor

Leandro Herrera

Proyecto desarrollado como Trabajo Final Integrador.
