# Toros de Pilauco · Página del equipo

Página del Club Deportivo Toros de Pilauco (rama de básquetbol): plantel, ligas, arbitraje, inscripciones, pagos y camisetas.

Cualquiera con el enlace puede **ver** la página. Para **editar** hay que tocar **"Ingresar como administrador"** en el encabezado y entrar con usuario y contraseña.

## Administradores

- **Administrador principal:** usuario `admin` (se cambia con la variable `ADMIN_USUARIO`) y la contraseña de la variable `CLAVE_EDITOR` de Vercel. Puede editar todo y tiene la pestaña **Administradores**.
- **Otros administradores:** el principal los crea en la pestaña Administradores con nombre, usuario, contraseña y las secciones que pueden editar:
  - **Pagos:** marcar arbitraje e inscripciones ("Editar pagos").
  - **Caja:** anotar gastos y otros ingresos, y con cuánta plata empezó cada año (pestaña Caja).
  - **Ligas:** crear, editar y eliminar ligas.
  - **Amistosos:** crear, editar y borrar **partidos amistosos** (pestaña Amistosos) y marcar quién pagó el arbitraje de cada uno. Con **Pagos** también se puede marcar quién pagó.
  - **Jugadores:** agregar, quitar y restaurar jugadores.
  - **Camisetas:** agregar, editar (lápiz) y quitar camisetas, préstamos y devoluciones, marcar qué camisetas del equipo están disponibles (botón **Marcar disponibles**) y editar las filas del **Pedido de camisetas**.
- Cada uno ve solo los botones de lo que puede editar, y el servidor rechaza lo demás.
- Al tocar una camiseta, una fila del pedido, una casilla de pagos, una liga o un amistoso, el cuadro para editarlo se abre justo debajo de eso (los botones «+» de arriba lo abren al principio de la sección).
- Si el principal cambia la contraseña de alguien o borra su perfil, esa persona pierde el acceso de inmediato.
- **Historial:** cada cambio queda registrado con fecha, hora y quién lo hizo (pestaña **Historial**, solo para administradores). Se guardan los últimos 300.

## Caja del equipo

La pestaña **Caja** muestra la plata del equipo año por año (la ve cualquiera; la edita quien tenga el permiso Caja):

- **Empezamos con:** el primer año se anota a mano; los siguientes empiezan con lo que quedó del anterior (se puede corregir si la plata real era otra).
- **Entró:** lo que pagaron los jugadores según la página (arbitraje, inscripciones, camisetas y amistosos) más los otros ingresos anotados (rifas, aportes, auspicios).
- **Salió:** los gastos anotados a mano (pago a la liga, árbitro de amistosos, camisetas, balones…).
- **Tenemos ahora / Terminamos con:** empezamos + entró − salió. También muestra lo que falta cobrar y con cuánto quedaríamos si todos pagan.
- **Qué año es cada cosa:** el arbitraje de cada mes cuenta en el año de ese mes (cada liga tiene su «Año en que empieza»; una liga de diciembre a enero cuenta enero en el año siguiente), la inscripción en el año de la liga, el pedido de camisetas en 2026 y cada amistoso en el año de su fecha. Un pago atrasado cuenta en el año de lo que se pagó.
- Colecciones: `caja_movimientos` (gastos e ingresos) y `caja_ajustes` (con cuánto empezó un año).

## En el celular (como app)

La página se puede instalar en el celular con el ícono del escudo, y abre a pantalla completa como una app:

- **iPhone (Safari):** botón **Compartir** → **Agregar a inicio**.
- **Android (Chrome):** menú **⋮** → **Instalar app** (o **Agregar a la pantalla principal**).

En el celular aparece el botón **"Instalar app en el celular"** en el encabezado, con estas instrucciones. La app se actualiza sola con cada `git push`. Sin señal abre con lo último que se vio, pero para editar hay que tener conexión.

## Seguridad del ingreso

