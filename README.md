# SuperMINI — Evaluación 3 | Proyecto completo

Sistema web académico de gestión de pedidos de una cadena de supermercados, desarrollado para **Diseño de Interfaces de Usuario**, Ingeniería Informática Empresarial, Universidad de Talca. Implementa los Requerimientos de Interfaz de Usuario (**RIU 1–10**, incluidos **6.1–6.3**) tomando como referencia los mockups de la Evaluación 2.

**Repositorio:** https://github.com/Bycross24/SuperMINI  
**Tecnologías:** HTML5, CSS3 y JavaScript, sin frameworks de aplicación ni base de datos externa.

## 1. Cómo descargar y ejecutar

1. En GitHub, selecciona **Code → Download ZIP** y descomprime el archivo (o clona el repositorio).
2. Abre la carpeta completa `SuperMINI` desde IntelliJ IDEA con **File → Open**.
3. Ejecuta `index.html` en **Chrome** mediante la opción de abrir en navegador de IntelliJ, o abre el archivo directamente.
4. Inicia sesión con una de las siguientes cuentas de demostración.

| Perfil | Usuario | Contraseña | Nombre mostrado |
|---|---|---|---|
| Administrador | `admin` | `AdminDemo123` | Juan |
| Usuario | `user` | `UserDemo123` | Maria |

No se requieren instalaciones adicionales. La interfaz utiliza una única página HTML con navegación interna; el navegador guarda productos y pedidos de demostración en `localStorage`. Algunos recursos tipográficos pueden requerir conexión a internet para utilizar la fuente Inter; hay fuente alternativa.

## 2. Estructura del proyecto

```text
SuperMINI/
├── index.html
├── css/
│   └── estilos.css
├── js/
│   ├── datos.js
│   ├── pedidos.js
│   ├── admin.js
│   └── login.js
├── README.md
├── PROMPTS_RECETA.md
└── CAMBIOS_AVANCE3.md
```

`index.html` contiene la estructura y los contenedores de la interfaz; `css/estilos.css` define la apariencia y adaptación responsiva; `js/login.js` gestiona el inicio de sesión, perfiles y navegación; `js/datos.js` centraliza datos y utilidades; `js/pedidos.js` implementa las vistas User; `js/admin.js` implementa las vistas Admin. No hay una página HTML distinta para cada módulo.

## 3. Funcionalidades implementadas

**Generales — RIU 1, 2, 3, 8, 9 y 10:** HEAD/BODY/FOOT comunes, Login con mensajes de error y bloqueo tras tres intentos, dashboards por perfil, cierre de sesión y navegación restringida según rol.

**Perfil User — RIU 4 y 5:** formulario de Pedidos, validaciones de datos del cliente, buscador de productos habilitados desde tres caracteres consecutivos, cálculo en pesos chilenos, filas dinámicas y confirmación al borrar. La vista Pedido Ingresado permite consultar, seleccionar una fila, editar y eliminar pedidos con confirmación.

**Perfil Admin — RIU 6, 6.1–6.3 y 7:** listado y gestión de Productos (ingresar, editar y eliminar) con controles de cantidad, estado y uso en pedidos; Procesamiento de Pedido en dos pasos con selección, revisión y habilitación condicionada de los selectores V.B., Enviar y el botón Aceptar.

Los nombres visibles **Juan** y **Maria** incorporan la corrección indicada por el profesor; los mockups anteriores incluían JuanPerez y MariaPerez. Algunos avisos derivados de reglas de negocio no tienen un mockup individual; no se presentan como diseños originales.

## 4. Evolución por semanas

| Semana | Trabajo desarrollado | RIU |
|---|---|---|
| **Avance 1** | Estructura general, Login, dashboards y perfiles | 1, 2, 3, 8, 9, 10 |
| **Avance 2** | Pedidos, Pedido Ingresado, Productos y Procesamiento | 4, 5, 6, 7 |
| **Avance 3** | Refactorización de estilos y eventos, adaptación responsiva y plan de pruebas | Revisión transversal de 1–10 |

