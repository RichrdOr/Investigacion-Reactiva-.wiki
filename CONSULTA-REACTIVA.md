## Manifiesto Reactivo 

El manifiesto reactivo o tambien llamado Reactive Manifesto es el documento en el cual se definen los principios fundamentales de la programacion reactiva, 
el manifiesto reactivo fue creado en el año 2013 por el grupo de desarrolladores liderado por Jonas Boner.

Se trata de un enfoque que se centra en la manipulación de flujos de datos, ya sean finitos o infinitos, de manera asíncrona. En este paradigma, las aplicaciones responden a los cambios mediante la ejecución de eventos. Su principal objetivo es gestionar eficientemente flujos de datos asíncronos, utilizando el patrón de diseño Observer. En los sistemas reactivos, los datos que fluyen continuamente desencadenan eventos, notificando y actualizando objetos según cambios de estado, evitando la necesidad de consultar activamente los cambios. Este enfoque permite que los eventos se realicen de forma asíncrona para que los observadores puedan procesarlos.

Dentro del manifiesto reactivo existe **4 principios**:

**Responsivos:** Los sistemas muestran una capacidad para responder de manera oportuna.

La responsividad se considera fundamental para la usabilidad y utilidad, y va mas alla al implicar la detención rápida y tratamiento efectivo de problemas. Los sistemas responsivos se centran en offrecer tiempos de respuesta rápidos y consistentes, estableciendo límites superiores para garantizar un buen servicio.
Este comportamiento coherente facilita el manejo de errores, construye confianza con el usuario y fomenta una mayor interacción.

**Resilientes:** Los sistemas mantienen su capacidad de respuesta frente a fallas. Esto se aplica no solo a sistemas de misión crítica con alta disponibilidad, sino a cualquier sistema que carezca de resilencia y, por ende, no pueda ser responsivos tras una falla.

La resilencia se logra mediante la recopilación, contención, aislamiento y delegación. Las fallas se contienen dentro de cada componente, aislado y cada uno de los demás y asegurando que las partes del sistema puedan fallar y recuperarse sin comprometer el sistema en conjunto.

La recuperación de cada componente se delega a otro externo, y la alta disponibilidad se garantiza mediante la replicación cuando sea necesario, evitando que el cliente de cada componente tenga que gestionar sus propias fallas.

**Elasticos:** El sistema mantiene su capacidad de respuesta ante variaciones en la carga del trabajo. Los sistemas reactivos pueden adaptarse a cambios en la frecuencia de las peticiones ajustando los recursos asignados para atenderlas.

Esto implica diseños sin puntos de contención o cuellos de botella centralizados, lo que permite fragmentar o recopilar componentes y distribuir las entradas a través de ellos. Estos sistemas también admiten algoritmos predictivos, así como reactivos y de escalabilidad, proporcionando medidas de rendimiento relevantes en tiempo real.

Logran elasticidad de manera rentable en plataformas de bajo costo, ya sea en hadware o software, alfragmentar o replicar componentes según sea necesario.

**Orientado a Mensajes:** Los sistemas reactivos confían en el intercambio asíncronos para establecer límites entre componentes, garantizando bajo acoplamiento, aislamiento, transparencia de ubicacion y proporcionando medios para delegar errores a través de mensajes.

Utilizar explícitamente el intercambio de mensajes ayuda en la gestión de la carga, la elasticidad y el control del flujo, mediante la conformación y monitoreo de las colas en el sistema, así como la aplicación de contrapresión cuando sea necesario. La ubicación transparente de mensajes como medio de comunicación permite que el administración de fallas trabaje con bloques y semánticas consistentes a través de un clúster o dentro de un solo nodo.

La comunicación no bloqueante permite que los receptores consuman recursos solo cuando están activos, reduciendo la sobrecarga del sistema.


## Patrón Observer

El patrón de diseño observer facilita la observación de los cambios en un objeto. En este enfoque, cada modificación que afecta al estado del objeto obsercador activa una notificacion a los observadores, y esta dinámica se conoce como el modelo Publicador-Suscriptor. En particular, el patrón Observer es utilizado en el diseño de interfaces gráficas de usuario(GUI) debido a su capacidad para desvincular los componentes gráficos de las acciones específicas a realizar.

Los elementos clave de este patrón se detallan a continuación:

**1.IObservable (o Sujeto):** Esta interfaz debe ser implementada por todos los objetos que deseen ser observados, definiendo los métodos esenciales a implementar

**2. CencreteObservable (o SujetoConcreto):** Esta clase representa el objeto que dessea ser observado. Implementa la interfaz IObservable y cumple con la implementacion de sus métodos.

**3.IObserver (o Observador):** Interfaz que debe implementar todos los objetos que desean observar los cambios en el objeto observado.

**4. ConcreteObserver (o Observador Concreto):** Clase concreta que está atenta a los cambios en una IObservablr. Hereda de IObserver y debe implementar sus métodos.

En el proceso, ObserverA y ObserverB se registran con el objeto Observable para recibir notificaciones sobre cualquier cambio. Cuando se produce una modificación en el estado del Observer, todos los Observers son notificados de manera simultánea sobre el cambio que ha ocurrido.

### Ventajas y Desventajas de la Programación Reactiva

La programación reactiva ha ganado una creciente popularodad entre los desarroladores de software, convirtiéndose en una herramienta y paradigma de programación en auge. Este enfoque permite que los desarrolladores construir aplicaciones que responden de manera inmediata a los cambios en su entorno.

