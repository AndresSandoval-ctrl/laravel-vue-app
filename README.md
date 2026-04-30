# Laravel Vue App

Este proyecto es una aplicación web full-stack que combina Laravel (backend en PHP) con Vue.js (frontend en JavaScript). Está diseñado para ser fácil de clonar, configurar y ejecutar, especialmente utilizando Docker para simplificar el entorno de desarrollo.

## Descripción

La aplicación utiliza Laravel como framework backend para manejar la lógica del servidor, rutas, autenticación y base de datos. El frontend está construido con Vue.js, un framework progresivo de JavaScript para interfaces de usuario. Se integra con Vite para un desarrollo rápido y Tailwind CSS para estilos utilitarios. La base de datos es MySQL.

## Prerrequisitos

Antes de comenzar, asegúrate de tener instalados los siguientes programas en tu sistema:

- **Docker y Docker Compose**: Para ejecutar la aplicación en contenedores. Descárgalos desde [docker.com](https://www.docker.com/).
- **Git**: Para clonar el repositorio. Disponible en [git-scm.com](https://git-scm.com/).

Si prefieres ejecutar sin Docker, necesitarás:
- **PHP 8.3 o superior**: Para Laravel.
- **Composer**: Gestor de dependencias para PHP.
- **Node.js y npm**: Para Vue.js y dependencias de frontend.
- **MySQL**: Para la base de datos.

## Clonando el Repositorio

Clona el repositorio desde GitHub usando el siguiente comando:

```bash
git clone https://github.com/AndresSandoval-ctrl/laravel-vue-app.git
cd laravel-vue-app
```

## Instalación

### Dependencias

El proyecto utiliza las siguientes bibliotecas y herramientas principales:

#### Backend (PHP/Laravel)
- **Laravel Framework (^13.0)**: Framework PHP para desarrollo web. Proporciona una sintaxis elegante, enrutamiento simple, ORM Eloquent para bases de datos, y herramientas para sesiones, caché y colas. Se utiliza por su robustez y facilidad para construir aplicaciones escalables.
- **Laravel Tinker (^3.0)**: Herramienta de línea de comandos para interactuar con la aplicación Laravel en tiempo real.
- **Dependencias de desarrollo**:
  - **FakerPHP/Faker (^1.23)**: Genera datos falsos para pruebas y seeding de base de datos.
  - **Laravel Pail (^1.2.5)**: Mejora la experiencia de logging en desarrollo.
  - **Laravel Pao (^1.0.6)**: Herramienta para optimización de paquetes.
  - **Laravel Pint (^1.27)**: Formateador de código PHP.
  - **Laravel Sail (^1.58)**: Proporciona un entorno Docker ligero para desarrollo Laravel.
  - **Mockery (^1.6)**: Biblioteca para mocking en pruebas.
  - **Nunomaduro/Collision (^8.6)**: Mejora los errores de línea de comandos.
  - **PHPUnit (^12.5.12)**: Framework para pruebas unitarias.

#### Frontend (JavaScript/Vue)
- **Vue.js (^3.5.33)**: Framework progresivo para construir interfaces de usuario. Se utiliza por su reactividad, componentes reutilizables y facilidad de integración con Laravel.
- **Dependencias de desarrollo**:
  - **@vitejs/plugin-vue (^6.0.6)**: Plugin para integrar Vue con Vite.
  - **Laravel Vite Plugin (^3.0.0)**: Plugin específico para Laravel que facilita la integración con Vite.
  - **Vite (^8.0.0)**: Herramienta de construcción rápida para desarrollo moderno. Se utiliza por su velocidad en hot module replacement (HMR) y builds optimizados.
  - **Tailwind CSS (^4.0.0)** y **@tailwindcss/vite (^4.0.0)**: Framework CSS utilitario para estilos rápidos y consistentes. Se utiliza para un diseño responsive sin escribir CSS personalizado.
  - **Concurrently (^9.0.1)**: Ejecuta múltiples comandos en paralelo, útil para desarrollo simultáneo de backend y frontend.

#### Base de Datos
- **MySQL 8.0**: Sistema de gestión de bases de datos relacional. Se utiliza por su compatibilidad con Laravel y rendimiento.

### Instalación con Docker (Recomendado)

1. Asegúrate de que Docker y Docker Compose estén instalados y ejecutándose.

2. Desde la raíz del proyecto, ejecuta:

   ```bash
   docker compose up --build
   ```

   Esto construirá las imágenes y iniciará los contenedores.

> Nota: este proyecto monta tu código local en el contenedor. Si ves un error como `Failed opening required '/var/www/vendor/autoload.php'`, significa que el contenedor no encuentra las dependencias PHP porque el volumen sobrescribe la carpeta `vendor` de la imagen.
> En ese caso, ejecuta primero:
>
> ```bash
> composer install
> npm install
> ```
>
> y luego vuelve a iniciar Docker.

### Instalación Local (Sin Docker)

1. Instala las dependencias de PHP:

   ```bash
   composer install
   ```

2. Instala las dependencias de Node.js:

   ```bash
   npm install
   ```

3. Configura el archivo de entorno:

   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. Configura la base de datos MySQL localmente y actualiza las variables en `.env`.

5. Ejecuta las migraciones:

   ```bash
   php artisan migrate
   ```

## Configuración de Docker

El proyecto incluye un `docker-compose.yml` que define dos servicios:

- **app**: Contenedor de la aplicación Laravel/Vue. Construido desde `docker/Dockerfile`. Expone los puertos:
  - **8001**: Puerto para el servidor Laravel (php artisan serve).
  - **5173**: Puerto para el servidor de desarrollo Vite (npm run dev).

- **db**: Contenedor MySQL 8.0. Expone el puerto:
  - **3320**: Mapeado al puerto interno 3306 de MySQL.

Los volúmenes están configurados para persistir datos de la base de datos y montar el código fuente para desarrollo en vivo.

### Conexión a la Base de Datos con Navicat

Para gestionar la base de datos visualmente, puedes usar Navicat. Una vez que los contenedores estén ejecutándose (`docker compose up`), configura la conexión en Navicat con los siguientes parámetros:

- **Tipo de conexión**: MySQL
- **Host**: 127.0.0.1
- **Puerto**: 3320
- **Nombre de usuario**: laravel
- **Contraseña**: root
- **Base de datos**: laravel

> Nota: para conectarte con Navicat, utiliza siempre conexión **TCP/IP** y host `127.0.0.1`.
> El puerto debe ser `3320` y la base de datos `laravel`.
> Algunos clientes usan socket cuando se ingresa `localhost`, así que es recomendable usar `127.0.0.1` para acceder al MySQL del contenedor.

Esto te permitirá explorar tablas, ejecutar consultas y gestionar datos directamente desde Navicat.

## Iniciando el Proyecto

### Con Docker

```bash
docker compose up
```

Accede a la aplicación en:
- Frontend/Vite: http://localhost:5173
- Backend API: http://localhost:8001

### Localmente

1. Inicia el servidor backend:

   ```bash
   php artisan serve
   ```

2. En otra terminal, inicia el servidor de desarrollo frontend:

   ```bash
   npm run dev
   ```

Accede a:
- Frontend: http://localhost:5173
- Backend: http://localhost:8000 (por defecto de artisan serve)

### Scripts Útiles

- **composer run setup**: Instala dependencias, genera clave, migra base de datos y construye assets.
- **composer run dev**: Ejecuta servidor Laravel, colas, logs y Vite en paralelo.

## Uso

Una vez iniciado, puedes:
- Desarrollar componentes Vue en `resources/js/components/`.
- Crear rutas API en `routes/api.php`.
- Gestionar modelos y migraciones en `app/Models/` y `database/migrations/`.

## Contribuyendo

Si deseas contribuir:
1. Haz un fork del repositorio.
2. Crea una rama para tu feature: `git checkout -b feature/nueva-funcionalidad`.
3. Realiza tus cambios y haz commit: `git commit -m 'Agrega nueva funcionalidad'`.
4. Haz push a la rama: `git push origin feature/nueva-funcionalidad`.
5. Abre un Pull Request.

## Licencia

Este proyecto está bajo la licencia MIT.