Cinco contraseñas malas seguidas desde un mismo equipo (o veinte a un mismo usuario desde cualquier lugar) bloquean el ingreso por **8 minutos**. Desde el tercer intento malo la página avisa cuántos quedan. Entrar bien borra el conteo.

## Cómo publicarla en Vercel (una sola vez)

1. **Sube esta carpeta a GitHub.** Crea un repositorio vacío en github.com (por ejemplo `toros-de-pilauco`) y, desde esta carpeta:
   ```
   git remote add origin https://github.com/TU-USUARIO/toros-de-pilauco.git
   git push -u origin main
   ```
2. **Importa el proyecto en Vercel.** En vercel.com: *Add New… → Project → Import* el repositorio. En *Framework Preset* deja **Other** y toca **Deploy**.
3. **Crea la base de datos.** En el proyecto de Vercel: pestaña **Storage → Create Database → Upstash (Redis)** (plan gratuito) → **Connect** al proyecto. Vercel agrega solas las variables `KV_REST_API_URL` y `KV_REST_API_TOKEN`.
4. **Define la clave de editor.** *Settings → Environment Variables*: agrega `CLAVE_EDITOR` con la clave que quieras (para Production y Preview).
5. **Vuelve a publicar.** Pestaña *Deployments* → en el último, menú **⋯ → Redeploy**, para que tome la base de datos y la clave.

La primera vez que se abre, la página copia a la base de datos lo que ya estaba editado en la versión de Claude (Jose (nuevo), la Liga de Galvarino Verano y el ajuste de la Liga Galvarino).

Después, cada vez que subas un cambio a GitHub (`git push`), Vercel publica la nueva versión sola. Los datos editados en la página quedan en la base de datos y no se pierden al publicar.

## Qué hay en la carpeta

| Archivo | Qué es |
|---|---|
| `index.html` | La página: estilos con los colores del club, pestañas y toda la lógica de jugadores, ligas, pagos y camisetas. |
| `runtime.js` | Carga los datos, hace los cálculos y dibuja la página; guarda los cambios y maneja la clave de editor. |
| `base.css` | Tamaños, fuentes (Inter y Oswald) y controles base. |
| `datos/*.json` | Datos copiados de la planilla de Google (arbitraje, ligas, inscripción, camisetas). |
| `img/escudo.png` | Escudo del club. |
| `img/icono-*.png`, `img/apple-touch-icon.png`, `img/favicon-64.png` | Íconos de la app en el celular y de la pestaña del navegador, hechos a partir del escudo. |
| `manifest.webmanifest` | Nombre, colores e íconos de la app para instalarla en el celular. |
| `sw.js` | Hace que la app se pueda instalar y que abra sin señal con lo último que se vio (no guarda nada de los administradores). |
| `api/estado.js` | Devuelve lo editado desde la página (lectura pública). |
| `api/escribir.js` | Guarda o borra un cambio y lo anota en el historial. Exige una sesión con permiso para esa sección. |
| `api/login.js` | Ingreso con usuario y contraseña; entrega una sesión firmada válida por 30 días. |
| `api/yo.js` | Revisa la sesión guardada en el navegador y devuelve los permisos actuales. |
| `api/historial.js` | Últimos cambios con quién los hizo (solo administradores). |
| `api/perfiles.js` | Crear, cambiar y borrar administradores (solo el principal). |
| `api/_redis.js` | Conexión a la base de datos Redis. |
| `api/_semilla.js` | Datos iniciales copiados desde la página de Claude. |

## Para tener en cuenta

- La página es **pública**: quien tenga el enlace ve quién debe y cuánto.
- La sesión queda guardada en el navegador de quien ingresó (30 días) hasta que toque **Salir**. Las contraseñas se guardan cifradas en la base de datos.
- Si cambias `CLAVE_EDITOR` en Vercel y vuelves a publicar, se cierran las sesiones de todos y cada uno tiene que volver a ingresar.
- Los datos de la planilla (`datos/*.json`) son una copia del 23 de noviembre de 2026. Si cambias la planilla de Google y quieres traer esos cambios, hay que actualizar esos archivos.
