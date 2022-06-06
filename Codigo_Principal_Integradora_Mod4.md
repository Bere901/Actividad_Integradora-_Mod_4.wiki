En este código se realizan todas las instrucciones principales como por ejemplo:

Se inicializan los puertos GPIO con la función initialize_gpio estos se usarán para prender los leds (4) y leer los push buttons (4) que ocupamos.
Posteriormente se manda el mensaje random del arduino a la rapsberry para generar una secuencia de colores, esta se va guardando en una variable y en cada ronda se va guardando el valor agregado.
Para posteriormente imprimirse en la Oled, y a esto cada vez que aciertas o pierdes se reproduce un sonido, dependiendo de que acción tengas.