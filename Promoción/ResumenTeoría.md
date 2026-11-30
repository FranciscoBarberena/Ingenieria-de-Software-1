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
    * Investigación y visitas al lugar: investigar el dominio y buscar soluciones a problemas similares en otra organización o en internet.
    * Observación del ambiente de trabajo. Las personas no deberían saber que están siendo observadas para que no cambien su comportamiento
        * **Ventajas**: datos confiables, el analista puede ver exactamente lo que se hace, análisis de disposiciones físicas del lugar, económica
        * **Desventajas**: la gente se siente incómoda siendo observada, algunas actividades pueden realizarse en horarios incómodos, las tareas pueden sufrir interrupciones. 
* **Ventaja:** no invaden a las personas
* **Desventaja:** al no interactuar con las personas, no se les puede sacar información. Por eso estos métodos no alcanzan por sí solos, y se deben combinar con métodos interactivos. 

### Métodos interactivos

* La base de estos métodos es hablar con las personas en la organización y escuchar para comprender.
* Ejemplos
    * Cuestionarios
    * Entrevistas
    * Planificación conjunta de requerimientos (JRP o JAD)
    * Lluvia de ideas (*brainstorming*).

## Ejemplos de métodos interactivos

### Cuestionarios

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
    * Muchas personas involucradas 
    * Queremos obtener opiniones y problemas generales
* Tipo de información obtenida:
    * **Actitud**: lo que las personas dicen que creen.
    * **Creencias**: lo que las personas creen de verdad.
    * **Comportamiento**: lo que realmente hacen.
    * **Características** de las personas o cosas.

### Entrevistas

* **Ventajas**
    * El entrevistado se siente incluido en el proyecto.
    * Es posible obtener feedback del entrevistado
    * Es posible adaptar las preguntas de acuerdo al entrevistado
    * Se obtiene información no verbal a través del lenguaje corporal del entrevistado
* **Desventajas**
    * Costosas en tiempo y recursos humanos
    * Requieren una alta habilidad del entrevistador
    * No aplicable a distancia*
        * `* en tiempos modernos ya no es tan así`

### Tipos de preguntas

* **Abiertas**: permite al entrevistado responder de cualquier manera
* **Cerradas**: las respuestas posibles son directas, cortas o de selección específica.
* **Sondeo**: permite obtener más detalles sobre un tema puntual "Podrías dar detalles sobre...?"

### Tipos de entrevistas

#### Según su estructura

* Estructuradas (cerradas):
    * El encuestador tiene un conjunto específico de preguntas para hacerle al entrevistado.
    * Se dirige al usuario sobre un requerimiento puntual.
    * No permite adquirir un amplio conocimiento del dominio.
* No estructuradas (abiertas):
    * El encuestador lleva a un tema en general.
    * Sin preparación de preguntas específicas.
    * Iniciar con preguntas que no dependen del contexto, para conocer el problema, la gente involucrada, etc.

#### Según el tipo de preguntas

* **Entrevista piramidal:** se empieza con preguntas cerradas y se termina con abiertas
* **Entrevista embudo**: se empieza con preguntas abiertas y se termina con cerradas
* **Diamante**: primero una piramidal y luego un embudo

### Información obtenida

* Opiniones
* Objetivos (cosas a resolver)
* Procedimientos informales
* Sentimientos

### Kendall y whitney (?????)

## Planeación conjunta de requerimientos (JRP/JAD)

* Es un proceso en el que se realizan reuniones de grupo altamente estructuradas con el propósito de analizar problemas y definir requerimientos.
* Roles que participan:
    * **Patrocinador**: responsable del proyecto que toma las decisiones finales. Tiene autoridad sobre los participantes.
    * **Usuarios y gerentes**: los usuarios comunican los requerimientos y los gerentes los aprueban
    * **Facilitador**: dirige las sesiones. Sirve como guía
    * **Equipos de IT**: escuchan y toman nota de los requerimientos
    * **Secretarios**: llevan el registro de la sesión y publican los resultados realizados
* **Ventajas**
    * Ahorra tiempo
    * Involucra a los usuarios
    * Desarrollos creativos
* **Desventajas**
    * Es difícil coordinar los horarios de todos
    * Requiere de alto entrenamiento