**VENTAJAS DE LA PROGRAMACIÓN REACTIVA**

**1. Mejora la escabilidad:** La programación reactiva optimiza el uso de recursos y puede escalar eficientemente para manejar un alto volumen de solicitudes.

**2. Alta disponibilidad:** Diseñada para garantizar que los sitemas estén disponibles incluso en períodos de alta demanda.

**3. Eficiencia mejorada:** Evita el desperdicio de recursos, mejorando la eficiencia y reduciendo los costos computacionales.

**4. Simplificación de aplicaciones concurrentes:** Facilita la creación de aplicaciones concurrentes, permitiendo que los desarrolladores se centren en la lógica de negocio en lugar de la gestión de hilos.

**5. Mejora el rendimiento:** Diseñada para minimizar el tiempo de respuesta y mejora el rendimiento, permitiendo respuestas rápidas a las solicitudes del usuaario.

**DESVENTAJAS**

**1.Mayor Complejidad:** Puede ser más comlicada en comparación con otros enfoques, lo que requiere una comprensión más profunda y puede hacer que la corrección de erroes sea más desafiante.

**2.Curva de aprendizaje más pronunciada:** La mayor complejidad conlleva una mayor curva de aprendizaje para los desarrolladores, quienes podrián necesitar más tiempo para familiarizarse con los conceptos antes de empezar a codificar.

**3. Falta de Soporte:** Al ser una tecnología relativamente nueva, la programación reactiva aún carece del mismo nivel de soporte que otros paradigmas más establecidos. Esto puede dificultar la búsqueda de amplia documentación y recursos útiles.

La programación reactiva ofrece beneficios como mayor escalabilidad, eficiencia mejorada y rendimiento superior. Sin embargo, también presenta desafíos como mayor complejidad, una curva de aprendizaje más empinada y una disponibilidad limitada de recursos de apoyo.

#### FRAMEWORKS REACTIVOS

Existen varios frameworks reaactivos que se utilizan en diversos lenguajes de programación mediantes los cuales se puede dar la programacion reactiva:

* RxJava/RxKotlin/RxSwift/Rx.NET (Reactive Extensions): Estos frameworks están diseñados para la programación reactiva en Java, Kotlin, Swift y .NET, respectivamente. Ofrecen una interfaz común para la programación reactiva en varios lenguajes.

* ReactiveX (RxJS): La versión de Reactive Extensions para JavaScript, se emplea en la programación reactiva en el lado del cliente, especialmente en aplicaciones web.

* Spring Reactor: Un framework reactivo para Java, utilizado para construir aplicaciones reactivas en la plataforma Spring.

* Akka: Un toolkit y framework de actores para desarrollar sistemas concurrentes y distribuidos. Aunque está escrito en Scala, se puede utilizar también con Java.

* Vert.x: Un toolkit para desarrollar aplicaciones reactivas en la JVM. Es compatible con varios lenguajes, como Java, Kotlin, Groovy y JavaScript.

* Erlang/OTP: Erlang es un lenguaje de programación, y OTP (Open Telecom Platform) es su framework, diseñado para construir sistemas concurrentes y distribuidos altamente escalables.

* Meteor: Un framework completo para construir aplicaciones web reactivas utilizando JavaScript.

* Angular (con el uso de RxJS): Angular, un framework de desarrollo de aplicaciones web desarrollado por Google, utiliza RxJS para la programación reactiva.

* Reactor (Proyecto Reactor): Un proyecto de la Fundación Spring que ofrece un conjunto de API para la programación reactiva en Java.

* Play Framework: Un framework web y de aplicaciones en tiempo real para Java y Scala que utiliza el modelo de concurrencia basado en Akka.

Los frameworks reactivos son esenciales en el desarrollo de software moderno, facilitando la creación de aplicaciones eficientes y escalables. Estos frameworks permiten gestionar la complejidad y mejorar la exeriencia del usuario al proporcionar un enfoque reactivo. La programación reactiva junto a estos frameworks son son importantes en el mundo de la programación para la creación de sistemas y aplicaciones.

##### OPERADORES EN LA PROGRAMACION REACTIVA #####

Dentro de la programación reactiva,los operadores son funciones especializadas que permiten manipular y transformar secuencias de eventos asíncronos, conocidos como observables. Estas operaciones incluyen filtrado, transformación y combinación de datos, que dan un enfoque declarativo y potente para manejar flujos de información en tiempo real.

Los operadores son clave para la construir aplicaciones más eficientes y mantenibles al facilitar la composicion y manipulación intuitiva de datos reactivos.

Los operadores mas reconocidos son:

Operadores de Creación: Incluyen funciones como "create()", que transforman una función "onSubcription" en un Observable, "of()", que convierte una lista de argumentos en una secuencia observable, y "from()", que crea un Observable a partir de una matriz u objeto interable.

Operadores de transformación: Destaca "map()", que transforma cada elemento de la secuencia Observable, similar a la función "map" de Array.

Operadores de filtrado: Se presenta filter() que permite seleccionar elementos de una colección que cumplan una condición específica..

Operadores de combinación: El operador merge() es relevante ya que se suscribe a todas las entradas y reenvía todos los valores de los observables de entrada y salida, sin realizar transformaciones. La salida observable se complementa cuando los observables de entrada se han completado.
