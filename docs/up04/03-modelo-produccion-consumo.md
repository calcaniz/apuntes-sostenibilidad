---
title: UP04 · Ecodiseño y economía circular en productos digitales · Modelo de producción y consumo
---

# 3. Modelo de producción y consumo

Para comprender la economía circular, primero debemos analizar cómo se producen y consumen actualmente la mayoría de los bienes y servicios.

El modelo predominante se basa en producir grandes cantidades, venderlas, utilizarlas durante un tiempo limitado y sustituirlas por nuevos productos. Este sistema ha permitido ofrecer bienes y servicios a una gran parte de la población, pero también ha aumentado la extracción de recursos y la generación de residuos.

## 3.1. El modelo lineal

El modelo tradicional de producción y consumo se conoce como **modelo lineal** porque los recursos avanzan en una única dirección:

```mermaid
flowchart LR
    A["1. Extraer<br>materias primas"] --> B["2. Producir<br>productos"]
    B --> C["3. Distribuir<br>y vender"]
    C --> D["4. Consumir<br>y utilizar"]
    D --> E["5. Desechar<br>como residuo"]

    classDef proceso fill:#ff9944,stroke:#81501c,color:#ffffff,stroke-width:2px;
    classDef residuo fill:#ffe4cc,stroke:#81501c,color:#3d260d,stroke-width:2px;

    class A,B,C,D proceso;
    class E residuo;
```

El proceso comienza con la extracción de materias primas y termina cuando el producto deja de utilizarse y se convierte en un residuo.

En este modelo, normalmente no se planifica qué ocurrirá con el producto al final de su vida útil ni cómo podrán recuperarse sus materiales.

!!! bloque-descriptivo "Idea clave"
    El modelo lineal considera los recursos como una entrada del proceso productivo y los residuos como una consecuencia final prácticamente inevitable.

!!! salto-pagina-pdf ""

## 3.2. Etapas del modelo lineal

| Etapa { .table-main-column .table-bg-principal .table-cl-secundario } | Qué ocurre { .table-bg-principal .table-cl-secundario } | Ejemplo { .table-bg-principal .table-cl-secundario } |
|---|---|---|
| **Extracción** | Se obtienen de la naturaleza las materias primas, el agua y la energía. | Un ordenador necesita metales, minerales, plásticos y vidrio. |
| **Producción** | Las materias primas se transforman en componentes y productos, a menudo en fábricas de distintos países. | Los componentes de un móvil se fabrican en lugares diferentes y se montan en otro. |
| **Distribución** | El producto llega a los puntos de venta o a la persona consumidora. | Un producto digital se distribuye por Internet, pero necesita redes, servidores y dispositivos. |
| **Utilización** | Se usa durante un tiempo, con su consumo de energía, mantenimiento y actualizaciones. | Un portátil consume electricidad y necesita actualizaciones. |
| **Eliminación** | Deja de utilizarse y se almacena, se desecha o se recicla en parte. | Buena parte del valor y de los recursos empleados se pierde. |

## 3.3. Características del consumo actual

El modelo lineal está relacionado con una forma de consumo basada en la sustitución frecuente de productos.

Entre sus características encontramos:

- Producción de grandes cantidades de productos.
- Utilización intensiva de materias primas.
- Fabricación distribuida entre diferentes países.
- Precios que no siempre reflejan todos los impactos generados.
- Aparición constante de nuevos modelos y versiones.
- Reparaciones que pueden resultar difíciles o costosas.
- Sustitución de productos que todavía podrían continuar utilizándose.
- Generación creciente de residuos.

Este modelo funciona mejor cuando los recursos son abundantes, baratos y fáciles de obtener. Sin embargo, estas condiciones no pueden mantenerse indefinidamente.

## 3.4. La reducción de la vida útil

La **vida útil** es el periodo durante el cual un producto puede cumplir correctamente su función.

En algunos casos, los productos se sustituyen porque han dejado de funcionar. En otros, se reemplazan aunque continúen siendo utilizables.

Podemos encontrar diferentes causas:

