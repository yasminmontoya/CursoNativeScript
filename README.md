# Curso de NativeScript: app de noticias

Aplicación móvil que hice durante un curso de NativeScript con Angular, organizada por semanas del curso. Tiene un menú lateral (*side drawer*) y varias secciones, y usa un servidor en Express como API.

## Funcionalidades

- Navegación con menú lateral: Inicio, Explorar, Buscar, Destacados y Ajustes.
- Búsqueda de noticias con validación propia en el formulario.
- Noticias favoritas guardadas en la API.
- Base de datos local con SQLite.
- Cámara del dispositivo y compartir contenido en redes.
- Mensajes tipo *toast* y notificaciones con Firebase.
- Pruebas unitarias con Karma.

## Tecnologías

NativeScript 8 · Angular 15 · TypeScript · SQLite · Firebase · Node.js / Express

## Estructura

```
src/app/          Código de la aplicación (un módulo por sección)
App_Resources/    Recursos nativos de Android e iOS
express-server/   API de apoyo (noticias y favoritos)
```

## Cómo ejecutarlo

Requisitos: [entorno de NativeScript](https://docs.nativescript.org/setup/) configurado, con Android SDK o Xcode.

1. Inicia la API:
   ```bash
   cd express-server
   npm install
   node app.js
   ```
2. En otra terminal, instala las dependencias y ejecuta la app:
   ```bash
   npm install
   ns run android     # o: ns run ios
   ```

Para Firebase necesitas tu propio archivo de configuración (`google-services.json` / `GoogleService-Info.plist`). La API key se quitó del repositorio.

## Autora

Yasmin Montoya · [GitHub](https://github.com/yasminmontoya)
