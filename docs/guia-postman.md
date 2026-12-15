# Guía de Postman paso a paso

Para quien nunca ha usado Postman. Al final vas a poder probar toda la API del proyecto y mostrarla en la sustentación.
Colección y entornos: carpeta [`postman/`](../postman). Contrato de cada endpoint: [`docs/contrato-api.md`](contrato-api.md).

## 0. Lo mínimo que hay que entender

La app tiene dos partes: el **frontend** (lo que ves en el navegador) y el **backend** (la API, en `/api/...`).
El frontend no hace magia: por debajo envía **peticiones** a la API. Postman sirve para enviar esas mismas peticiones
a mano y ver qué responde el backend, sin pasar por la pantalla.

Una **petición** tiene:

| Parte | Qué es | Ejemplo |
| --- | --- | --- |
| Método | Qué quieres hacer | `GET` leer, `POST` crear, `PUT` reemplazar, `PATCH` cambiar una parte |
| URL | A qué recurso | `https://mi-primer-empleo-ti.vercel.app/api/vacantes` |
| Encabezados | Datos extra; el más importante es el token | `Authorization: Bearer eyJhbGci...` |
| Cuerpo (body) | Los datos que envías, en JSON | `{ "email": "...", "password": "..." }` |

La **respuesta** trae un **código** y casi siempre un cuerpo en JSON. Los códigos que vas a ver:

| Código | Significa | En este proyecto |
| --- | --- | --- |
| 200 OK | Bien | Consultas y ediciones |
| 201 Created | Se creó algo | Registro, publicar vacante, postularse |
| 204 No Content | Bien, sin cuerpo | Cambiar contraseña |
| 400 Bad Request | Datos inválidos | Falta un campo, fecha pasada, contraseña corta |
| 401 Unauthorized | No hay sesión (sin token o vencido) | Cualquier ruta protegida sin token |
| 403 Forbidden | Hay sesión pero no tienes permiso | Un candidato intenta crear una habilidad |
| 404 Not Found | No existe | Una vacante con un id inventado |
| 409 Conflict | Choca con una regla | Postularse dos veces |
| 429 Too Many Requests | Demasiadas peticiones seguidas | El firewall de Vercel (más de 10 por minuto al login) |

Los errores siempre llegan con el mismo formato: `{ "status", "error", "mensaje", "timestamp" }`.

**El token (JWT):** cuando inicias sesión, la API te devuelve un token. Es como una manilla de un evento: en cada
petición siguiente lo muestras en el encabezado `Authorization` y el backend sabe quién eres y qué rol tienes
(CANDIDATO, EMPRESA o ADMIN). Dura 120 minutos.

## 1. Instalar Postman

1. Descarga la aplicación de escritorio desde postman.com/downloads e instálala.
2. Ábrela e inicia sesión (cuenta gratuita, o con Google). La colección queda guardada en tu espacio de trabajo.

## 2. Importar la colección y los entornos

1. Arriba a la izquierda, pulsa **Import**.
2. Arrastra los tres archivos de la carpeta `postman/` del repositorio:
   - `primer-empleo.postman_collection.json`: la **colección** (todas las peticiones, ordenadas en carpetas).
   - `produccion.postman_environment.json`: el **entorno** de producción.
   - `local.postman_environment.json`: el **entorno** local (tu computador).
3. Pulsa **Import**. En la barra lateral, en **Collections**, aparece "primer-empleo" con carpetas como Autenticación,
   Vacantes o Postulaciones. En **Environments** aparecen "local" y "produccion".

¿Qué es un entorno? Un juego de variables. Los dos tienen la variable `baseUrl` con un valor distinto:

| Entorno | `baseUrl` | Cuándo usarlo |
| --- | --- | --- |
| produccion | `https://mi-primer-empleo-ti.vercel.app` | Para aprender y para la sustentación, petición por petición |
| local | `http://localhost:8080` | Para correr la colección completa (necesitas el backend encendido en tu computador) |

