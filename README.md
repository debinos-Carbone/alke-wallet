# Proyecto Wallet (Billetera Digital)

Este proyecto es una interfaz de usuario básica para una aplicación de billetera digital, construida utilizando HTML, CSS (Bootstrap y estilos personalizados) y JavaScript puro. Permite a los usuarios visualizar su saldo, registrar contactos y navegar a secciones de operaciones (depositar, enviar dinero, movimientos).

## Características Implementadas

*   **Menú Principal:** Muestra el saldo actual del usuario.
*   **Gestión de Contactos:** Formulario para añadir nuevos contactos (nombre, RUT, banco, etc.) que se guardan localmente en el `localStorage` del navegador.
*   **Navegación:** Enlaces a secciones ficticias de operaciones (`deposit.html`, `sendmoney.html`, `transactions.html`).
*   **Control de Acceso (NUEVO):** Redirección automática a `login.html` si el usuario no está autenticado (`isAuthenticated` en `localStorage`).
*   **Cierre de Sesión Seguro:** Botón para cerrar la sesión, que limpia el estado de autenticación del `localStorage` y redirige al `login.html`, previa confirmación del usuario.
*   **Persistencia de Datos:** El saldo y los contactos se mantienen incluso si recargas la página, gracias al `localStorage`.
*   **Limpieza de Datos:** Función `cleanContacts()` para sanear entradas corruptas en la lista de contactos almacenada.

## Tecnologías Utilizadas

*   **HTML5:** Estructura base del documento.
*   **CSS3:** Estilos personalizados y `Bootstrap 4.5.2` para un diseño responsivo y moderno.
*   **JavaScript (ES6+):** Lógica de la aplicación, manejo del DOM, `localStorage` y control de flujo.
*   **Font Awesome 5:** Iconos para mejorar la usabilidad visual.


## Buenas Prácticas de Desarrollo (Metodología de trabajo)

Este proyecto fue desarrollado siguiendo buenas prácticas en el control de versiones:

*   **Control de Versiones (Git):** El código se gestiona mediante Git.
*   **Commits Claros:** Se usaron mensajes de commit descriptivos (ej: `feat:`, `fix:`) para un historial legible.
*   **Flujo de Ramas (Feature Branching):** Las nuevas funcionalidades se desarrollaron en ramas separadas (ej: `feature/gestion-contactos`) y luego se fusionaron con la rama principal (`main`).
*   **Revisión de Código (Pull Requests):** Se utilizó el sistema de Pull Requests de GitHub para la revisión de código antes de la fusión final.

**Creado para aprobar Módulo 2: FUNDAMENTOS DE DESARROLLO FRONT-END ELE032057087835 del curso: "Desarrollo de Aplicaciones Full Stack Python Trainee" del Programa Talento Digital para Chile de SENCE (Docente Felipe Cuevas Cerón).**

