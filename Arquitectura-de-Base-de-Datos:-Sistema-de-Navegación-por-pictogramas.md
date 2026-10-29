# 1. Objetivo del Modelo
El sistema requiere guiar paso a paso a pacientes neurodivergentes a través de las instalaciones del hospital. Para poder lograrlo de forma eficiente, la base de datos debe almacenar secuencias visuales ordenadas sin duplicar pictogramas de forma innecesaria, para poder garantizar tiempos de respuesta rápidos y consistentes en la aplicación.

# 2. Modelo UML y Entidades Principales
<img width="662" height="112" alt="modelo_hospital drawio (1)" src="https://github.com/user-attachments/assets/5b3d4423-e7ae-44b7-b908-f03cb873a292" />

El modelo relacional se compone de tres tablas que separan el inventario visual de la lógica de las rutas.
* Ruta: Actúa como el contenedor lógico del trayecto. Define el punto de partida y el destino final con atributos simples, pero no almacena información visual directamente.
* Pictograma: Es el catalogo de todos los pictogramas y recursos visuales. Tiene un registro único de cada instrucción. Esta entidad es independiente.
* PasoRuta: Entidad puente. Su funcin es vincular un pictograma del catalogo con una ruta específica y asignarle un numero referenciando a la posición en la que tiene que salir en la ruta.

# 3. Flujo de Datos y Consultas
Para poder extraer la información, la lógica de consulta mediante Prisma ORM seguiría este flujo:
1. El usuario selecciona un destino en la PWA y se envía una petición GET a la API.
2. La API consulta la tabla Ruta por su id.
3. Se realiza un Join para extraer todos los registros necesarios que esten asociados en PasoRuta con el id de Ruta, aplicando un ORDER BY orden ASC.(Para que los pictogramas vayan saliendo con el orden que se les definio en PasoRuta y siga un proceso lógico y real).
4. Se ejecuta un JOIN anidado para tomar la informacion de la tabla Pictograma en cada paso.
5. El producto final se entrega al frontend como un JSON limpio y cronológico, minimizando la carga de procesamiento en los dispositivos del usuario.