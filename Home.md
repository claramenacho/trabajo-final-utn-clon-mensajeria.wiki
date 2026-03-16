## Arquitectura y Decisiones de Desarrollo

### 1. Gestión de Estado Global (Context API)
Se implementó `ChatContext` para centralizar la lógica de la aplicación. Esta decisión permite que el usuario logueado, la lista de contactos y los mensajes sean accesibles desde cualquier componente (Sidebar, Chat, Login) sin necesidad de pasar propiedades manualmente (Prop Drilling).

### 2. Persistencia con LocalStorage
Para asegurar una experiencia de usuario fluida, se utiliza `localStorage`. Esto permite:
* Mantener la sesión activa incluso si se cierra el navegador.
* Guardar el historial de mensajes de forma local sin depender de una base de datos externa en esta etapa.

### 3. Sistema de Rutas Protegidas
Se utilizó `react-router-dom` para gestionar la seguridad:
* **Rutas Privadas:** El chat solo es accesible si existe un `loggedUser`.
* **Rutas Públicas:** La página "About" y el "Login" son accesibles para cualquier visitante, cumpliendo con los requisitos de accesibilidad.

### 4. Estética y UI
Se aplicó un diseño **Dark Modern** con **Glassmorphism**, utilizando variables de CSS para mantener la consistencia visual y facilitar futuros cambios de tema.
