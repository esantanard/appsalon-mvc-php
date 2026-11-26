# AppSalon

Aplicación web para la gestión de citas de un salón de belleza, construida con **PHP puro bajo el patrón MVC** (sin framework), MySQL y un frontend con SCSS + JavaScript vanilla.

Permite a los clientes registrarse, confirmar su cuenta por email y reservar una cita eligiendo servicios, fecha y hora. Los administradores disponen de un panel para consultar las citas del día y administrar el catálogo de servicios.

---

## Características

- Registro de usuarios con confirmación por correo electrónico (token).
- Inicio y cierre de sesión con contraseñas hasheadas (`password_hash`).
- Recuperación de contraseña mediante enlace con token.
- Roles: usuario normal y administrador (`admin`).
- Asistente de reserva en 3 pasos: servicios → fecha/hora → resumen.
- Validación en cliente de fines de semana y horario de atención (10:00–18:00).
- Panel de administración con filtro de citas por fecha y total a pagar.
- CRUD de servicios.
- API JSON consumida con `fetch`.

## Stack

| Capa | Tecnología |
|---|---|
| Backend | PHP ≥ 7.4, `mysqli` |
| Dependencias | Composer (PSR-4), PHPMailer 6.9, phpdotenv 5.6 |
| Base de datos | MySQL / MariaDB |
| Frontend | SCSS, JavaScript vanilla, SweetAlert2 (CDN) |
| Build | Gulp 5, dart-sass, terser, sharp |

## Estructura del proyecto

```
.
├── public/              # Document root (index.php + assets compilados)
│   ├── index.php        # Front controller: registra las rutas
│   └── build/           # CSS, JS e imágenes generados por Gulp
├── controllers/         # Login, Cita, Admin, Servicio, API
├── models/              # ActiveRecord + Usuario, Cita, Servicio, CitaServicios
├── views/               # Vistas PHP (auth, cita, admin, servicios, templates)
├── classes/             # Email (PHPMailer)
├── includes/            # app.php, database.php, funciones.php, .env
├── src/                 # Fuentes SCSS / JS / imágenes
├── Router.php           # Enrutador (GET / POST)
├── gulpfile.js
└── composer.json
```

## Requisitos

- PHP 7.4 o superior con extensión `mysqli`
- MySQL o MariaDB
- Composer
- Node.js 18+ y npm
- Apache con `mod_rewrite` apuntando a `public/` (o `php -S` con router)

## Instalación

```bash
# 1. Dependencias
composer install
npm install

# 2. Variables de entorno
#    Crea includes/.env con el contenido de la sección "Variables de entorno"

# 3. Base de datos: crea la BD e importa el esquema de la sección "Modelo de datos"

# 4. Assets (modo desarrollo con watch)
npm run dev

# 5. Servidor
# Opción A: Apache con DocumentRoot en /public
# Opción B: servidor embebido
php -S localhost:8000 -t public
```

Para acceder al panel de administración, registra un usuario y actualiza su columna `admin` a `1` en la tabla `usuarios`.

### Configuración de Apache

`public/.htaccess`:

```apache
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^ index.php [QSA,L]
```

## Variables de entorno

El archivo `.env` se ubica en `includes/` y se carga con `Dotenv::createImmutable()`.

| Variable | Descripción |
|---|---|
| `DB_HOST` | Host de MySQL |
| `DB_USER` | Usuario de MySQL |
| `DB_PASS` | Contraseña de MySQL |
| `DB_NAME` | Nombre de la base de datos |
| `APP_URL` | URL base (usada en los enlaces de los emails) |
| `EMAIL_HOST` | Host SMTP |
| `EMAIL_PORT` | Puerto SMTP |
| `EMAIL_USER` | Usuario SMTP |
| `EMAIL_PASS` | Contraseña SMTP |
| `EMAIL_SENDER` | Dirección remitente de los correos |

Ejemplo de `includes/.env`:

