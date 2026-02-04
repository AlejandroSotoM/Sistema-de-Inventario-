# 📦 Sistema de Inventario Simple – API REST

API REST desarrollada con **Spring Boot 3 y Java 17** para la gestión de inventario de productos.  
Permite administrar productos, controlar stock, generar alertas automáticas de reabastecimiento y aplicar reglas de negocio reales.

---

## 🚀 Tecnologías Utilizadas

- Java 17+
- Spring Boot 3.x
- Spring Web
- Spring Data JPA
- Bean Validation
- H2 (desarrollo)
- Lombok
- Maven

---

## 📁 Estructura del Proyecto

```text
src/main/java/com/inventario/
├── controller/
│   └── ProductController.java
├── exception/
│   ├── DuplicateSkuException.java
│   ├── InsufficientStockException.java
│   ├── ProductNotFoundException.java
│   └── GlobalExceptionHandler.java
├── model/
│   └── Product.java
├── repository/
│   └── ProductRepository.java
├── service/
│   ├── ProductService.java
│   └── impl/
│       └── ProductServiceImpl.java
└── InventarioApplication.java
```
# ⚙️ Funcionalidades Principales
## 🧩 Gestión de Productos

- Crear productos con validaciones completas
- Listar productos ordenados por última actualización
- Buscar producto por ID o SKU
- Actualizar datos (sin permitir modificar SKU ni stock directamente)
- Eliminar productos

## 📦 Gestión de Stock

- Entrada de stock
- Salida de stock con validación de stock suficiente
- Actualización automática de fecha de modificación

## 🚨 Alertas de Stock Bajo

- Identificación automática de productos con stock inferior al mínimo
- Cálculo de déficit
- Ordenamiento por mayor urgencia

## 🔍 Búsquedas y Filtros

- Búsqueda por nombre (case-insensitive)
- Filtro por rango de precios

👨‍💻 Autor
Alejandro Soto
Proyecto desarrollado con fines de aprendizaje y práctica de Spring Boot y arquitectura REST.
