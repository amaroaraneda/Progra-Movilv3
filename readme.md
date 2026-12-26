# Asistify · Aplicación móvil de gestión de asistencia

Proyecto académico desarrollado con **Angular 18** e **Ionic 8** para el registro y gestión de asistencia mediante lectura de códigos QR, persistencia local en **SQLite**, geolocalización y pruebas automatizadas End-to-End con **Cypress**.

## Funcionalidades principales

- **Autenticación y control de acceso:** inicio de sesión, recuperación de contraseña, protección de rutas con guards y cierre de sesión.
- **Lectura de códigos QR:** escaneo de códigos para registrar asistencia integrando Capacitor MLKit Barcode Scanning y `jsqr`.
- **Persistencia local:** almacenamiento offline mediante SQLite (`@capacitor-community/sqlite` / `jeep-sqlite`) e Ionic Storage.
- **Geolocalización y mapas:** obtención de ubicación con `@capacitor/geolocation` y visualización de mapas interactivos con **Leaflet** y OpenStreetMap.
- **Personalización y experiencia móvil:** soporte de cámara para foto de perfil, cambio de tema y traducción con `@ngx-translate`.
- **Pruebas automatizadas:** suite E2E en Cypress validando flujos de autenticación, manejo de credenciales inválidas, recuperación de contraseña y redirección de rutas protegidas.

## Stack técnico

| Capa | Tecnologías |
| :--- | :--- |
| Framework móvil | Angular 18, Ionic 8, TypeScript |
| Runtime nativo | Capacitor 6 (Android, Camera, Geolocation, MLKit Barcode Scanning) |
| Persistencia | SQLite (`@capacitor-community/sqlite`), `@ionic/storage-angular` |
| Mapas | Leaflet, OpenStreetMap |
| Testing | Cypress (E2E), Karma / Jasmine (unitarias) |

## Estructura destacada

- `src/app/pages/`: vistas principales (`login`, `home`, `map`, `correo`, `pregunta`, `theme`, `correcto`, `incorrecto`).
- `src/app/services/`: lógica de negocio y acceso a datos (`auth.service.ts`, `sqlite.service.ts`, `database.service.ts`, `qr-scanner.service.ts`, `geo.service.ts`, `apiclient.service.ts`).
- [`cypress/e2e/auth.cy.ts`](cypress/e2e/auth.cy.ts): pruebas E2E de autenticación y protección de rutas.

## Ejecución local

Requisitos: Node.js 18+ y npm.

```bash
npm install
npm start
```

La aplicación se levanta en [http://localhost:8100](http://localhost:8100) (o `ng serve` en el puerto configurado).

Para ejecutar las pruebas unitarias:

```bash
npm test
```

Para ejecutar las pruebas E2E con Cypress (con la aplicación corriendo en `http://localhost:8100`):

```bash
npx cypress open
```
