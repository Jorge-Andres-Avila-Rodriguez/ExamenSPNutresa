# 💥 Examen 1 – Spring Boot + React: **Universo Cómic**

## 🎯 Objetivo

Construir una **API REST con Spring Boot (Maven)** organizada en **4 capas** (modelo, repositorio, servicio y controlador) con **dos entidades relacionadas uno a muchos (1:N)** sobre una temática de **cómics**, y consumirla desde un **front-end hecho en React**.

---

## 📦 Lo que recibes

Este repositorio ya trae el proyecto base **vacío**, listo para que escribas tu código:

```
examen1springbootnutresa/
├── pom.xml                         ← dependencias ya configuradas (Web, JPA, Validation, H2)
├── mvnw / mvnw.cmd                 ← Maven Wrapper (no necesitas instalar Maven)
├── README.md                       ← este enunciado
└── src/
    ├── main/
    │   ├── java/com/nutresa/comics/
    │   │   ├── ComicsApplication.java   ← clase principal (NO modificar)
    │   │   ├── model/                   ← 🟡 TODO: tus 2 entidades
    │   │   ├── repository/              ← 🟡 TODO: tus 2 repositorios
    │   │   ├── service/                 ← 🟡 TODO: tus 2 servicios
    │   │   └── controller/              ← 🟡 TODO: tus 2 controladores
    │   └── resources/
    │       └── application.properties   ← configuración de H2 ya lista
    └── test/java/com/nutresa/comics/
        └── ComicsApplicationTests.java
```

> Cada carpeta tiene un `package-info.java` que explica qué va en esa capa. **No crees clases fuera de estas 4 carpetas** (salvo una clase de configuración de CORS, si la necesitas).

**Requisitos:** Java 17+, Maven 3.9+ (o el que trae tu IDE), Node.js 18+.

---

## 🦸 Temática: elige UNA pareja de entidades

| # | Entidad UNO (padre) | Entidad MUCHOS (hija) | Relación |
|---|---------------------|-----------------------|----------|
| 1 | `Editorial`         | `Comic`               | Una editorial publica muchos cómics |
| 2 | `Universo`          | `Superheroe`          | Un universo tiene muchos superhéroes |
| 3 | `Superheroe`        | `Poder`               | Un superhéroe tiene muchos poderes |
| 4 | `Serie`             | `Numero` (issue)      | Una serie tiene muchos números publicados |
| 5 | `Equipo`            | `Integrante`          | Un equipo (Liga, Vengadores…) tiene muchos integrantes |
| 6 | `Villano`           | `Crimen`              | Un villano comete muchos crímenes |
| 7 | `Autor`             | `Historieta`          | Un autor escribe muchas historietas |

> Si quieres proponer otra pareja con temática de cómic, pídele aprobación al docente **antes** de empezar.

### Ejemplo de atributos (pareja 1 – solo como guía, no la copies tal cual)

| Editorial | Comic |
|-----------|-------|
| `id` (Long) | `id` (Long) |
| `nombre` (String) | `titulo` (String) |
| `paisOrigen` (String) | `numeroEdicion` (Integer) |
| `anioFundacion` (Integer) | `fechaPublicacion` (LocalDate) |
| `sitioWeb` (String) | `precio` (Double) |
| `activa` (Boolean) | `esPrimeraEdicion` (Boolean) |
| `List<Comic> comics` → `@OneToMany` | `Editorial editorial` → `@ManyToOne` |

---

## ✅ Requisitos del back-end

### 1. Capa **modelo** (`model/`)
- Dos clases anotadas con `@Entity`.
- Cada entidad tiene **`id`** (`@Id` + `@GeneratedValue`) **y 5 atributos propios** (el `id` y el campo de la relación **no** cuentan dentro de los 5).
- Usa **al menos 3 tipos de dato distintos** por entidad (ej.: `String`, `Integer`/`Double`, `LocalDate`, `Boolean`).
- Relación **1:N**:
  - Lado UNO: `@OneToMany(mappedBy = "...")`
  - Lado MUCHOS: `@ManyToOne` + `@JoinColumn(name = "..._id")`
- Evita la recursión infinita al serializar JSON (pista: `@JsonIgnore`, o `@JsonManagedReference` / `@JsonBackReference`).
- Al menos **2 validaciones** por entidad (`@NotBlank`, `@Size`, `@Positive`, `@PastOrPresent`, …).
- Constructor vacío, getters y setters.

### 2. Capa **repositorio** (`repository/`)
- Una interfaz por entidad que extienda `JpaRepository<Entidad, Long>`.

### 3. Capa **servicio** (`service/`)
- Una clase `@Service` por entidad que use su repositorio (inyección por constructor).
- Métodos mínimos: `listar()`, `buscarPorId(id)`, `crear(entidad)`, `actualizar(id, entidad)`, `eliminar(id)`.
- Si el registro no existe, lanzar una excepción o devolver un `Optional` vacío (el controlador debe responder **404**).

### 4. Capa **controlador** (`controller/`)
- Un `@RestController` por entidad, bajo la ruta `/api/...`.
- El controlador **solo** usa el servicio, **nunca** el repositorio directamente.
- Usa `@Valid` en los `@RequestBody`.
- Habilita **CORS** para `http://localhost:5173` (`@CrossOrigin`).