### Brainstorming

* La lluvia de ideas es una técnica para generar ideas al alentar a los participantes para que ofrezcan tantas ideas como sea posible, en un corto tiempo, sin ningún análisis, hasta que se hayan agotado las ideas.
* Principios en los que se basa:
    * Mientras más ideas, mejor
    * Suelen surgir mejores ideas en grupo que de manera individual
    * Las buenas ideas se contagian
    * A veces las mejores ideas aparecen tarde
* Incluye a los usuarios
* Sus fases son:
    * Descubrir hechos
    * Producir ideas
    * Descubrir soluciones finales
* Características
    * Resuelve la falta de consenso entre usuarios
    * Ayuda a entender el dominio del problema
    * Encara la dificultad del usuario para transmitir
    * Ayuda a entender al usuario y al analista

# Especificación de requerimientos

* Es el proceso de definir y documentar de manera clara las necesidades, funcionalidades y características que debe cumplir un sistema para satisfacer las expectativas del cliente.
* Objetivos
    * Definir casos de prueba
    * Indicar a los diseñadores cómo va a ser el sistema
    * Permitir que los desarrolladores comuniquen al cliente cómo va a ser el sistema
* Propiedades de los requerimientos:
    * **Necesario**: su omisión provoca una deficiencia
    * **Conciso**: fácil de leer y entender
    * **Completo**: no necesita ampliarse (atómico)
    * **Consistente**: no contradictorio con otro requisito
    * **Verificable**: puede testearse a través de pruebas
* Existe un documento que reúne todos los requerimientos (SRS)
* Usuarios de una documentación de requerimientos:
    * Clientes
    * Administradores: realizan una cotización del sistema y su desarrollo
    * Ingenieros del sistema: usan los requerimientos para ver qué sistema debe desarrollarse
    * Ingenieros de prueba del sistema: usan los requerimientos para desarrollar los casos de prueba de validación
    * Ingenieros de mantenimiento del sistema: usan los requerimientos para comprender el sistema y las relaciones entre sus componentes

## Tipos de especificación

### Estáticas en el tiempo

* Se describe el sistema a través de las entidades u objetos, sus atributos y sus relaciones con otros. No describe cómo las relaciones cambian con el tiempo. 
* Cuando el tiempo no es un factor mayor en la operación del sistema, es una descripción útil y adecuada.

### Dinámicas 

* Se considera un sistema en función de los cambios que ocurren a lo largo del tiempo.
* Se considera que el sistema está en un estado particular hasta que un estímulo lo obliga a cambiar su estado.
* **Ejemplos**: Redes de Petri, DTE, tablas de decisión.

# Requerimientos

## Tipos de requerimientos

### Requerimientos funcionales

* Describen una interacción entre el sistema y su ambiente. Cómo debe comportarse el sistema ante determinado estímulo.
* Describen lo que el sistema debe hacer, o incluso cómo NO debe comportarse.
* Describen con detalle la funcionalidad de este.
* Son independientes de la implementación de la solución.
* Se pueden expresar de distintas formas.

### Requerimientos no funcionales

* Describen una restricción sobre el sistema que limita nuestras elecciones en la construcción de una solución al problema.
* Pueden ser:
    * Requerimientos del producto (usabilidad, eficiencia, rendimiento, espacio, fiabilidad, portabilidad)
    * Requerimientos organizacionales (entrega, implementación, estándares)
    * Requerimientos externos (leyes, ética, seguridad, privacidad)
* Se pueden expresar de forma comprobable o de forma general. Cada requerimiento no funcional se puede asociar a una medida cuantificable (ej: eficiencia → transacciones/segundo)

## Ingeniería de requerimientos

* Es el proceso por el cual se transforman los requisitos del cliente obtenidos en la elicitación a una documento de especificación (SRS).
* La especificación debe ser:
    * Precisa
    * No ambigua
    * Consistente
    * Completa
* Teóricamente es un proceso secuencial, pero en la práctica es un proceso iterativo donde las actividades se entrelazan (espiral)

### Estudio de viabilidad

