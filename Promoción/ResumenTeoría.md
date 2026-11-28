# Conceptos introductorios del software

## Definiciones y características

* Según la IEEE, el software son instrucciones (programas de cómputo), procedimientos, reglas, **documentación** y datos asociados que forman parte de las operaciones de un sistema de computación.
* Algunas características:
    * Es un elemento lógico
    * Se desarrolla, no se fabrica
    * No se desgasta
        * Las fallas que surgen en el software vienen de las modificaciones que se le hacen, no del uso.

## Tipos de software

* **Genérico**: sistemas aislados producidos por organizaciones desarrolladoras de software y que se venden en un mercado abierto.
* **Personalizado**: sistemas requeridos por un cliente en particular.

## Software libre

* El software libre se refiere al software en el que se respetan estas 4 libertades:
    * Libertad para ejecutar el programa en cualquier sitio, con cualquier propósito y para siempre.
    * Libertad para estudiarlo y adaptarlo a nuestras necesidades. Esto exige el acceso al código fuente. 
    * Libertad de redistribución, de modo que se nos permita colaborar con vecinos y amigos. 
    * Libertad para mejorar el programa y publicar las mejoras. También exige el código fuente.

## Clasificación

* De sistemas
* De aplicación
* Científico y de ingeniería
* Integrado
* De línea de productos
* Aplicaciones web/móviles
* De inteligencia artificial

# Conceptos de ingeniería de software

## Definiciones

* Disciplina de la ingeniería que comprende todos los aspectos de la producción de software desde las etapas iniciales de la especificación del sistema incluyendo la evolución de éste, luego que se comienza a ejecutar.
* El uso de métodos sistemáticos, disciplinados y cuantificables para el desarrollo, operación y mantenimiento de software.
    * La ingeniería de software también es el estudio de técnicas relacionadas con lo anterior
        * "Métodos cuantificables": sirven para el control de calidad, relacionado al último tema de la materia
        * "Desarrollo, operación y mantenimiento de software": la disciplina se ocupa de todo el ciclo de vida del software.

## Participantes en el desarrollo de software

* Gerentes ejecutivos (dueños del producto)
* Gerente de proyecto (es el líder del equipo) 
* Profesionales especializados (son los miembros del equipo)
* Clientes
* Usuarios finales

## Ingenieros de software

### Características

* El ingeniero debe dominar los aspectos técnicos, aprender habilidades requeridas para entender el problema, diseñar una solución, desarrollarla, etc.
* Debe ser hábil en los aspectos humanos
* Debe tener un sentido de responsabilidad individual, aguda conciencia de las necesidades del equipo, atención al detalle, entre otros. Esta responsabilidad va más allá de los aspectos técnicos.

### Responsabilidad y ética

* La ingeniería de software se ejerce en un marco económico, social y legal. La IEEE y ACM detallan estas 4 principios que debe respetar un ingeniero de software:
    * **Confidencialidad:** respetar la confidencialidad de sus empleados y clientes.
    * **Competencia:** no falsificar el nivel de competencia ni aceptar responsabilidades fuera de su capacidad.
    * **Derechos de la propiedad intelectual:** conocer las leyes vigentes sobre las patentes y copyright.
    * **Uso inapropiado de las computadoras:** no utilizar los conocimientos técnicos para un uso indebido de otros sistemas.

# Comunicación

* Al iniciar un proyecto, lo primero que se debe hacer es aprender lo que el usuario quiere, cómo lo quiere, cuándo y por qué.
    * Esto requiere de buena comunicación como base.
* Las necesidades del usuario se llaman **requerimientos**.
* La comunicación suele ser la principal fuente de error en el desarrollo de software.

## Conceptos de comunicación

* **Requerimientos o requisitos:**
    * Condición o capacidad que necesita el usuario para resolver un problema o alcanzar un objetivo.
    * Condición o capacidad que debe satisfacer o poseer un sistema o una componente de un sistema para satisfacer un contrato, un estándar, una especificación u otro documento formalmente impuesto.
    * Representación documentada de una condición o capacidad como en las definiciones anteriores.
* **Stakeholders**:
    * Cualquier persona o grupo que se verá afectado por el sistema, directa o indirectamente.
    * Algunos stakeholders son:
        * Usuarios finales
        * Ingenieros
        * Gerentes
        * Expertos del dominio
* Fuentes de requerimientos
    * Documentación
    * Stakeholders
    * Especificaciones de sistemas similares