### Endpoints mínimos (ejemplo con la pareja 1)

| Método | Ruta | Descripción | Código esperado |
|--------|------|-------------|-----------------|
| GET    | `/api/editoriales`       | Listar todas         | 200 |
| GET    | `/api/editoriales/{id}`  | Buscar por id        | 200 / 404 |
| POST   | `/api/editoriales`       | Crear                | 201 |
| PUT    | `/api/editoriales/{id}`  | Actualizar           | 200 / 404 |
| DELETE | `/api/editoriales/{id}`  | Eliminar             | 204 / 404 |
| GET    | `/api/comics`            | Listar todos         | 200 |
| GET    | `/api/comics/{id}`       | Buscar por id        | 200 / 404 |
| POST   | `/api/comics`            | Crear (con su editorial) | 201 |
| PUT    | `/api/comics/{id}`       | Actualizar           | 200 / 404 |
| DELETE | `/api/comics/{id}`       | Eliminar             | 204 / 404 |

Ejemplo de JSON para crear un hijo asociado a su padre:

```json
POST /api/comics
{
  "titulo": "Batman: Year One",
  "numeroEdicion": 404,
  "fechaPublicacion": "1987-02-01",
  "precio": 12.99,
  "esPrimeraEdicion": true,
  "editorial": { "id": 1 }
}
```

---

## ✅ Requisitos del front-end (React)

Crea el front dentro de una carpeta **`frontend/`** en la raíz de este repositorio:

```bash
npm create vite@latest frontend -- --template react
cd frontend
npm install
npm run dev          # http://localhost:5173
```

El front debe:
1. Tener una vista/sección por cada entidad.
2. **Listar** los registros en una tabla.
3. **Crear** y **editar** con un formulario (los 5 atributos).
4. **Eliminar** con un botón (con confirmación).
5. En el formulario de la entidad **hija**, usar un `<select>` que cargue los registros de la entidad **padre** desde la API para asignar la relación.
6. Consumir la API con `fetch` o `axios` (URL base: `http://localhost:8080/api`).
7. Mostrar en la tabla de la entidad hija el nombre del padre al que pertenece.

---

## ▶️ Cómo ejecutar

**Back-end**
```bash
./mvnw spring-boot:run        # Linux / Mac / Git Bash
mvnw.cmd spring-boot:run      # Windows (CMD / PowerShell)
```
> No necesitas tener Maven instalado: el *Maven Wrapper* (`mvnw`) lo descarga solo. También puedes ejecutar `ComicsApplication` desde tu IDE.
- API: `http://localhost:8080/api/...`
- Consola H2: `http://localhost:8080/h2-console` (JDBC URL: `jdbc:h2:mem:comicsdb`, usuario `sa`, sin contraseña)

**Front-end**
```bash
cd frontend
npm run dev
```

---

## 📊 Rúbrica de evaluación

| Criterio | Peso |
|----------|------|
| **Modelo**: 2 entidades, 5 atributos c/u, tipos variados, validaciones | 15 % |
| **Relación 1:N** correctamente mapeada y sin recursión en el JSON | 15 % |
| **Repositorio** y **Servicio** bien separados (inyección por constructor) | 15 % |
| **Controlador**: CRUD completo, rutas REST, códigos HTTP correctos | 20 % |
| **Front React**: listar, crear, editar y eliminar ambas entidades | 20 % |
| **Front React**: `<select>` del padre en el formulario del hijo | 5 % |
| Buenas prácticas: nombres claros, código ordenado, commits frecuentes | 5 % |
| Evidencias y sustentación | 5 % |
| **Total** | **100 %** |

### Penalizaciones
- ❌ El proyecto no compila / no arranca: **máximo 2.0**.
- ❌ El controlador usa el repositorio directamente: **-0.5**.
- ❌ Código copiado entre compañeros: **0.0 para ambos**.

---

## 📤 Entrega

1. Haz **fork** (o clona) este repositorio y trabaja en tu propia copia.
2. Haz **commits frecuentes** con mensajes descriptivos (mínimo 5 commits).
3. Agrega una carpeta `evidencias/` con capturas de:
   - Las pruebas de los endpoints (Postman, Thunder Client o similar).
   - El front funcionando (listado, creación, edición y eliminación).
4. Completa la sección **Datos del estudiante** al final de este README.
5. Envía el **link de tu repositorio** al docente antes de la fecha límite.

---

## 💡 Pistas

- Si al listar el padre obtienes un JSON infinito o un `StackOverflowError`, revisa las anotaciones de Jackson en la relación.
- Si el front muestra un error de **CORS** en la consola del navegador, revisa `@CrossOrigin` en tus controladores.
- `ResponseEntity` te permite controlar el código HTTP de respuesta (`ResponseEntity.notFound().build()`, `ResponseEntity.status(HttpStatus.CREATED).body(...)`).
- La base de datos H2 es **en memoria**: los datos se borran cada vez que reinicias la aplicación.

---

## 🧑‍🎓 Datos del estudiante

- **Nombre:**
- **Pareja de entidades elegida:**
- **Link del repositorio:**
