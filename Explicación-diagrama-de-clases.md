En el diagrama presentado se encuentran clases como Person, GrafoGenealogico, GrafoGeografico, MarcadorPersonalizado, TextoEnMapa, Form1, PersonForm, DistanciasForm, Ayuda, Mapa, ArbolForm y MapaSeleccion, que se clasifican principalmente en formularios de Windows Forms y clases de dominio del sistema.

Clases Principales del proyecto

Person: Es la entidad del sistema que representa a cada individuo en el árbol genealógico. Contiene toda la información personal como nombre identificación, fechas de nacimiento y fallecimiento, ubicación geográfica, y una ruta de fotografía. Gestiona las relaciones familiares a través de listas de hijos, un arreglo de padres y una referencia a la pareja. Sus métodos permiten gestionar relaciones familiares y validar la coherencia temporal de las fechas

GrafoGenealogico: Constituye el núcleo de la lógica del sistema, implementando la estructura del grafo que modela las relaciones familiares. La clase configura parámetros de visualización como espaciado horizontal y vertical, radio de los nodos. Sus operaciones principales incluyen la construcción incremental del árbol mediante la adición de personas, hijos, padres y parejas. Además de funcionalidades para dibujar nodos y conexiones. También proporciona métodos de utilidad para identificar raíces del árbol y operaciones en este

GrafoGeografico: Complementa el sistema gestionando las dimensiones espaciales de las relaciones familiares. Almacena las distancias entre personas en una estructura de diccionario que permite consultas eficientes. Ofrece funcionalidades analíticas para identificar las parejas de personas más cercanas y mas lejanas geográficamente, así como calcular la distancia entre cada nodo.

Componentes para visualización extra:
MarcadorPersonalizado: Extiende la funcionalidad de los marcadores del mapa estándar de Gmap para representar visualmente a las personas en el mapa geográfico. Combina información de la persona con una imagen de perfil y información complementaria.

TextoEnMapa: proporciona la capacidad de anotar geográficamente textualización en el mapa con control sobre fuentes y colores. Esencial para colocar la distancia entre nodos del mapa

Formularios Principales de la Interfaz: 

Form1: actúa como la pantalla principal de la aplicación, gestionando la navegación entre los diferentes módulos manteniendo el estado de la ventana activa actual.

ArbolForm: implementa la interfaz primaria de visualización e interacción con el árbol genealógico. Integra el componente gráfico de renderización del árbol, botones para operaciones como Eliminar, añadir y cambiar. Además de funcionalidades de análisis de componentes.

Mapa: constituye el modulo cartográfico interactivo que muestra geográficamente las personas en sus ubicaciones reales. Combina la visualización de los marcadores personalizados con el análisis de relaciones, permitiendo identificar conexiones familiares en el contexto geográfico.

PersonForm: Implementa un formulario para la gestión de información personal, con validación integrada de datos y soporte para selección de fotografías.

Formularios Secundarios:

MapaSeleccion proporciona una interfaz especializada para la selección interactiva de coordenadas geográficas. 

DistanciasForm presenta análisis cuantitativos de las distancias geográficas entre los miembros de la familia.

Ayuda: integra un sistema organizado de pestañas temáticas que abarcan desde introducciones básicas hasta la resolución de problemas comunes, sirviendo como centro de  de conocimiento accesible dentro de la aplicación