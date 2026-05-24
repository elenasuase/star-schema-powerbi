# 📊 Modelo de datos en estrella: tablas de hechos y dimensiones

Este repositorio contiene una píldora formativa sobre el **modelo de datos en estrella**, explicando la diferencia entre **tablas de hechos y dimensiones** y su implementación práctica en Power BI.

---

## 🎯 Contenido de la presentación

La presentación incluida en este proyecto explica:

- Qué es un **modelo de datos en estrella**
- Diferencia entre **tabla de hechos y tablas de dimensiones**
- Cómo se estructuran los datos para análisis en Power BI
- Ejemplo práctico aplicado a un modelo sencillo
- Relación entre tablas mediante un esquema 1 a muchos

---

## 🔗 Presentación

Puedes ver la presentación completa aquí:

🔗 [Ver presentación en Gamma](https://gamma.app/docs/Modelo-de-Datos-en-Estrella-nifriaece8h2cj2)

---

## 📁 Contenido del repositorio

Este repositorio incluye:

- 📊 Un archivo de Power BI (.pbix) como ejemplo práctico
- 📁 Carpeta `/data` con los archivos CSV utilizados:
  - FactInmuebles.csv
  - DimCiudad.csv
  - DimFecha.csv
  - DimTipoVivienda.csv

---

## 🧩 Cómo reproducir el modelo en Power BI

Para construir el modelo desde dentro del archivo de Power BI:

1. Abre el archivo `.pbix` en Power BI Desktop
2. Ve a la vista **“Datos”** para comprobar las tablas importadas desde `/data`
3. Ve a la vista **“Modelo”**
4. Crea las relaciones entre tablas arrastrando los campos clave:
   - DimCiudad → FactInmuebles (relación 1 a muchos)
   - DimFecha → FactInmuebles (relación 1 a muchos)
   - DimTipoVivienda → FactInmuebles (relación 1 a muchos)
5. Verifica que las relaciones estén activas y correctamente configuradas
6. Ve a la vista **“Informe”** para construir visualizaciones sobre el modelo en estrella

---

## 👤 Autor

Elena Suárez Serrano

---

## 💡 Objetivo del proyecto

El objetivo de este repositorio es servir como ejemplo educativo para entender cómo estructurar datos correctamente en Power BI mediante un modelo en estrella y cómo construirlo directamente desde Power BI Desktop.