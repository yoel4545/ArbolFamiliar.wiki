<img width="571" height="431" alt="image" src="https://github.com/user-attachments/assets/4b779c62-63b8-4dfd-99d1-0317de88e189" />


Figura 1. Diagrama de arquitectura del sistema Árbol Familiar

En la figura 1 se presenta una representación visual más clara de lo que sería la arquitectura de nuestro proyecto, el cual contiene 3 capas dentro del espacio ArbolFamiliar y una capa en ArbolFamiliar.Tests.

***

En ArbolFamiliar podemos encontrar la capa de la interfaz gráfica (GUI), allí es donde el usuario llega a envolverse con el código de manera abstracta, la interfaz es un portal que conecta a el código con el usuario mediante cada interacción con la pantalla, cada movimiento o acción tomada en la interfaz llama a la lógica escondida detrás de el monitor, entre las líneas de código que mantienen el programa funcionando y después de que se ejecutase el comando necesario según el mensaje que envió la GUI, esta se actualizara siguiendo los nuevos lineamientos que dicten la lógica. En nuestro proyecto nuestra GUI esta conformada por formularios, tales como arbolForm que muestra el árbol genealógico dentro de la aplicación, tenemos a Mapa, es el formulario encargado de inicializar el mapa y mostrar la distancia de los familiares, pero en los formularios también podemos además de solo visualizar información editarla mediante por ejemplo el PersonForm por donde se recolectan los datos de los familiares. Gracias a estos componentes el usuario llega a interactuar y a recibir cambios y respuestas en tiempo real de la GUI.

En nuestro proyecto, la GUI está conformada por varios formularios que permiten visualizar, editar, navegar y analizar la información genealógica y geográfica.

Uno de los principales formularios es arbolForm, que muestra el árbol genealógico dentro de la aplicación. Aquí el usuario puede moverse libremente por el árbol con clic y arrastre, aplicar zoom con la rueda del mouse, y seleccionar personas haciendo clic en sus nodos. Al seleccionar una persona, se actualiza el panel lateral con su información, incluyendo nombre, edad, fechas, hijos y coordenadas. Este panel también contiene botones como “Agregar Hijo”, “Agregar Padre”, “Agregar Pareja”, “Eliminar”, “Cambiar Información” y “Centrar Vista”, que permiten modificar la estructura familiar en tiempo real. Además, se muestra la foto de perfil de la persona con un marco decorativo, reforzando la experiencia visual.

Tenemos también el formulario Mapa, encargado de inicializar el mapa y mostrar la distancia entre los familiares. Este mapa interactivo, construido con GMap.NET, despliega marcadores personalizados con fotos, líneas que conectan a los familiares y textos que indican distancias significativas. Al hacer clic en un marcador, se abre una ventana con todas las distancias desde esa persona hacia los demás. Además, el botón “Ver estadísticas” permite calcular el par más cercano, el más lejano y la distancia promedio entre todos los familiares.

Pero en los formularios también podemos, además de solo visualizar información, editarla. Por ejemplo, el PersonForm es el formulario por donde se recolectan los datos de los familiares. Aquí el usuario puede ingresar nombre, cédula, fechas, estado (vivo o fallecido), coordenadas geográficas y fotografía. 

Cuando el usuario desea asignar coordenadas geográficas a una persona, se abre el formulario MapaSeleccion, que permite hacer clic en el mapa para seleccionar una ubicación. Una vez confirmada, la latitud y longitud se transfieren al formulario de edición.

Además, contamos con el formulario DistanciasForm, que aparece cuando se hace clic en un marcador del mapa. Este muestra información básica de la persona y una lista con distancias hacia todos los demás familiares.

Para asistir al usuario , existe el formulario Ayuda, que contiene un centro de asistencia con varias pestañas: Introducción, Árbol Genealógico, Mapa Interactivo, Consejos y Problemas Comunes. Cada pestaña tiene contenido explicativo que guía al usuario paso a paso.

Finalmente, la pantalla principal del sistema es Form1, que actúa como menú inicial. Contiene varios botones visuales que permiten abrir el árbol genealógico, el mapa o el centro de ayuda. También incluye un botón para salir de la aplicación. 

***


En la capa de la lógica del sistema, está el corazón del proyecto donde se procesan las reglas y algoritmos que mantienen funcionando la aplicación. Cada interacción percibida desde la GUI llega hasta esta capa, donde se interpreta y se ejecuta la acción solicitada. 

El GrafoGenealogico es el encargado de gestionar la ascendencia y descendencia entre personas, permitiendo agregar hijos, padres y parejas, y administrando la eliminación de integrantes bajo distintas condiciones. Además, calcula las posiciones de los nodos en el árbol genealógico, organizando niveles y relaciones para que la representación visual sea clara y ordenada.

Por otro lado, el GrafoGeografico se ocupa de las relaciones espaciales entre familiares. A partir de las coordenadas de cada persona, calcula las distancias usando la fórmula de Haversine, construye un grafo con todas las conexiones posibles y permite obtener estadísticas como el par más cercano, el más lejano y la distancia promedio entre todos los integrantes. Este cálculo es la base que alimenta el mapa interactivo, ofreciendo al usuario una visión geográfica de su familia.

La clase Person representa a cada integrante con sus atributos básicos: nombre, cédula, fechas de nacimiento y fallecimiento, fotografía y coordenadas geográficas. Además, administra las relaciones familiares —hijos, padres y pareja con validaciones que garantizan coherencia en edades y fechas. Cada persona es un nodo completo, con identidad propia y datos que se integran tanto en el grafo genealógico como en el geográfico.

Complementando estas estructuras, componentes como el MarcadorPersonalizado y el TextoEnMapa enriquecen la representación visual. El primero convierte a cada persona en un marcador dentro del mapa, mostrando su fotografía y datos básicos, mientras que el segundo despliega directamente sobre el mapa las distancias en kilómetros entre familiares, reforzando la claridad de las conexiones.

***

La ultima capa de Árbol Familiar, Servicios, no es una capa que tenga relación directa a la lógica del sistema, pero esta sí brinda recursos que permiten a la aplicación su correcta ejecución. En nuestro proyecto, el servicio principal es GMap.NET.WindowsForm, que nos brinda la capacidad de desplegar mapas interactivos y ubicar a los familiares en coordenadas reales dentro de un mapa mundial virtual. Gracias a esta capa, la aplicación logra llevar  más allá sus capacidades, ofreciendo al usuario una experiencia enriquecedora con mapas dinámicos y un entorno configurado para soportar grandes volúmenes de información.

***


En ArbolFamiliar.Tests, se hace uso de MSTest Adapter y MSTest.TestFramework. esta capa tienen como objetivo garantizar la eficacia de la capa de lógica, validando que las relaciones familiares, los cálculos geográficos y la consistencia de los datos personales funcionen correctamente. La lista de los casos evaluados esta conformada por pruebas como: La correcta asignación de hijos y padres, la relación bidireccional entre parejas, la eliminación de personas del grafo genealógico, el cálculo de distancias y promedios en el GrafoGegrafico, así como la verificación de edades y fechas válidas en los objetos Person. Gracias a este bloque, el sistema asegura que el algoritmo responda de manera precisa y coherente, permitiendo al desarrollador avanzar con certeza de que su proyecto no va a fallar en un futuro, con la verificación de las pruebas.