# Firebase Platformer

Juego para Android de saltar plataformas hacia arriba, con usuarios y ranking en línea.

- **Origen:** Laboratorio 8 del curso de Móviles (2025).
- **Motor:** Unity 6

## Dependencias

El repositorio no incluye ni el SDK ni la configuración de Firebase. El proyecto de Firebase original ya no existe, así que para probarlo hay que usar uno propio:

1. Crear un proyecto en Firebase con Realtime Database y una app de Android con el identificador del proyecto de Unity.
2. Importar Firebase Unity SDK (se usó la versión 12.8.0), con el paquete `FirebaseDatabase`.
3. Descargar el `google-services.json` propio y ponerlo dentro de `Assets/`.
4. Restringir las reglas de la base de datos: el juego guarda los puntajes sin iniciar sesión.

Los archivos `google-services*.json` están en `.gitignore` para no volver a subirlos.

Proyecto de práctica, sin desarrollo activo.
