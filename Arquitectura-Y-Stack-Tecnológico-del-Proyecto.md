# 1. Arquitectura del Sistema
Para la plataforma de recorridos virtuales mediante pictogramas, se decidió optar por una arquitectura Cliente-Servidor separada, implementando para el backend una API RESTful y un PWA en el frontend.

Se tomó esta decisión de arquitectura por 2 puntos principales:
* Desacoplamiento: Mantener separados la parte del frontend y backend nos permite a las 3 desarrolladoras del equipo dividir el trabajo sin generar conflictos en el codigo fuente.

* Accesibilidad en el recinto: Se tomo la decisión de usar un PWA para responder directamente a la limitación propia de la infraestructura del hospital(señal de internet inestable en los pasillos). Mediante el uso de Service Workers y almacenamiento en cache, la aplicación garantiza que esta pueda ser ocupada en todo momento sin ningún tipo de problemas en momentos donde el dispositivo se encuentra offline o con baja conectividad, y respondiendo a uno de los puntos principales del proyecto reduciendo la incertidumbre y ansiedad al momento de la visita.

# 2. Stack de desarrollo para el Frontend
 De las opciones proporcionadas por el departamento de TI del hospital, se selecciono el siguiente stack para la interfaz de los pacientes.

* Angular CLI + Typescript:
Angular nos proporciona una estructura escalable, y con su paquete @angular/pwa nos facilita la configuración para trabajar sin conexión. Y se decidió Typescript para garantizar el tipado estricto de los datos(rutas, sectores, pictogramas), reduciendo la posibilidad de errores en tiempo de ejecución.

* Tailwind CSS:
Para nuestro publico objetivo la interfaz no puede tener distracciones visuales, tiene que ser responsiva y requerir botones de tamaño accesibles, para no causar una sobrecarga al momento de navegar. Por lo que Tailwind nos permite un control mayor a nivel de utilidad para diseñar componentes limpios y adaptables a cualquier dispositivo móvil sin sobrecargar la aplicación.

# 3. Stack de desarrollo para el Backend
Para la gestión de datos y la lógica de negocio, la API se construirá utilizando:
* Node.js (Express) + TypesCript:
Typescript para que el cliente con el servidor estén con un lenguaje de desarrollo unificado. Express como framework minimalista ideal para levantar de forma rapida el MVP.
* Prisma :
Nos facilita la interaccion con la base de datos de manera segura y eficiente.
* Base de datos: MySQL:
Por la estructura del hospital nos damos cuenta que inherentemente es relacional, Al usar MySQL garantizamos la integridad referencial de las entidades,