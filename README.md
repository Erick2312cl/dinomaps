# DinoMaps

**Mapa urbano colaborativo de Neuquén capital.** Plataforma web donde los vecinos
descubren lugares, dejan reseñas, votan las de otros y reportan el estado del
tránsito en tiempo real.

Trabajo final de *Programación Web Dinámica* — Universidad Nacional del Comahue.

<p align="center">
  <img src="docs/capturas/escritorio.png" alt="Vista de escritorio con el mapa de Neuquén y el listado de lugares" width="850">
</p>

<p align="center">
  <img src="docs/capturas/movil.png" alt="Vista móvil con los filtros por categoría y el mapa" width="260">
</p>

## Funcionalidades

- **Mapa interactivo** con marcadores por categoría (farmacias, museos, hoteles,
  cajeros, turismo, restaurantes, bancos, transporte) sobre Leaflet.
- **Búsqueda y filtros** que combinan texto libre, categoría y tránsito.
- **Fichas de lugar** con dirección, galería de imágenes, reseñas y puntuación.
- **Reseñas y votos** con reglas de negocio: una reseña por usuario y lugar,
  sin autovoto, y recompensa en puntos al llegar a dos votos útiles.
- **Reportes de tránsito** colaborativos que expiran a las 36 horas y se limpian
  por un proceso programado.
- **Registro y sesión** con roles diferenciados; el administrador gestiona el
  catálogo (alta, edición y archivado sin perder las reseñas).
- **Presencia en el mapa**: muestra qué usuarios están conectados.
- **Tienda y colección** para canjear los puntos acumulados.
- **Modo accesible y modo oscuro**, con contraste ajustado.

## Stack

| Capa | Tecnología |
|---|---|
| Backend | PHP 8.3 · Laravel 11 |
| Base de datos | MariaDB (Docker) · SQLite (desarrollo local) |
| Frontend | Blade · JavaScript ES modules · CSS propio con media queries |
| Mapas | Leaflet · OpenStreetMap · EOX |
| Entorno | Docker Compose (app + base + scheduler) |
| Tests | PHPUnit — 6 tests de feature sobre las reglas de negocio |

La interfaz es responsive sin frameworks de CSS: la adaptación a móvil se resuelve
con media queries y grillas propias en `public/css`.

## Puesta en marcha

### Docker (recomendado)

Con Docker Desktop abierto, ejecutá desde la raíz del proyecto.

```sh
docker compose up --build -d
docker compose exec app php artisan migrate --seed
```

Abrí http://127.0.0.1:8000. Los contenedores incluyen la aplicación, una base
MariaDB propia y el servicio `scheduler`, que ejecuta la limpieza de avisos
vencidos: los reportes dejan de mostrarse a las 36 horas y el siguiente ciclo
los borra.

Si ya tenés los contenedores arriba y descargaste cambios:

```sh
docker compose up -d
docker compose exec app php artisan db:seed
```

### Local con SQLite en Windows

Con PHP 8.4 y Composer disponibles, ejecutá desde PowerShell.

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
composer install
if (-not (Test-Path database/database.sqlite)) { New-Item -ItemType File database/database.sqlite }
```

En una instalación nueva, generá la clave con `php artisan key:generate`. En una
instalación existente, conservá la clave del archivo `.env`.

```powershell
php artisan migrate --seed
php artisan serve
```

PHP necesita las extensiones `mbstring` y `pdo_sqlite`. La ruta `/up` comprueba
que Laravel arranca. El mapa necesita conexión para cargar Leaflet y las teselas.

### Variables de entorno

| Variable | Para qué |
|---|---|
| `APP_KEY` | Clave de cifrado de Laravel. Se genera una vez por entorno. |
| `DB_*` | Conexión a MariaDB en Docker. |
| `GEOAPIFY_API_KEY` | Cálculo de recorridos internos. Opcional: las fichas ofrecen direcciones externas aunque falte. |
| `DINOMAPS_PORT` | Puerto del host (8000 por defecto). |

Las claves viven solo en `.env`, que no se versiona.

## Compartir una demo por URL

```powershell
docker compose -f compose.demo.yaml up -d --build
docker compose -f compose.demo.yaml logs tunnel
```

Compartí el enlace HTTPS que termina en `trycloudflare.com`. La demo usa un
proyecto de Compose y una base separados, con el catálogo inicial. Cualquier
persona con el enlace puede entrar mientras tu PC, Docker y el túnel estén
encendidos. Al detenerla con `docker compose -f compose.demo.yaml stop`, el
próximo arranque genera una URL nueva.

## Recorridos en el mapa

Configurá `GEOAPIFY_API_KEY` en `.env` para habilitar el cálculo interno. Laravel
llama a Geoapify desde el servidor, así que la clave nunca llega al navegador.

## Administrar el catálogo

Con Docker activo, aplicá las migraciones y registrá desde la web la cuenta que
va a administrar el catálogo. Reemplazá el correo de ejemplo por el de esa cuenta.

```powershell
docker compose exec app php artisan migrate
docker compose exec app php artisan dinomaps:administrador admin@example.com
```

Desde **Cuenta → Gestionar lugares**, el administrador agrega, edita y archiva
lugares. El archivado oculta el lugar y conserva sus reseñas. Repetir el seeder
agrega lugares nuevos y respeta los lugares editados o archivados.

## Tests

```sh
docker compose exec app php artisan test
```

Los tests cubren las reglas que no conviene romper: avisos vencidos que dejan de
aparecer y no aceptan confirmaciones, presencia en el mapa y ampliación del
catálogo.

## Estructura

```
app/
  Http/Controllers/     controladores por dominio (lugares, reseñas, tránsito, tienda)
  Http/Requests/        validación de entrada
  Models/               Eloquent
  Enums/                categorías y actividades
database/migrations/    una migración por dominio
docs/entrega/           documentación de la entrega académica
public/css/             estilos propios y responsive
public/js/              módulos ES del mapa y la interfaz
tests/Feature/          tests de reglas de negocio
```

## Integrantes

Erick Clavería · Martín Massimino · Bruno Carrera · Fernando Liozzi
