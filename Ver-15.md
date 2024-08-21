# Emoticón


En la medida "Emoticón" se cambia lo siguiente, ver antes vs ahora

**Antes **

`Emoticón = 
SWITCH(
    TRUE(),
    [Calificación General] < 0.50, "😢",
    [Calificación General] <= 0.99, "😨",  -- Aseguramos que los valores entre 0.50 y 0.99 sean considerados "😨"
    [Calificación General] >= 0.1, "😃"
)`




**Ahora**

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

**Antes **

![image](https://github.com/user-attachments/assets/56a2d32c-543b-4a16-baef-159dbd08874f)

**Ahora**

![image](https://github.com/user-attachments/assets/3872126a-8f98-47a2-a2ad-64dd98bfd328)


***

# Calificación General  - Ultimos 30 días

El objetivo se ha actualizado del 60% al 100%.

**Antes **

![image](https://github.com/user-attachments/assets/28cfe4fb-e842-4751-8f8e-d65d3f63ba5c)


**Ahora**

![image](https://github.com/user-attachments/assets/3c02ae64-72db-4ea8-bd97-d513189e7afc)

***

# Calificación por KPI - Ultimos 30 dias

Se cambia el tipo de visualización y se actualizó el objetivo de 120% a 100%

**Antes**

![image](https://github.com/user-attachments/assets/39a18729-37a8-4544-a84c-60e9ac61322b)

**Ahora**


![image](https://github.com/user-attachments/assets/9087f718-41f9-4b30-842c-56e47e4b0988)