* Puntos de vista genéricos de los stakeholders
    * **Interactuadores:** representan a las personas u otros sistemas que interactúan directamente con el sistema. Pueden influir en los requerimientos del sistema de algún modo.
    * **Indirecto:** representan a los stakeholders que no utilizan el sistema ellos mismos pero que influyen en los requerimientos de algún modo.
    * **Dominio:** representan las características y restricciones del dominio que influyen en los requerimientos del sistema.
* Puntos de vista específicos de los stakeholders
    * Los proveedores y receptores de servicios al/del sistema.
    * Los sistemas que deben interactuar.
    * Las regulaciones y estándares a aplicar.
    * Las fuentes de requerimientos.
    * Los puntos de vista de las personas que lo van a desarrollar, administrar y mantener.
    * Puntos de vista del marketing y otros que generan requerimientos sobre las características del sistema.

# Elicitación de requerimientos

## Conceptos generales

* Es el proceso de obtener todos los requerimientos que el cliente tiene para el producto desarrollado.
* Es una actividad principalmente de carácter social
* Los problemas de la comunicación dificultan el proceso. Algunos ejemplos son:
    * Dificultad para expresar claramente las necesidades.
    * No ser conscientes de sus propias necesidades.
    * No entender cómo la tecnología puede ayudar.
    * Miedo a parecer incompetentes por ignorancia tecnológica.
    * No tomar decisiones por no poder prever las  consecuencias, no entender las alternativas o no tener una visión global.
    * Cultura y vocabulario diferentes.
    * Intereses distintos en el sistema a desarrollar.
    * Medios de comunicación inadecuados (diagramas que no entienden los clientes y usuarios).
    * Conflictos personales o políticos.

## Métodos de elicitación

### Métodos discretos

* **Ejemplos**
    * Muestreo de la documentación, formularios y datos ya existentes: incluye cosas como el organigrama, la web actual, el sistema anterior, un documento con los planes a futuro, etc. 
    * Investigación y visitas al lugar: investigar el dominio y buscar soluciones a problemas similares en otra organización.
    * Observación del ambiente de trabajo. Las personas no deberían saber que están siendo observadas para que no cambien su comportamiento
* **Ventaja:** no invaden a las personas
* **Desventaja:** al no interactuar con las personas, no se les puede sacar información. Por eso estos métodos no alcanzan por sí solos, y se deben combinar con métodos interactivos. 

### Métodos interactivos

* La base de estos métodos es hablar con las personas en la organización y escuchar para comprender.
* Ejemplos
    * Cuestionarios
    * Entrevistas
    * Planificación conjunta de requerimientos (JRP o JAD)
    * Lluvia de ideas (*brainstorming*).

#### Cuestionarios

* Es un documento que permite al analista recabar información y opiniones de los encuestados.
* Sirve para:
    * Recolectar hechos de un gran número de personas.
    * Detectar un sentimiento generalizado.
    * Detectar problemas entre usuarios.
    * Cuantificar respuestas.
* **Ventajas**:
    * Respuesta rápida
    * Económicos
    * Anónimos
    * Estructurados de fácil análisis
* **Desventajas**:
    * Número bajo de respuestas
    * Pueden no responder a todas las preguntas
    * Preguntas rígidas
    * No se puede realizar un análisis de lenguaje corporal
    * No se pueden aclarar respuestas incompletas
    * Son difíciles de preparar
* Tipos de preguntas:
    * **Abiertas**: dejan una caja en blanco de texto como posible respuesta. Ejemplo: *Describa los problemas que experimenta en la actualidad con los informes de las salidas*
    * **Cerradas**: limitan las posibles respuestas (preguntas de SI/NO o múltiple choice).
    * Comparación de tipos de preguntas:
| ----------------------       | **Abiertas** | **Cerradas** |
| ---------------------------- | ------------ | ------------ |
| **Velocidad de conclusión**  | Lenta        | Rápida       |
| **Naturaleza exploratoria**  | Alta         | Poca         |
| **Amplitud y profundidad**   | Alta         | Poca         |
| **Facilidad de preparación** | Fácil        | Difícil      |
| **Facilidad de Análisis**    | Difícil      | Fácil        |
* ¿Cuándo usar cuestionarios?
    * Las personas están dispersas geográficamente
    * Diferentes oficinas o ciudades
    * Muchas  personas involucradas 
    * Queremos obtener opiniones generales 
    * Queremos identificar problemas generales


