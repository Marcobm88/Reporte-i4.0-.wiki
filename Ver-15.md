# Emoticón


En la medida "Emoticón" se cambia lo siguiente, ver antes vs ahora

## Antes 

`Emoticón = 
SWITCH(
    TRUE(),
    [Calificación General] < 0.50, "😢",
    [Calificación General] <= 0.99, "😨",  -- Aseguramos que los valores entre 0.50 y 0.99 sean considerados "😨"
    [Calificación General] >= 0.1, "😃"
)`




## Ahora

`Emoticón = 
SWITCH(
    TRUE(),
    [Calificación General] < 0.50, "😡",
    [Calificación General] <= 0.80, "😨",  -- Aseguramos que los valores entre 0.50 y 0.99 sean considerados "😨"
    [Calificación General] >= 0.90, "😃",
    [Calificación General] = 1, "🤩"`


***


# Calificación General por Nave

El objetivo se ha actualizado del 60% al 100%.

## Antes 

![image](https://github.com/user-attachments/assets/56a2d32c-543b-4a16-baef-159dbd08874f)

## Ahora

![image](https://github.com/user-attachments/assets/3872126a-8f98-47a2-a2ad-64dd98bfd328)