Todas las peticiones usan `{{baseUrl}}/api/...`: cambiando de entorno, la misma petición va a otro servidor.

## 3. Elegir el entorno

Arriba a la derecha hay un selector que dice **No environment**. Elige **produccion**.
Si olvidas este paso, las URL quedan como `{{baseUrl}}/api/...` y Postman no sabe a dónde enviarlas.

## 4. Conocer la pantalla

Abre cualquier petición de la colección (clic en su nombre). Verás:

- **Arriba:** el método (`GET`, `POST`...), la URL y el botón azul **Send**.
- **Pestañas de la petición:**
  - **Params**: los parámetros de la URL (`?page=0&size=10`).
  - **Authorization**: qué token se envía. Casi todas dicen *Inherit auth from parent*: usan el de la colección.
  - **Headers**: encabezados.
  - **Body**: el JSON que se envía (solo en `POST`, `PUT` y `PATCH`).
  - **Scripts**: código que corre antes (*Pre-request*) o después (*Post-response*) de la petición. Aquí están las
    pruebas y lo que guarda variables (en versiones viejas de Postman esta pestaña se llama **Tests**).
- **Abajo, la respuesta:** el código (por ejemplo `200 OK`), el tiempo, y las pestañas **Body** (el JSON que
  respondió) y **Test Results** (las pruebas que pasaron o fallaron).

**Las variables de la colección.** Haz clic en la colección "primer-empleo" y abre la pestaña **Variables**.
Ahí están `token`, `tokenEmpresa`, `tokenAdmin`, `vacanteId`, etc. No se escriben a mano: las peticiones las llenan
solas con sus scripts. Por ejemplo, "Registrar candidato (201)" guarda el token del candidato en `token`.
En una URL o un cuerpo, `{{vacanteId}}` se reemplaza por el valor de esa variable.
Si pasas el mouse sobre una `{{variable}}` y sale en rojo o vacía, falta correr la petición que la guarda.

## 5. Tu primera petición (no crea nada)

1. Abre **Seguridad → Ruta protegida sin token (401)**.
2. Pulsa **Send**.
3. Abajo debe decir **401 Unauthorized** y el cuerpo `"mensaje": "Se requiere autenticación"`.
4. Abre **Test Results**: las pruebas "Responde 401 Unauthorized" y "Mensaje: Se requiere autenticación" en verde.

Si tarda unos 10 segundos, es normal: la primera petición despierta el servidor (arranque en frío de Vercel).

Esto demuestra que sin token la API no deja entrar a nada fuera de `/api/auth/`.

## 6. Crear una cuenta y usar el token

Las peticiones de registro crean cuentas de prueba `@example.com` en la base real. No pasa nada: antes de la
sustentación se borran con [`scripts/limpieza-pruebas`](../scripts/limpieza-pruebas/README.md).

1. **Autenticación → Registrar candidato (201)** → **Send**.
   - Mira el **Body** de la petición: usa `{{emailCandidato}}` (un correo nuevo que genera el *Pre-request*) y
     `{{passwordPrueba}}`.
   - Responde **201** con un `token`. El script lo guardó en la variable `token` (compruébalo en Variables).
2. **Candidatos → Ver mi perfil de candidato (200)** → **Send**.
   - En **Authorization** dice *Inherit auth*: envía `Bearer {{token}}`, el que acabas de guardar.
   - Responde **200** con el perfil de la candidata Laura. El backend supo quién eras solo por el token.
3. Prueba los permisos: **Habilidades → Crear habilidad como candidato (403)** → **Send**.
   - Responde **403**: un candidato no puede crear habilidades, solo el ADMIN.

## 7. Iniciar sesión como administrador

La petición del admin usa dos variables que **no están en el repositorio** (por seguridad): `emailAdmin` y
`passwordAdmin`. Créalas en tu entorno:

1. En la barra lateral, **Environments → produccion**.
2. Agrega dos filas:
   - `emailAdmin`: el correo del administrador.
   - `passwordAdmin`: su contraseña, escrita **solo en la columna Current value** (en algunas versiones se llama
     *Local value*). Ese valor se queda en tu computador y no se exporta. Si quieres, marca el tipo como *secret*
     para que se vea con asteriscos.
3. Guarda (**Ctrl + S**).
4. **Administrador → Iniciar sesión como administrador (200)** → **Send**. Guarda `tokenAdmin`.

Nunca subas al repositorio un entorno exportado con la contraseña.

## 8. Recorrido completo, carpeta por carpeta

Corre las peticiones **en el orden en que aparecen**, de arriba abajo, porque unas guardan variables que usan las
siguientes. Qué deja listo cada carpeta:

| Carpeta | Qué hace | Variables que deja |
| --- | --- | --- |
| Autenticación | Registra un candidato y una empresa; prueba login correcto, contraseña errónea y datos faltantes | `token` (candidato), `tokenEmpresa`, `emailCandidato` |
| Administrador | Login del ADMIN | `tokenAdmin` |
| Habilidades | Catálogo, filtros y permisos | `habilidadJavaId`, `habilidadGitId` |
| Empresas | Perfil de la empresa; el ADMIN la **verifica** | `empresaId` |
| Vacantes | Una empresa sin verificar no puede publicar (403); la verificada publica, edita y cierra | `vacanteId`, `tokenOtraEmpresa` |
| Candidatos | Perfil y habilidades con nivel del candidato | |
| Búsqueda | Publica una práctica y el candidato la busca con filtros y orden | `vacanteBusquedaId` |
| Postulaciones | Postularse, repetir (409), vacante cerrada (409) | |
| Compatibilidad | Porcentaje y "lo que te falta" | |
| Gestión de postulaciones | La empresa ve postulantes y avanza los estados | `postulacionId` |
| Contraseña | Cambio de contraseña de una cuenta nueva | `tokenContrasena` |
| Seguridad | Ruta protegida sin token | |

Ojo con "Registrar empresa (201)": también guarda su token en `token`. La petición siguiente,
"Iniciar sesión (200)", vuelve a dejar el del candidato. Por eso importa el orden.

### El límite de peticiones (429)

En producción, el firewall de Vercel deja **10 peticiones por minuto por IP** a `/api/auth/...` (registro y login)
y al cambio de contraseña. Si recibes **429 Too Many Requests**, espera un minuto y vuelve a enviar.
Las demás rutas no tienen ese límite.

## 9. Correr una carpeta o toda la colección de una vez

1. Clic derecho en una carpeta (o en la colección) → **Run**.
2. Se abre el **Runner** con la lista de peticiones. Deja el orden como está.
3. Con el entorno **produccion**, abre la configuración avanzada y pon **Delay = 7000 ms** (7 segundos entre
   peticiones) para no pasar del límite de 10 por minuto. Con el entorno **local** no hace falta.
4. Pulsa **Run**. Cada petición sale en verde (pruebas bien) o en rojo (algo falló; haz clic para ver por qué).

La colección completa crea varias cuentas `@example.com`; con delay en producción tarda unos 10 minutos.
Para correrla completa, lo más cómodo es el entorno **local** con el backend encendido (`./mvnw spring-boot:run`
desde `/backend`, con el `.env`). Ojo: el backend local usa la misma base de Supabase que producción.

También se puede correr desde la terminal, sin abrir Postman, desde la raíz del repositorio:

```powershell
npx newman run postman/primer-empleo.postman_collection.json -e postman/local.postman_environment.json --env-var "emailAdmin=<correo>" --env-var "passwordAdmin=<contraseña>"
```

Con `--folder "Contraseña"` corre solo una carpeta.

## 10. Cambiar la contraseña del administrador

Necesitas saber la contraseña actual (si no la recuerdas, se cambia por SQL desde Supabase).

