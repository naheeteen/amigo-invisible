# Amigo invisible

Página de consulta para el amigo invisible, alojada en GitHub Pages.
Los datos (contraseñas, respuestas del quiz y listas de regalos) se guardan en Firebase Realtime Database.

## Archivos
- `index.html`: toda la página (diseño, lógica y configuración).
- `database.rules.json`: reglas de Firebase (se pegan en Realtime Database → Reglas).

## Configuración (dentro de `index.html`)
- `PREGUNTAS`, `LISTA`, `REGALOS_INICIALES`, `FECHAS`: preguntas, participantes, regalos y fechas de nacimiento.
- `SIN_QUIZ`, `CONSULTA_FECHA`, `QUIZ_ESPECIAL`: quién responde con fecha y quién con quiz reducido.
- `FIREBASE_URL`: dirección de la base de datos.

## Resetear contraseñas y datos
Firebase → Realtime Database → pestaña Datos → borrar el nodo `amigo`.
Todos volverán a su contraseña inicial y tendrán que elegir una nueva al entrar.