* Es el primer paso de la ingeniería de requerimientos
* Consiste en, basándose en una descripción del sistema, concluir si conviene realizarlo o no.
* Revisa si:
    * El sistema contribuye a los objetivos de la organización
    * El sistema se puede implementar con la tecnología disponible
    * El sistema se puede implementar con las restricciones de costo y tiempo
    * El sistema se puede integrar con los otros de la organización
* Se hace un informe con la respuesta final sobre si se debe continuar el desarrollo o no.

### Verificación y validación de requerimientos

* **Verificación**: se evalúa si el software cumple con los detallado en la especificación de requerimientos
* **Validación**: se evalúa si el software cumple con lo que realmente quiere el cliente, ya que quizás hubo un error en la elicitación o especificación. Requiere la participación activa del cliente.
* No alcanza con solo validar al final del desarrollo. Mientras más tarde se detectan errores, más cuesta corregirlos. Incluso se puede validar en la etapa de especificación, antes de comenzar a escribir el código.
* Técnicas de validación
    * **Informales**: Los desarrolladores deben tratar los requerimientos con tantos stakeholders como sea posible.
    * **Formales**: El equipo de desarrollo debe conducir al cliente, explicándole las implicaciones de cada requerimiento.
    * Se pueden construir prototipos y casos de prueba

# Historias de Usuario

* Una historia de usuario es una descripción corta y simple de un requerimiento funcional de un sistema, que se escribe en lenguaje común del usuario y desde su perspectiva.
* Se usan en metodologías ágiles

## Características

* Independientes entre sí
* Negociables
* Valoradas por los clientes y usuarios
* Estimables en tiempo
    * Debería ser entre 10 horas y 2 semanas. Si es más largo, debería considerarse su división.
* Pequeñas ---> Debería poder escribirse en un post-it
* Verificables

## Criterios de aceptación

* Los criterios de aceptación son los criterios mediante los cuales se puede determinar si el trabajo de una HU está realizado o no.
* Deberían escribirlos los clientes
* Si hay más de 4, se debe considerar su división

## Ventajas

* Cada HU se puede implementar en poco tiempo
* Necesitan poco mantenimiento
* Mantienen una relación cercana con el cliente
* Permite dividir el proyecto en pequeñas entregas
* Permite estimar el esfuerzo del desarrollo
* Son fáciles de cambiar si los requisitos cambian

## Limitaciones

* Sin criterios de aceptación pueden quedar abiertas a distintas interpretaciones, haciendo difícil utilizarlas como base para un contrato.
* Se requiere un contacto permanente con el cliente
* Difíciles de escalar para grandes proyectos
* Requieren desarrolladores competentes.

## Épicas

* Se denomina Épica a un conjunto de Historias de Usuario que se agrupan por algún denominador común.
* Es un objetivo al que nos aproximamos y que esperamos alcanzar algún día. No es una funcionalidad por sí misma

### Características de las épicas

* Las épicas suelen abarcar varios equipos de desarrollo.
* Una épica sirve para estructurar los temas e iniciativas (objetivos).
* Los clientes determinan si eliminan o añaden historias dentro de cada épica.
* Las épicas también sirven para dar flexibilidad y agilidad al proyecto.

# Redes de Petri

* Se usan para modelar sistemas con alta concurrencia y paralelismo (sistemas en tiempo real).
* Utiliza conceptos como
    * Sincronización: Para que varios procesos colaboren en la solución de un problema es necesario que compartan información y recursos, pero esto debe ser controlado para asegurar la integridad y correcta operación del sistema.
    * Paralelismo (múltiples líneas de producción que trabajan a la vez)
    * Exclusión mutua
    * Condición de bloqueo (**deadlock**). Se deben evitar.

# Casos de Uso

* Modelan requerimientos funcionales.

## Beneficios

* Descompone el alcance del sistema en piezas más manejables.
* Medio de comunicación con los usuarios.
* Utiliza lenguaje común y fácil de entender por las partes.
* Permite estimar el alcance del proyecto y el esfuerzo a realizar.
* Define una línea base para la definición de los planes de prueba.
* Define una línea base para toda la documentación del sistema.
* Proporciona una herramienta para el seguimiento de los requisitos.

## Componentes

* Tiene un diagrama gráfico y una narración (escenarios), que describe la interacción entre el actor y el sistema

