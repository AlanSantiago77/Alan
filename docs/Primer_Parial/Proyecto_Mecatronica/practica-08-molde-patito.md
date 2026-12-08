---
tipo: practica
numero: 8
title: Patito de yeso
portada: ../pruebas/molde-patito/16.jpg
materiales: [SOLIDWORKS, Bambu Studio, Impresora de resina Phrozen Sonic XL 4K, Resina gris, Silicón, Yeso dental]
etiquetas: [molde, silicón, resina, yeso, réplica]
---

## Introducción

En esta práctica fabricamos un patito de yeso a partir de un modelo digital. El proceso combinó varias etapas: diseñamos un contramolde en SOLIDWORKS, lo imprimimos en resina, elaboramos un molde de silicón y, con él, reprodujimos la figura en yeso.

El objetivo fue aprender a convertir un modelo 3D en una pieza física que pudiera repetirse varias veces sin imprimir cada figura por separado.

## 1. Elaboración del contramolde

### Diseño en SOLIDWORKS

Partimos de un modelo 3D del patito en formato STL. Lo convertimos en un sólido editable dentro de SOLIDWORKS y diseñamos alrededor de la figura una estructura que sirve para contener el silicón.

Para que las dos mitades del molde encajaran al armarlas, agregamos pequeñas uniones esféricas en las esquinas. Así se evitaba que quedaran desalineadas.

<div class="galeria galeria--una" markdown>

![Diseño del contramolde en SOLIDWORKS](../pruebas/molde-patito/06.jpg)
/// caption
**Contramolde en SOLIDWORKS.** Estructura con uniones esféricas alrededor del patito.
///

</div>

<div class="galeria" markdown>

![Modelo del patito en 3D](../pruebas/molde-patito/12.jpg)
/// caption
**Modelo 3D.** Patito en formato STL antes de convertirlo en sólido.
///

</div>

### Preparación en Bambu Studio

Ajustamos el tamaño y la orientación de las piezas en Bambu Studio. El conjunto quedó con una medida de 50 × 50 × 25 mm. También usamos la herramienta de espejo para obtener dos mitades complementarias.

<div class="galeria galeria--una" markdown>

![Piezas en Bambu Studio](../pruebas/molde-patito/10.jpg)
/// caption
**Bambu Studio.** Pieza de 50 × 50 × 25 mm lista para preparar la impresión.
///

</div>

### Impresión en resina

Imprimimos las piezas en la impresora de resina Phrozen Sonic XL 4K 2022. El laminador (Phrozen DS Slicer) mostró los siguientes datos del trabajo:

* Resina: JAYO 3D gris.
* Altura de capa: 0.05 mm.
* Capas totales: 1052.
* Soportes tipo árbol, con elevación de 4 mm.
* Tiempo estimado: 3 h 54 min.

La temperatura de trabajo fue de 30 °C, como se configuró en la pantalla de la impresora.

<div class="galeria galeria--una" markdown>

<video controls playsinline preload="metadata" style="width:100%;border-radius:12px" src="../pruebas/molde-patito/video-impresora.mp4"></video>

**Video 1. Temperatura de trabajo.** Configuración de 30 °C en la pantalla de la impresora Phrozen Sonic XL 4K.
</div>

<div class="galeria" markdown>

![Preparación en Phrozen DS Slicer](../pruebas/molde-patito/03.jpg)
/// caption
**Phrozen DS Slicer.** Soportes de árbol y datos del trabajo: 1052 capas y 3 h 54 min.
///

![Llenado del tanque con resina](../pruebas/molde-patito/04.jpg)
/// caption
**Llenado del tanque.** La resina se vierte en el tanque antes de imprimir.
///

![Piezas inclinadas en la impresora](../pruebas/molde-patito/11.jpg)
/// caption
**Piezas inclinadas.** Colocamos las mitades en ángulo para reducir esfuerzos y evitar deformaciones.
///

</div>

### Limpieza, acabado y curado

Al terminar la impresión, eliminamos el exceso de resina con alcohol isopropílico. Después retiramos los soportes con guantes de protección y lijamos las superficies irregulares.

Por último, curamos las piezas con luz ultravioleta durante 10 minutos para terminar de endurecer la resina.

<div class="galeria" markdown>

