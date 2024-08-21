# Emoticón


En la medida "Emoticón" se cambia lo siguiente, ver antes vs ahora

Antes 

`Emoticón = 
SWITCH(
    TRUE(),
    [Calificación General] < 0.50, "😢",
    [Calificación General] <= 0.99, "😨",  -- Aseguramos que los valores entre 0.50 y 0.99 sean considerados "😨"
    [Calificación General] >= 0.1, "😃"
)`




Ahora

`Emoticón = 
SWITCH(
    TRUE(),
    [Calificación General] < 0.50, "😡",
    [Calificación General] <= 0.80, "😨",  -- Aseguramos que los valores entre 0.50 y 0.99 sean considerados "😨"
    [Calificación General] >= 0.90, "😃",
    [Calificación General] = 1, "🤩"`