### Diagrama

* Actores:
    * Inician los CU
    * Representa un papel desempeñado por un usuario que interactúa con el sistema (rol)
    * Puede ser una persona, sistema externo o dispositivo externo que dispare un evento (sensor, reloj).
* Relaciones:
    * Asociaciones: relación entre un actor y un CU en el que interactúan entre sí
    * Extends: un CU extensión es aquel que es iniciado por otro CU.
    * Uses: cuando 2 casos de uso tienen una parte en común, esa parte se extrae como un nuevo CU. Los 2 originales "usan" el extraído
    * Herencia: relación entre 2 actores que hace que uno herede las funcionalidades (CU con los que interactúa) del otro

## Proceso de modelado

* Identificar los actores
* Identificar los CU
* Construir el diagrama
* Realizar los escenarios

## Características

* Debe representar una funcionalidad concreta.
* Debe haber más de un paso por CU.
* Solo se usan condicionales para excepciones.
* Las precondiciones nunca se ponen como pasos, ni siquiera en los cursos alternos.
* Los uses deben ser accedidos por al menos 2 CU.

# Diagrama de transición de estados

## Máquinas de estado finito

* Describe al sistema como un conjunto de estados donde el sistema reacciona a ciertos eventos posibles (externos o internos).
* Se puede definir como un 5-tupla (S,Σ,T,s,A)
    * Σ: alfabeto
    * S: conjunto de estados
    * T: transiciones
    * s: estado inicial
    * A: estados finales

## Construcción de un DTE

* Identificar los estados
* Si hay un estado complejo, explotarlo
* Identificar el estado inicial, y de ahí los eventos a otros estados
* Identificar condiciones y acciones de los eventos
* Verificar **consistencia**
    * Se han definido todos los estados
    * Se pueden alcanzar todos los estados
    * Se puede salir de todos los estados
    * En cada estado, el sistema responde a todas las condiciones posibles (normales y anormales)

## Ventajas

* Mejora la comprensión de cómo el sistema reacciona a estímulos
* Previene errores. En la etapa de diseño, ayuda a encontrar fallos de lógica y caminos que no deberían existir
* Valida el diseño confirmando que todos los requisitos estén cubiertos y sean coherentes
* Proporciona un plan para casos de prueba, que serían las transiciones de un estado a otro.

## Desventajas

* Pueden escalar rápidamente y hacerse complejos.
* Con un DTE se modela un único objeto o componente. Para modelar un sistema entero, se necesitan muchos DTE
* No modela la concurrencia

## ¿Cuándo usar DTE?

* **Sistemas de tiempo real:** cuando el software está impulsado por eventos externos, como un sistema de control para una máquina o un dispositivo.
* **Modelado del comportamiento de la interfaz de usuario:** para aplicaciones con interfaces de usuario complejas, un DTE puede mostrar cómo la pantalla o un componente de la interfaz cambia en respuesta a las acciones del usuario.
* **Sistemas con un número finito de estados:** cuando el componente de software puede estar en un número limitado de estados bien definidos (por ejemplo, una válvula que puede estar "abierta" o "cerrada").
* **Diseño de algoritmos de control:** en el diseño de software para sistemas de control, donde el estado actual del sistema determina su próximo comportamiento.

# Tablas de decisión

* Son tablas formadas por condiciones y acciones.
* Las condiciones son proposiciones atómicas que toman V o F. Hay N condiciones en la tabla
* Las acciones son los posibles cursos de actividades a realizar según las condiciones dadas.
* Una regla es una combinación entre unas condiciones y acciones. Hay 2^N reglas. Una regla podría decir: si **X** condiciones son verdaderas, realizar **Y** acciones.
* Se deben eliminar situaciones inconsistentes. Si una condición es "es menor de 18 años" y otra es "es mayor a 65 años", sería una situación inconsistente que ambas condiciones sean verdaderas.
* Toda regla debe tener al menos una acción. Si no la tiene, se agrega una acción del estilo "no hace nada".

## Simplificaciones

