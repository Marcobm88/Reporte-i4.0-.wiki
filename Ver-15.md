# Emoticón


En la medida "Emoticón" se cambia lo siguiente, ver antes vs ahora

**Antes**

<pre>
  <code>
 Emoticón = 
SWITCH(
    TRUE(),
    [Calificación General] < 0.50, "😢",
    [Calificación General] <= 0.99, "😨",  -- Aseguramos que los valores entre 0.50 y 0.99 sean considerados "😨"
    [Calificación General] >= 0.1, "😃"
)`
</code>
</pre>



**Ahora**

<pre>
  <code>
 Emoticón = 
SWITCH(
    TRUE(),
    [Calificación General] < 0.50, "😡",
    [Calificación General] <= 0.80, "😨",  -- Aseguramos que los valores entre 0.50 y 0.99 sean considerados "😨"
    [Calificación General] >= 0.90, "😃",
    [Calificación General] = 1, "🤩"`
</code>
</pre>

# Calificación General por Nave

El objetivo se ha actualizado del 60% al 100%.

**Antes**

![image](https://github.com/user-attachments/assets/56a2d32c-543b-4a16-baef-159dbd08874f)

**Ahora**

![image](https://github.com/user-attachments/assets/3872126a-8f98-47a2-a2ad-64dd98bfd328)


# Calificación General  - Ultimos 30 días

El objetivo se ha actualizado del 60% al 100%.

**Antes**

![image](https://github.com/user-attachments/assets/28cfe4fb-e842-4751-8f8e-d65d3f63ba5c)


**Ahora**

![image](https://github.com/user-attachments/assets/3c02ae64-72db-4ea8-bd97-d513189e7afc)



# Calificación por KPI - Ultimos 30 dias

Se cambia el tipo de visualización y se actualizó el objetivo de 120% a 100%

**Antes**

![image](https://github.com/user-attachments/assets/39a18729-37a8-4544-a84c-60e9ac61322b)

**Ahora**


![image](https://github.com/user-attachments/assets/b354dd10-eb3e-4032-8aa3-e3742ed3548e)

# Emaint - Tickets Abiertos

**Antes**

![image](https://github.com/user-attachments/assets/ab4a5aae-fdcd-41ae-a4c2-5605ba534f60)

**Ahora**

![image](https://github.com/user-attachments/assets/2b62270e-429c-41ed-be5e-056a3f5afd7c)

Se agrega la columna "Fecha de registro" + la columna "Días en espera", esta última es una medida, a continuación el código

<pre>
  <code>
Días en espera = 
// Cálculo de la diferencia en días entre la fecha de registro más reciente y hoy
DATEDIFF(
    // Obtiene la fecha de registro más reciente de la columna 'Fecha de Registro'
    MAX('6 Emaint'[Fecha de Registro]),
    // Obtiene la fecha actual
    TODAY(),
    // Especifica que queremos la diferencia en días
    DAY
)
</code>
</pre>


# Detalle % Cumplimiento en Medidas Realizadas

**Antes**

![image](https://github.com/user-attachments/assets/76005fd3-87e2-4339-8470-d1ef38c44dda)

**Ahora**

![image](https://github.com/user-attachments/assets/9e430ba2-7eca-423d-84d3-2a4416b53403)








