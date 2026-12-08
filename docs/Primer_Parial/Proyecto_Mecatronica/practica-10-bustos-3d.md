---
tipo: practica
numero: 10
title: Bustos en 3D
portada: ../pruebas/bustos-3d/02.jpg
materiales: [Escáner 3D, CrealityScan, Bambu Studio, Impresora Bambu Lab A1, PLA]
etiquetas: [escaneo 3D, malla, impresión 3D, boquilla]
---

## Introducción

En esta práctica conocimos el funcionamiento de un escáner 3D y cómo puede usarse para obtener modelos digitales de objetos o personas, sin necesidad de diseñarlos manualmente en SOLIDWORKS.

El propósito de la actividad fue digitalizar nuestros rostros, preparar los modelos obtenidos e imprimirlos en 3D, comparando la calidad de impresión con dos tamaños de boquilla.

## 1. Proceso de escaneo 3D

### Preparación del equipo

Conectamos el escáner a la computadora y creamos un proyecto individual para cada uno de los ocho integrantes del equipo.

Durante la captura nos desplazamos alrededor de la persona, procurando mantener una distancia adecuada. El programa indicaba con colores si debíamos acercar o alejar el escáner.

| Color | Indicador |
|---|---|
| Azul | Demasiado cerca. |
| Verde | Distancia adecuada. |
| Amarillo o rojo | Demasiado lejos. |

Cuando perdíamos el seguimiento, regresábamos a una zona que ya habíamos escaneado para recuperar la captura.

## 2. Procesamiento del modelo digital

### Fusión de puntos

Después del escaneo procesamos la información obtenida para reducir las imperfecciones del modelo. Configuramos una resolución de 0.5 mm y una eliminación de ruido del 50 %.

<div class="galeria galeria--una" markdown>

![Fusión de puntos del escaneo](../pruebas/bustos-3d/04.jpg)
/// caption
**Fusión de puntos.** Captura unida en el software del escáner antes de crear la malla.
///

</div>

### Creación de la malla

Transformamos los puntos capturados en una superficie tridimensional con los siguientes parámetros:

- Cantidad de triángulos: 200,000.
- Suavizado de superficie y bordes: medio.
- Eliminación de fragmentos separados: 5 %.
- Relleno de agujeros: activado, con perímetro de 35 o 40.
- Cierre completo de la malla: desactivado.

<div class="galeria galeria--una" markdown>

![Malla del rostro](../pruebas/bustos-3d/03.jpg)
/// caption
**Malla final.** Modelo del rostro con los parámetros de malla aplicados.
///

</div>

## 3. Preparación en Bambu Studio

### Colocación de la base

Debido a que SOLIDWORKS tenía dificultades para procesar los modelos, trabajamos directamente en Bambu Studio.

Importamos el busto junto con su pedestal, ajustamos sus dimensiones y usamos las herramientas de combinación y ensamblaje para unirlos.

<div class="galeria galeria--una" markdown>

![Busto con pedestal en Bambu Studio](../pruebas/bustos-3d/05.jpg)
/// caption
**Busto con pedestal.** Pieza ya unida, lista para revisar la orientación.
///

</div>

### Configuración de soportes

Agregamos soportes en las zonas que sobresalen del rostro, principalmente en la nariz, las orejas y la barbilla.

<div class="galeria galeria--una" markdown>

![Varios bustos listos para imprimir](../pruebas/bustos-3d/01.jpg)
/// caption
**Placa de impresión.** Los bustos colocados en la placa con sus soportes.
///

</div>

## 4. Impresión de las figuras

### Comparación de boquillas

Realizamos pruebas con dos tamaños de boquilla para observar las diferencias en el acabado.

| Característica | Boquilla de 0.4 mm | Boquilla de 0.2 mm |
|---|---|---|
| Tiempo de impresión | Menor | Mayor |
| Detalles faciales | Menos definidos | Más definidos |
| Líneas de impresión | Más visibles | Menos visibles |

Finalmente elegimos la boquilla de 0.2 mm para obtener un mejor acabado.

<div class="galeria galeria--una" markdown>

![Bustos impresos en cobre](../pruebas/bustos-3d/02.jpg)
/// caption
**Bustos impresos.** Piezas terminadas con el acabado de la boquilla de 0.2 mm.
///

</div>

## Conclusión

Durante esta práctica aprendimos que el escaneo 3D es una alternativa al modelado tradicional, porque permite obtener una representación digital de algo que existe físicamente.

Me pareció interesante convertir nuestros propios rostros en figuras impresas en 3D. También comprendimos que el tamaño de la boquilla influye en la calidad del resultado y que, según la pieza, puede convenir sacrificar tiempo de impresión para lograr más definición.