| Causa { .table-main-column .table-bg-principal .table-cl-secundario } | Descripción { .table-bg-principal .table-cl-secundario } | Ejemplo { .table-bg-principal .table-cl-secundario }|
|---|---|---|
| **Desgaste técnico** | Algunos componentes se deterioran con el uso. | Una batería pierde progresivamente su capacidad. |
| **Falta de reparación** | El producto es difícil o demasiado caro de reparar. | Un componente está integrado y no puede sustituirse por separado. |
| **Incompatibilidad** | El producto deja de funcionar con sistemas o servicios nuevos. | Una aplicación deja de ser compatible con una versión antigua del sistema operativo. |
| **Falta de actualizaciones** | El fabricante deja de proporcionar mantenimiento o soporte. | Un dispositivo deja de recibir actualizaciones de seguridad. |
| **Sustitución percibida** | La persona usuaria considera anticuado un producto que todavía funciona. | Se cambia un teléfono únicamente porque existe un modelo más reciente. |

La vida útil de un producto no depende únicamente de la resistencia de sus materiales. También depende de su capacidad para repararse, actualizarse y adaptarse a nuevas necesidades.

!!! bloque-descriptivo "Tipos de obsolescencia"
    - **Obsolescencia programada:** el producto se diseña para que falle o se degrade antes de tiempo.
    - **Obsolescencia tecnológica o funcional:** el producto funciona, pero ya no es compatible con nuevos sistemas, formatos o conectores.
    - **Obsolescencia de software:** dejan de publicarse actualizaciones o las nuevas versiones exigen más recursos de los que tiene el equipo.
    - **Obsolescencia percibida:** la persona usuaria sustituye un producto que funciona porque lo considera anticuado o pasado de moda.

## 3.5. El modelo lineal en el sector digital

El sector digital puede parecer diferente porque muchos de sus productos no son físicos. Sin embargo, también puede seguir un modelo lineal.

| Situación { .table-main-column .table-bg-principal .table-cl-secundario } | Comportamiento lineal { .table-bg-principal .table-cl-secundario }|
|---|---|
| **Desarrollo de una aplicación** | Se crea para una necesidad concreta y se abandona cuando aparece una nueva versión. |
| **Diseño de una página web** | Se sustituye completamente aunque parte del código y de los contenidos podrían reutilizarse. |
| **Actualización de software** | Se añaden funciones que aumentan los requisitos y dejan fuera dispositivos antiguos. |
| **Contratación de infraestructura** | Se reservan más recursos de servidor de los que realmente necesita el servicio. |
| **Almacenamiento de datos** | Se conservan archivos duplicados o innecesarios sin establecer un proceso de revisión. |
| **Renovación de equipos** | Se sustituyen ordenadores que todavía podrían utilizarse, repararse o destinarse a otras tareas. |

Un archivo, una aplicación o una página web pueden copiarse, pero las infraestructuras que permiten utilizarlos necesitan materiales y energía.

Por esta razón, la economía circular también debe aplicarse a las decisiones tomadas durante el desarrollo de productos digitales.

!!! salto-pagina-pdf ""

## 3.6. ¿Es suficiente con reciclar?

El reciclaje permite recuperar parte de los materiales de un producto, pero no evita los recursos ni la energía que se utilizaron para fabricarlo. Además, actúa cuando el producto ya ha llegado al final de su vida útil.

Antes de reciclar, suele ser preferible evitar los productos innecesarios, alargar su uso, repararlos o reutilizarlos. Este orden de prioridades se estudia en el apartado 4.6.

!!! bloque-descriptivo "Dato"
    Según el *Global E-waste Monitor 2024* de Naciones Unidas, en 2022 se generaron en el mundo unos **62 millones de toneladas de residuos electrónicos**, y solo el **22 %** se recogió y recicló de forma documentada. La previsión es que lleguen a 82 millones de toneladas en 2030.

!!! bloque-descriptivo "Pregunta de reflexión"
    Si sustituimos un ordenador cada tres años y reciclamos correctamente el anterior, ¿estamos actuando de forma circular o seguimos manteniendo un modelo principalmente lineal?

## 3.7. Hacia un modelo diferente

El modelo lineal no desaparecerá simplemente sustituyendo unos materiales por otros o reciclando una mayor cantidad de residuos.

Es necesario cambiar la forma en la que se diseñan los productos para que:

- Necesiten menos recursos.
- Puedan utilizarse durante más tiempo.
- Sean fáciles de mantener y reparar.
- Puedan actualizarse sin sustituirse completamente.
- Sus componentes puedan reutilizarse.
- Los materiales puedan recuperarse al final de su vida útil.

Este cambio de enfoque es la base de la **economía verde y la economía circular**, que estudiaremos en el siguiente apartado.

!!! salto-pagina-pdf ""