![Contramoldes impresos sobre la mesa](../pruebas/molde-patito/07.jpg)
/// caption
**Contramoldes impresos.** Las piezas recién retiradas de la plataforma, con soportes.
///

![Piezas impresas con sus soportes retirados](../pruebas/molde-patito/05.jpg)
/// caption
**Piezas limpias.** Mitades con los soportes ya retirados, junto con las herramientas de acabado.
///

![Contramoldes terminados](../pruebas/molde-patito/13.jpg)
/// caption
**Contramoldes terminados.** Las dos mitades listas para el siguiente paso.
///

![Curado en la estación UV](../pruebas/molde-patito/08.jpg)
/// caption
**Curado UV.** Estación ELEGOO con el temporizador en 10:00.
///

![Curado en proceso](../pruebas/molde-patito/09.jpg)
/// caption
**Curado en proceso.** Las piezas dentro de la cámara durante el ciclo.
///

</div>

## 2. Elaboración del molde de silicón

### Cálculo del material

Antes de preparar el silicón, medimos la capacidad del contramolde con agua. Así supimos cuánto material necesitábamos para cubrir la pieza sin desperdiciar.

<div class="galeria galeria--una" markdown>

<video controls playsinline preload="metadata" style="width:100%;border-radius:12px" src="../pruebas/molde-patito/video-medicion.mp4"></video>

**Video 2. Medición con agua.** Llenado del contramolde para conocer su capacidad.
</div>

### Preparación del silicón

Para fabricar el molde usamos caucho de silicón, un diluyente que hace la mezcla más fluida y el catalizador indicado por el fabricante. El diluyente permitió que la mezcla se distribuyera mejor dentro del contramolde.

Mezclamos los componentes y después desgasificamos la mezcla al vacío para eliminar el aire atrapado.

<div class="galeria" markdown>

![Mezcla del silicón](../pruebas/molde-patito/14.jpg)
/// caption
**Mezcla del silicón.** Componentes mezclados en un vaso con guantes de nitrilo.
///

![Silicón vaciado sobre el contramolde](../pruebas/molde-patito/01.jpg)
/// caption
**Silicón vaciado.** Las dos mitades del contramolde con el silicón ya colocado.
///

</div>

<div class="galeria galeria--una" markdown>

<video controls playsinline preload="metadata" style="width:100%;border-radius:12px" src="../pruebas/molde-patito/video-vacio.mp4"></video>

**Video 3. Desgasificado al vacío.** La mezcla se procesa dentro de la cámara para eliminar el aire.
</div>

Después del endurecimiento obtuvimos un molde flexible con la forma del patito, que permitió reproducir la figura varias veces.

## 3. Fabricación del patito de yeso

### Preparación y llenado

Preparamos el yeso dental y lo mezclamos con agua. Antes de vaciarlo, aplicamos un reductor de tensión superficial al molde para disminuir las burbujas.

Después procesamos la mezcla al vacío durante un minuto, rellenamos los detalles pequeños con una espátula y sujetamos ambas mitades del molde con tres ligas. Para terminar el llenado, colocamos el molde sobre una mesa vibratoria.

<div class="galeria" markdown>

![Molde armado con ligas](../pruebas/molde-patito/02.jpg)
/// caption
**Molde armado.** Las dos mitades sujetas con tres ligas antes del vaciado.
///

</div>

### Resultado final

Cuando el yeso endureció, retiramos las figuras del molde y pulimos las imperfecciones de los bordes. Con el mismo molde obtuvimos cinco patitos.

<div class="galeria galeria--una" markdown>

![Patito de yeso terminado](../pruebas/molde-patito/15.jpg)
/// caption
**Patito de yeso.** Figura terminada, con los detalles de la cabeza, el sombrero y la calabaza.
///

</div>

<div class="galeria galeria--una" markdown>

![Cinco patitos de yeso](../pruebas/molde-patito/16.jpg)
/// caption
**Cinco patitos.** Piezas obtenidas con un solo molde de silicón.
///

</div>

## Conclusión

Esta práctica nos permitió combinar el modelado 3D, la impresión en resina y la fabricación de moldes para reproducir una figura varias veces.

Me pareció interesante que, a partir de un diseño hecho en computadora, pudimos obtener varias piezas físicas iguales. También aprendimos la importancia de preparar bien los materiales y de evitar las burbujas para lograr un mejor acabado.
