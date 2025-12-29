El proceso es: datos limpios → modelo dimensional sólido → visuales orientados a decisiones. El foco nunca está en Power BI como herramienta, sino en contar una historia clara de negocio en el menor tiempo posible.

Primero parto de un enfoque claro: necesito responder preguntas ejecutivas de negocio, no “mostrar datos”. Por eso arranco desde un modelo dimensional sencillo (esquema en estrella) y termino en un informe visual, limpio y entendible para dirección.


definición del objetivo
Mi jefe quiere un resumen ejecutivo de ventas recientes en . Las preguntas clave son:
– qué día de febrero de 2019 se vendió más
– en qué países o regiones va mejor la empresa
– en qué categorías de producto y tipos de reventa conviene seguir invirtiendo


Todo el informe se diseña para responder exactamente a eso, sin elementos innecesarios.


carga de datos
Abro Power BI Desktop y cargo el archivo Excel  Sales. En el navegador elijo transformar los datos, no cargarlos directamente, porque quiero asegurar calidad y consistencia antes de modelar.


preparación y limpieza
En Power Query reviso y ajusto los tipos de datos de todas las columnas (enteros, decimales, fechas, porcentajes). Esto es clave para evitar errores posteriores en cálculos y visualizaciones.
Cuando todo está correcto, cierro y aplico los cambios.


modelado dimensional
Paso a la vista de modelo y reviso el esquema. Identifico claramente la tabla de hechos (Ventas) y las tablas de dimensiones (Fecha, Cliente, Producto, Revendedor, Territorio).
Creo las relaciones faltantes, especialmente entre Ventas y Fecha, usando DateKey con OrderDate, DueDate y ShipDate. Dejo una relación activa y las otras inactivas, entendiendo cómo Power BI maneja el contexto temporal.


optimización del modelo
Oculto todas las columnas técnicas de clave (Key) para que el modelo sea más limpio y fácil de usar en el informe.
Luego creo jerarquías lógicas (geografía, fiscal, productos, territorios), lo que facilita el análisis y la navegación sin necesidad de cálculos complejos.
Renombro tablas para que tengan nombres claros y de negocio.


valor agregado con DAX (opcional)
Si quiero ir un paso más allá, creo una medida en DAX para analizar ventas por fecha de vencimiento usando USERELATIONSHIP. Esto demuestra control del modelo y del contexto de cálculo, aunque no es imprescindible para el informe básico.


construcción del informe
Paso a la vista de informe y voy creando los visuales uno por uno, siempre alineados con las preguntas del negocio:
– un título claro de “Resumen ejecutivo”
– un gráfico temporal para identificar el pico de ventas en febrero de 2019
– un mapa para ver el desempeño por país o región
– una matriz que cruza categoría de producto con tipo de negocio de reventa
– una segmentación fiscal para filtrar por año y mes


Organizo los visuales para que se lean de arriba hacia abajo y de izquierda a derecha, como lo haría un ejecutivo.


formato ejecutivo
Aplico un tema visual sobrio, ajusto títulos, tamaños de texto, sombras y colores. Agrego una forma de fondo para el encabezado y cuido que el informe se vea profesional y no “técnico”.


validación de respuestas
Con el informe terminado, verifico que realmente responde a lo que pidió mi jefe:
– el día con más ventas en febrero de 2019
– el país con mayor volumen de pedidos
– las categorías y tipos de reventa más rentables


Si eso se entiende en segundos, el informe está bien hecho.


guardado y publicación
Guardo el archivo y lo publico en el servicio de Power BI. Lo comparto para que mi jefe y el equipo puedan interactuar con el informe sin modificarlo.

