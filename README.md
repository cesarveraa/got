# Análisis ABC de inventarios

Calculadora que clasifica los productos de un inventario según cuánto valor mueven en el año, y explica el resultado paso a paso. La hice para Gerencia de Operaciones, en la universidad.

Ahora es parte de **[Operaciones](https://github.com/cesarveraa/operaciones)**, junto con el plan maestro de producción.

**[Abrir la calculadora](https://got-olive.vercel.app)**

![Resultado de un ejemplo](docs/resultado.png)

## Qué hace

- Recibe los productos en una tabla o en el **enunciado de un ejercicio**, del que saca nombres, demandas y costos.
- Calcula el valor anual (demanda × costo unitario), el porcentaje de cada producto y el acumulado.
- Asigna la clase: **A** hasta el 80 % acumulado, **B** hasta el 95 % y **C** el resto.
- Muestra gráfico de barras, curva acumulada, recomendaciones y la explicación del cálculo.

## Correrla

No necesita instalación: se descarga el repositorio y se abre `index.html`. Está hecha con HTML, CSS y JavaScript, sin dependencias.

## Límites

- Los cortes de 80 % y 95 % son los que se usan en clase y no se pueden cambiar desde la página.
- La lectura del enunciado reconoce frases como «Producto P1 demanda 100 unidades y cuesta 50 Bs». Conviene revisar la tabla antes de calcular.

## Contacto

Cesar Vera: [LinkedIn](https://www.linkedin.com/in/cesar-mateo-vera) o [cesar.vera.andrade@gmail.com](mailto:cesar.vera.andrade@gmail.com).