```dotenv
APP_URL=http://localhost:8000

DB_HOST=localhost
DB_USER=root
DB_PASS=
DB_NAME=appsalon

EMAIL_HOST=sandbox.smtp.mailtrap.io
EMAIL_PORT=2525
EMAIL_USER=tu_usuario
EMAIL_PASS=tu_password
EMAIL_SENDER=cuentas@appsalon.com
```

## Rutas

| Método | Ruta | Acción |
|---|---|---|
| GET / POST | `/` | Login |
| GET | `/logout` | Cerrar sesión |
| GET / POST | `/olvide` | Solicitar recuperación |
| GET / POST | `/recuperar` | Nueva contraseña |
| GET / POST | `/crear-cuenta` | Registro |
| GET | `/confirmar-cuenta` | Confirmar cuenta por token |
| GET | `/mensaje` | Aviso de revisar email |
| GET | `/cita` | Reservar cita (requiere sesión) |
| GET | `/admin` | Panel de administración (requiere admin) |
| GET | `/servicios` | Listar servicios (admin) |
| GET / POST | `/servicios/crear` | Crear servicio |
| GET / POST | `/servicios/actualizar` | Editar servicio |
| POST | `/servicios/eliminar` | Eliminar servicio |
| GET | `/api/servicios` | Listar servicios (JSON) |
| POST | `/api/citas` | Crear cita (JSON) |
| POST | `/api/eliminar` | Eliminar cita |

## Modelo de datos

```sql
CREATE TABLE usuarios (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nombre VARCHAR(60) NOT NULL,
  apellido VARCHAR(60) NOT NULL,
  telefono VARCHAR(20) NOT NULL,
  email VARCHAR(100) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  admin TINYINT(1) NOT NULL DEFAULT 0,
  confirmado TINYINT(1) NOT NULL DEFAULT 0,
  token VARCHAR(32) NULL
);

CREATE TABLE servicios (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nombre VARCHAR(60) NOT NULL,
  precio DECIMAL(10,2) NOT NULL
);

CREATE TABLE citas (
  id INT AUTO_INCREMENT PRIMARY KEY,
  fecha DATE NOT NULL,
  hora TIME NOT NULL,
  usuarioId INT NOT NULL
);

CREATE TABLE citasservicios (
  id INT AUTO_INCREMENT PRIMARY KEY,
  citaId INT NOT NULL,
  servicioId INT NOT NULL
);
```

## API

**`GET /api/servicios`**

```json
[{ "id": "1", "nombre": "Corte de cabello", "precio": "25.00" }]
```

**`POST /api/citas`** (`multipart/form-data`)

```
fecha=2026-12-01
hora=10:30
usuarioId=1
servicios=1,3
```

## Scripts

| Comando | Descripción |
|---|---|
| `npm run dev` | Compila y observa SCSS, JS e imágenes |
| `npm run build` | *(no disponible: `exports.build` está comentado en `gulpfile.js`)* |

## Notas y limitaciones

Este proyecto es material de aprendizaje, no está listo para producción:

- `ActiveRecord::where()` y `find()` interpolan valores directamente en el SQL (riesgo de inyección); solo los `INSERT`/`UPDATE` usan `escape_string`.
- No hay tokens CSRF en los formularios.
- Los tokens se generan con `uniqid()`, no expiran y no se invalidan al reutilizarse.
- No se regenera el ID de sesión tras el login (riesgo de *session fixation*).
- `AdminCita` declara `$table` en lugar de `$tabla` (inofensivo porque solo usa `SqlPlano`).
- La ruta `/404` a la que redirige `AdminController` no existe.
- El `Router` solo soporta GET y POST.

## Créditos

- Autor del proyecto: **Eduardo Santana** (`composer.json`).
- Basado en el curso *Desarrollo Web Completo* de **Juan de la Torre** ([@codigoconjuan](https://github.com/codigoconjuan)).

## Licencia

Sin licencia definida. Añade una (por ejemplo MIT) si vas a publicar el repositorio.
