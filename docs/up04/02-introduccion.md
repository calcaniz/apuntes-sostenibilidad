---
title: UP04 · Ecodiseño y economía circular en productos digitales · Introducción
---

# 2. Introducción

En las unidades anteriores hemos analizado los impactos ambientales y sociales relacionados con la actividad económica y hemos propuesto acciones para reducirlos.

Sin embargo, muchas de estas acciones se aplican cuando el producto ya existe o cuando el impacto ya se está produciendo.

Por ejemplo, una empresa puede intentar reducir el consumo energético de una aplicación después de publicarla. No obstante, habría sido más eficaz tener en cuenta ese consumo durante su diseño y desarrollo.

Esta unidad parte de una idea sencilla: **la mejor forma de reducir un impacto es evitar que se produzca desde el principio**.

## 2.1. De corregir impactos a prevenirlos

Podemos actuar ante un impacto de dos maneras:

- **Corregirlo:** intervenir cuando el problema ya existe.
- **Prevenirlo:** tomar decisiones que eviten o reduzcan el problema antes de que aparezca.

Imaginemos una página web que utiliza imágenes de gran tamaño y tarda demasiado en cargarse.

Una medida correctiva sería comprimir las imágenes después de detectar el problema. Una medida preventiva habría sido establecer, desde el inicio del proyecto, un tamaño máximo para las imágenes y utilizar formatos optimizados.

Las dos medidas mejoran el resultado, pero la segunda incorpora la sostenibilidad dentro del proceso de diseño.

!!! bloque-descriptivo "Idea clave"
    El ecodiseño no consiste en reparar un producto mal diseñado, sino en tener en cuenta sus posibles impactos antes de desarrollarlo.

## 2.2. ¿Qué es un producto o servicio digital?

Cuando hablamos de productos, normalmente pensamos en objetos físicos como un teléfono móvil, un ordenador o una impresora.

Sin embargo, en el sector digital también se desarrollan productos y servicios:

- Páginas y aplicaciones web.
- Aplicaciones móviles.
- Plataformas de comercio electrónico.
- Videojuegos.

Aunque estos productos no siempre puedan tocarse, necesitan infraestructuras físicas para funcionar: dispositivos, servidores, centros de datos, redes de comunicaciones y sistemas de almacenamiento.

Por tanto, un producto digital también consume recursos y genera impactos durante su desarrollo, utilización, mantenimiento y retirada.

## 2.3. Las decisiones de diseño tienen consecuencias

Las decisiones tomadas durante el diseño condicionan el comportamiento posterior del producto.

| Decisión { .table-main-column .table-bg-principal .table-cl-secundario } | Posible consecuencia { .table-bg-principal .table-cl-secundario } |
|---|---|
| **Añadir funciones innecesarias** | Incrementa el consumo de recursos y la complejidad del mantenimiento. |
| **Exigir dispositivos muy recientes** | Puede acelerar la sustitución de equipos que todavía funcionan. |
| **Depender de un único proveedor** | Dificulta trasladar, mantener o reutilizar el servicio. |
| **No documentar el código** | Complica las futuras modificaciones y puede reducir la vida útil del producto. |
| **Diseñar una interfaz inaccesible** | Puede excluir a determinados grupos de usuarios. |

Estas consecuencias muestran que el impacto de un producto digital no depende solamente de la energía que consume. También está relacionado con su facilidad de mantenimiento, su compatibilidad, su accesibilidad y su duración.

## 2.4. Diseñar pensando en todo el recorrido

Un producto no genera impactos únicamente mientras se utiliza. Para analizarlo correctamente debemos considerar todo su recorrido:

1. La obtención de los recursos necesarios.
2. El diseño y desarrollo del producto.
3. Su distribución o publicación.
4. Su utilización.
5. El mantenimiento y las actualizaciones.
6. Su sustitución, reutilización o retirada.

Este recorrido se denomina **ciclo de vida del producto**.

En una aplicación web, por ejemplo, el ciclo de vida comienza con su planificación y desarrollo, continúa durante su alojamiento y utilización y termina cuando el servicio se sustituye, se migra o deja de estar disponible.

Más adelante analizaremos cada una de estas etapas con mayor detalle.

## 2.5. Un primer ejemplo: FestWeb

Supongamos que FestWeb quiere incorporar una nueva sección con vídeos de los festivales.

Una primera solución podría consistir en subir todos los vídeos directamente al servidor y reproducirlos automáticamente cuando se abre la página.

La funcionalidad cumpliría su objetivo, pero generaría varios problemas:

- Aumentaría el almacenamiento necesario.
- Incrementaría la transferencia de datos.
- Ralentizaría la carga de la página.
- Consumiría datos aunque el usuario no quisiera ver los vídeos.
- Podría funcionar mal en dispositivos antiguos o conexiones lentas.
- Aumentaría el coste del alojamiento.

Una alternativa mejor diseñada podría utilizar imágenes de previsualización, cargar los vídeos solamente cuando el usuario los solicite y emplear formatos adecuados para diferentes dispositivos.

La funcionalidad sería la misma, pero necesitaría menos recursos.

!!! bloque-descriptivo "Pregunta de reflexión"
    Si dos aplicaciones ofrecen el mismo servicio, pero una necesita menos energía, menos datos y menos renovaciones de dispositivos, ¿cuál de ellas está mejor diseñada?
