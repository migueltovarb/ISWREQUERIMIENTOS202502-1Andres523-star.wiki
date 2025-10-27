# 2.1 Perspectiva del producto

La Aplicación de Control de Gastos Personales es un sistema independiente diseñado para ayudar a los usuarios a administrar sus finanzas de manera eficiente.
No forma parte de un sistema corporativo mayor, pero podría integrarse en el futuro con plataformas bancarias o servicios de nube externos.
El producto permitirá gestionar registros financieros personales, generar reportes y alertas, y sincronizar los datos en tiempo real entre múltiples dispositivos.
La aplicación funcionará como una plataforma multiplataforma disponible para Android, iOS y versión web, brindando una experiencia unificada y accesible.


# 2.2 Funciones del producto

 - Las principales funciones que ofrece el sistema son:

   - Registro, edición y eliminación de gastos con detalles como monto, categoría, fecha y notas.

   - Registro, edición y eliminación de ingresos con información sobre fuente y fecha.

   - Creación y personalización de categorías para gastos e ingresos.

   - Generación de reportes visuales y comparativos por periodo (mensual o anual).

   - Configuración de presupuestos y alertas automáticas cuando estos sean alcanzados o superados.

   - Recordatorios automáticos diarios o semanales para registrar movimientos financieros.

   - Sincronización en la nube para mantener la información actualizada en todos los dispositivos.

   - Exportación de reportes en formatos PDF y Excel.

   - Autenticación segura, manejo cifrado de datos y recuperación de contraseñas.

   - Interfaz amigable y adaptable, con modo claro/oscuro y diseño intuitivo. 


# 2.3 Clases y características de usuario

El sistema contempla las siguientes clases de usuarios:

Usuario estándar: persona que utiliza la aplicación para gestionar sus finanzas personales. Tiene acceso a todas las funciones principales (gastos, ingresos, reportes, presupuestos y sincronización).

Administrador (opcional): encargado de mantenimiento, soporte o supervisión técnica en caso de uso institucional o educativo.
Las características del usuario promedio incluyen conocimientos básicos en el uso de aplicaciones móviles o web y un nivel medio de comprensión de conceptos financieros personales.

# 2.4 Entorno operativo

El software operará en los siguientes entornos:

Plataformas móviles: Android (versión 9 o superior) y iOS (versión 13 o superior).

Plataforma web: navegadores modernos (Google Chrome, Edge, Safari y Firefox).

Requisitos mínimos: conexión a internet para sincronización en la nube, 200 MB de almacenamiento local y acceso a correo electrónico para recuperación de cuenta.

# 2.5 Restricciones de diseño e implementación

El sistema debe desarrollarse con tecnologías compatibles con entornos multiplataforma (por ejemplo, Flutter o React Native).

Debe cumplir con las políticas de privacidad y manejo seguro de datos personales (Ley 1581 de 2012 – Protección de datos en Colombia).

La base de datos debe permitir sincronización en la nube y respaldo automático.

La interfaz debe ser responsive, adaptable a distintos tamaños de pantalla y orientaciones.

Los tiempos de respuesta no deben superar los 2 segundos en operaciones comunes.


# 2.6 Documentación del usuario

El sistema incluirá los siguientes materiales de apoyo:

Manual de usuario: guía detallada sobre registro, ingreso de datos, reportes y configuraciones.

Ayuda en línea: secciones interactivas dentro de la aplicación con pasos breves.

Tutorial inicial: breve recorrido automático al iniciar sesión por primera vez.


# 2.7 Suposiciones y dependencias

Se asume que el usuario posee conexión a internet para la sincronización y respaldo de datos.

La aplicación dependerá de un servicio de almacenamiento en la nube (como Firebase o AWS).

Se asume que el usuario ingresará datos verídicos y completos.

El funcionamiento puede verse limitado si se utilizan versiones obsoletas de sistema operativo o navegadores.