* Imaginemos 2 condiciones: `cond_A` y `cond_B`
* Imaginemos 2 acciones: `acc_a` y `acc_B`
* Si nuestra tabla nos dice:
    * `cond_A` Verdadera y `cond_B` verdadera --->> se realizan `acc_a` y `acc_b`
    * `cond_A` Falsa y `cond_B` verdadera --->> se realizan `acc_a` y `acc_b` (MISMO RESULTADO)
    * Podemos inferir que el valor de la condición A no importa para determinar el curso de acción. Con solo saber que la condición B es verdadera, ya sabemos que se van a realizar las acciones A y B. Como el valor de A es irrelevante, se pone su valor como un guión, indicando que puede ser V o F.
* Todas las reducciones se realizan de a pares.

## Tipos de especificaciones

* **Especificaciones completas:** aquellas que determinan acciones (una o varias) para todas las reglas posibles.
* **Especificaciones redundantes:** aquellas que marcan, para reglas que determinan las mismas condiciones, acciones iguales.
* **Especificaciones contradictorias:** aquellas que especifican, para reglas que determinan las mismas condiciones, acciones distintas.

# Análisis estructurado

* Usa un diagrama de flujo de datos (DFD), que hace énfasis en el procesamiento de datos conforme estos pasan por distintos procesos.
* No incluye detalles sobre la implementación.
* También llamado diagrama de burbujas.

## Elementos del diagrama

### Entidad externa 

* Se representa con un rectángulo.
* Representa un elemento del sistema u otro sistema que produce información para ser transformada por el software o recibe información producida por el software.

### Proceso

* Se representa con un círculo o burbuja.
* Es una transformación que se le aplica a la información.

### Flujo

* Se representa con una flecha unidireccional.
* Representa un flujo para uno o más elementos de datos (objetos de dato).
* Unen los otros elementos.

### Almacén de datos

* Se representa con un rectángulo abierto del lado izquierdo y derecho.
* Es un repositorio o lugar donde se almacenan datos en reposo dentro del sistema.

## Diccionario de datos

* Listado organizado sin ambigüedad de todos los datos pertinentes al sistema.
* Un dato debe contener Tipo, Nombre y Descripción.

### Características

* Permite revisar consistencia.
* Representa el contenido de la información.
* Define el significado de los flujos y los almacenes.

## Desarrollo del diagrama

* Se redacta la lista de actividades (eventos) de la organización para identificar entidades, flujos, procesos y almacenes.
* Se hace un diagrama de contexto, que muestra el sistema de la manera más amplia posible
* Se realiza un diagrama de nivel 0, que amplía el diagrama de contexto. Mantiene sus entradas y salidas, pero agrega almacenes de datos, flujos y hasta 9 procesos
* Se pueden realizar diagramas de N niveles, cada vez entrando más en detalle.
    * Las entradas y salidas del proceso padre permanecen, sin embargo, pueden aparecer nuevos almacenes de datos y nuevos flujos.
* Al entrar más en detalle, un proceso puede descomponerse en varias funcionalidades. A esto se le llama nivelación descendente. Es lo opuesto a la nivelación ascendente, que toma procesos que comparten algún criterio y los agrupa.

# Modelos de procesos de software

* Un proceso de software es un conjunto de actividades y resultados asociados que producen un producto de software.
* Consiste en las siguientes etapas:
    * Especificación
    * Desarrollo
    * Validación
    * Evolución (mantenimiento)
* Un modelo de proceso de software es un marco de referencia que contiene toda la información necesaria sobre cómo se hizo el software en cuestión. Esto incluye todas las etapas mencionadas previamente.
* Los siguientes términos significan lo mismo: modelo de proceso, paradigma de software, ciclo de vida del software.

## Características

* Establece todas las actividades
* Utiliza recursos, está sujeto a restricciones y genera productos intermedios y finales.
* Puede estar compuesto por subprocesos.
* Cada actividad tiene entradas y salidas definidas.
* Las actividades se organizan en una secuencia.
* Existen principios que orientan sobre las metas de cada actividad.
* Las restricciones pueden aplicarse a una actividad, recurso o producto.

## Modelos prescrptivos y descriptivos

* Modelos prescriptivos: prescriben una manera en la que se debería realizar el proceso de software. Detallan todas las actividades relacionadas a la ingeniería de software (tareas, aseguramiento de calidad, mecanismos de control, etc), y cómo se relacionan todas estas entre sí
* Modelos descriptivos: describen cómo se llevó a cabo realmente el proceso de software.
* Idealmente, ambos procesos deberían ser iguales