1. Haz el paso 7 (login del admin) para tener `tokenAdmin`.
2. Clic derecho en **Contraseña → Cambiar contraseña (204)** → **Duplicate**. Trabaja sobre la copia.
3. En la copia:
   - **Authorization**: tipo *Bearer Token*, valor `{{tokenAdmin}}`.
   - **Body**:
     ```json
     { "contrasenaActual": "{{passwordAdmin}}", "contrasenaNueva": "<la nueva, de 8 a 72 caracteres>" }
     ```
4. **Send** → debe responder **204** (sin cuerpo).
5. Actualiza la contraseña en tres lugares: `passwordAdmin` de tu entorno, `ADMIN_PASSWORD` en Vercel
   (Settings → Environment Variables) y tu `.env`. Luego borra la contraseña nueva del Body de la copia.

Si responde **400 "contrasenaActual: no es correcta"**, la actual no coincide. La sesión no se cierra.

## 11. Problemas comunes

| Ves | Por qué | Qué hacer |
| --- | --- | --- |
| `Could not send request` / `ECONNREFUSED` | Entorno local con el backend apagado | Enciende el backend o usa **produccion** |
| La URL dice `{{baseUrl}}` sin reemplazar | No elegiste entorno | Selector de arriba a la derecha |
| 401 en una petición que antes funcionaba | El token venció (120 min) | Vuelve a correr el login o el registro |
| 403 inesperado | La petición usa el token de otro rol | Mira la pestaña **Authorization** |
| 404 con `{{vacanteId}}` o similar vacío | Falta correr la petición que guarda esa variable | Corre la carpeta desde arriba |
| 409 "Ya existe una cuenta con ese correo" | Normal en "correo repetido" | Es una prueba negativa: está bien |
| 429 | Más de 10 peticiones por minuto al login o registro | Espera un minuto |
| Tarda unos 10 s | Arranque en frío de Vercel | Solo la primera petición |

## 12. Chuleta para la sustentación

Cada una demuestra una regla de `CLAUDE.md`. Todas están en la colección; córrelas en este orden después de los
pasos 6 y 7.

| # | Qué mostrar | Petición | Demuestra |
| --- | --- | --- | --- |
| 1 | Login y JWT | Autenticación → Iniciar sesión (200) | Spring Security, JWT sin estado, BCrypt |
| 2 | Sin token | Seguridad → Ruta protegida sin token (401) | Solo `/api/auth/**` es pública |
| 3 | Rol incorrecto | Habilidades → Crear habilidad como candidato (403) | Autorización por rol |
| 4 | Empresa sin verificar | Vacantes → Publicar sin estar verificada (403) | Regla 3 |
| 5 | El admin verifica | Empresas → Verificar empresa (200) | HU-10 |
| 6 | Búsqueda con compatibilidad | Búsqueda → Buscar por compatibilidad (200) | Vacantes ordenadas por porcentaje |
| 7 | "Lo que te falta" | Compatibilidad → Mi compatibilidad con la práctica (200) | La fórmula y el diferencial |
| 8 | Postularse dos veces | Postulaciones → Postularse (201) y Postularse otra vez (409) | Reglas 1 y 6 |
| 9 | Vacante cerrada | Postulaciones → Postularse a una vacante cerrada (409) | Regla 2 |
| 10 | Vacante de otra empresa | Gestión → Postulantes de una vacante de otra empresa (403) | Regla 4 |
| 11 | Estados | Gestión → Pasar a EN_REVISION (200) y Saltar a CONTRATADO (409) | Regla 5 |
| 12 | Validación | Empresas → Listar empresas con size 51 (400) | Bean Validation y formato de errores |

Para mostrar la documentación interactiva de la API (Swagger), abre en el navegador
`https://mi-primer-empleo-ti.vercel.app/api/docs/swagger-ui.html`.

Antes de la sustentación: haz una petición unos minutos antes (para despertar el servidor) y entra a Supabase unos
días antes (el plan gratuito pausa el proyecto tras días sin uso).