La semana 3 no crea pantallas nuevas: mantiene los diseños de Figma y mejora su funcionamiento en distintos tamaños de pantalla. Los cambios técnicos están resumidos en [`CAMBIOS_AVANCE3.md`](CAMBIOS_AVANCE3.md). El historial **Commits** del repositorio conserva las versiones anteriores.

## 5. Diseño responsivo y pruebas

Los mockups de escritorio tienen como referencia **1920 × 1080 px**. En el avance 3 se ajustaron encabezado, menús, tarjetas, formularios, modales y tablas para pantallas más estrechas, sin eliminar columnas: las tablas pueden desplazarse horizontalmente cuando sea necesario.

Se realizaron **40 comprobaciones automatizadas** en un navegador controlado sobre los recorridos implementados, con los resultados registrados en el informe de Evaluación 3 y su respaldo de pruebas. También se inspeccionaron vistas en anchos de **1920, 1280, 768 y 390 px**. Estas comprobaciones utilizaron un entorno controlado con almacenamiento simulado: **no certifican una recarga con persistencia real desde IntelliJ** ni sustituyen una validación externa de la implementación.

Para verificar manualmente la aplicación:

1. Inicia sesión con `user`, prueba Pedidos con datos incompletos, busca `lec`, selecciona Leche entera 1 L y comprueba cálculos y total.
2. Revisa Agregar fila, Eliminar fila, el desplazamiento cuando hay más de diez filas y la confirmación de Borrar.
3. Crea un pedido; entra a Pedido Ingresado, edítalo y prueba la eliminación confirmada.
4. Inicia sesión con `admin`; revisa los seis productos iniciales, su estado, las acciones Ingresar/Editar/Eliminar y las restricciones por productos usados.
5. En Procesamiento, selecciona un pedido y prueba V.B., Enviar y Aceptar en los dos pasos.
6. Comprueba el cierre de sesión, el bloqueo por intentos y que cada perfil no pueda entrar a vistas del otro.
7. Repite las vistas principales con el modo adaptable de Chrome a **390, 768, 1280 y 1920 px**; comprueba legibilidad y acceso a botones.

## 6. Datos de demostración y restauración

Al ejecutar por primera vez esta versión, el sistema inicia con **seis productos y seis pedidos de ejemplo**. Los cambios realizados después se conservan en `localStorage` del mismo navegador y origen, por lo que los productos eliminados **no reaparecen automáticamente**.

Claves utilizadas por el código:

```text
supermini_productos_figma_v6
supermini_pedidos_figma_v6
```

Para restaurar los datos de ejemplo, abre Chrome → Herramientas para desarrolladores → **Application → Local Storage** y elimina únicamente esas dos claves para la dirección de SuperMINI; después recarga la página. **Esto borra los cambios locales realizados en productos y pedidos**. Los contadores de bloqueo del Login utilizan `intentos_admin` e `intentos_user`.

## 7. Prompts y documentación

El archivo [`PROMPTS_RECETA.md`](PROMPTS_RECETA.md) mantiene los prompts originales 01–05 del equipo y las propuestas 06–09 documentadas durante el avance 2. **No se modifican sus textos al integrar el avance 3.** Las propuestas 06–09 deben acreditarse como prompts efectivamente ejecutados solo si existe evidencia de su utilización. Los resultados de pruebas, capturas y matriz de trazabilidad se documentan en el informe final de la Evaluación 3 (DOCX y PDF), que se entrega separadamente.

## 8. Alcance y limitaciones

SuperMINI es un **prototipo académico**: no utiliza backend ni autenticación segura de producción y no debe recibir datos reales o sensibles. Las cuentas son demostrativas. La adaptación responsiva conserva las funcionalidades, pero no implica que cada píxel coincida con los mockups originales en cualquier resolución. Las pruebas automatizadas y la validación externa deben identificarse por separado.