## Modelos tradicionales

* Formados por un conjunto de fases o actividades en las que no se tiene en cuenta la naturaleza evolutiva del software.

### Modelo en cascada

* Las etapas mencionadas se representan como una cascada.
* No se puede comenzar una etapa hasta no terminar su anterior.
* Útil para diagramar lo que se necesita hacer, es fácil de explicar y entender.

#### Dificultades

* No existen resultados concretos hasta que todo esté terminado.
* Las fallas más triviales se encuentran al comienzo del período de prueba y las más graves al final.
* La eliminación de fallas suele ser extremadamente difícil durante las últimas etapas de prueba del sistema.
* Deriva del mundo del hardware y presenta una visión de manufactura sobre el desarrollo de software.
* La necesidad de pruebas aumenta exponencialmente durante las etapas finales.
* "CONGELAR" una fase es poco realista.
* Existen errores, cambios de parecer, cambios en el ambiente.
    
#### Variante con prototipos

* En las primeras etapas, se realizan prototipos del análisis de requerimientos, diseño del sistema y diseño del programa, lo que permite retroceder entre estas etapas.

### Modelo en V

* Demuestra cómo se relacionan las actividades de prueba (lado derecho de la V) con las de análisis y diseño (lado izquierdo de la V).
* La vinculación entre los lados derecho e izquierdo implica que, si se encuentran problemas durante la verificación y validación, entonces el lado izquierdo de la V puede ser ejecutado nuevamente para solucionar el problema. Esto soluciona el problema de congelación de fases del modelo en cascada.

### Modelo basado en prototipos

* Un prototipo es un producto parcialmente desarrollado que permite que clientes y desarrolladores examinen algunos aspectos del sistema propuesto, y decidan si éste es adecuado o correcto para el producto terminado.
* Estos prototipos pueden ser evolutivos o descartables

#### Prototipos evolutivos

* Se construye rápidamente el sistema, o una de sus partes, para comprender y aclarar conceptos entre el desarrollador, cliente y usuario.

#### Prototipos descartables

* No tienen funcionalidad
* Se utilizan herramientas de modelado, como por ejemplo los casos de uso, o incluso un PowerPoint.

#### Requisitos para usar prototipos

* Debe ser un sistema con el que se pueda experimentar.
* Debe ser comparativamente barato (< 10%).
* Debe desarrollarse rápidamente.
* Énfasis en la interfaz de usuario.
* Equipo de desarrollo reducido.
* Herramientas y lenguajes adecuados.

## Procesos evolutivos

* Son modelos que se adaptan a la evolución que sufren los requisitos del sistema en función del tiempo. Solucionan uno de los principales problemas de los modelos tradicionales

### Por fases

* Se desarrolla el sistema de tal manera que puede ser entregado en piezas. Esto implica que existen dos sistemas funcionando en paralelo: el sistema operacional y el sistema en desarrollo.

#### Incremental

* Se entrega un subsistema de una funcionalidad, luego otro de otra funcionalidad, etc.

#### Iterativo

* Se entrega el sistema completo desde un principio, pero se le van agregando cosas en cada subsecuente entrega

### En espiral (Bohem)

* Es iterativo
* Cada "vuelta" o ciclo de la espiral tiene la siguiente secuencia:
    * Establecimiento de objetivos. Se identifican restricciones, se traza un plan de gestión, se identifican riesgos.
    * Valoración y reducción de riesgo. Se analiza cada riesgo identificado y se determinan acciones.
    * Desarrollo y validación. Se determina el modelo de desarrollo.
    * Planeación. El proyecto se revisa y se toman decisiones para la siguiente fase.
* Elimina errores y alternativas no atractivas al comienzo, para ahorrar tiempo.
* Cada ciclo se completa con una revisión que incluye todo el ciclo anterior y el plan para el siguiente.
* Permite iteraciones, vuelta atrás y finalizaciones rápidas.
* Incorpora objetivos de calidad
* El hecho de que incorpora gestión de riesgos es una de sus principales características.
