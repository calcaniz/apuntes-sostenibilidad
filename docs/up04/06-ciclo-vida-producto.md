---
title: UP04 · Ecodiseño y economía circular en productos digitales · Ciclo de vida del producto
---

# 6. Ciclo de vida del producto

El **ciclo de vida de un producto** incluye todas las etapas por las que pasa desde que se plantea su creación hasta que deja de utilizarse.

Analizar el ciclo de vida permite evitar que una mejora aplicada en una etapa provoque un impacto mayor en otra.

Por ejemplo, una aplicación puede consumir pocos recursos durante su utilización, pero haber necesitado una infraestructura excesiva para desarrollarse o almacenarse.

!!! bloque-descriptivo "Idea clave"
    Para valorar correctamente un producto no debemos observar únicamente cómo funciona. También debemos analizar cómo se diseña, desarrolla, distribuye, mantiene y retira.

## 6.1. Etapas del ciclo de vida

Aunque las etapas pueden variar según el producto, podemos utilizar el siguiente modelo general:

```mermaid
flowchart LR
    A["Diseño<br>y planificación"] --> B["Producción<br>y desarrollo"]
    B --> C["Distribución<br>y publicación"]
    C --> D["Uso y<br>mantenimiento"]
    D --> E["Retirada, reutilización<br>o recuperación"]
    E -. "Nuevo ciclo" .-> A

    classDef ciclo fill:#ff9944,stroke:#81501c,color:#ffffff,stroke-width:2px;
    classDef final fill:#ffe4cc,stroke:#81501c,color:#3d260d,stroke-width:2px;

    class A,B,C,D ciclo;
    class E final;
```

En un modelo lineal, la última etapa suele terminar con la eliminación del producto.

En un modelo circular, se intenta que el producto, sus componentes, sus materiales o sus datos puedan utilizarse en un nuevo ciclo.

## 6.2. Diseño y planificación

En esta etapa se decide qué necesidad resolverá el producto, qué funciones tendrá, qué tecnologías utilizará, durante cuánto tiempo deberá funcionar y qué ocurrirá cuando deje de utilizarse. Son las preguntas de ecodiseño que vimos en el apartado 5.1.

Muchas de las características que determinarán el impacto posterior del producto se deciden durante esta fase.

En una aplicación web, elegir una arquitectura sencilla y modular puede facilitar el mantenimiento y evitar que el sistema tenga que sustituirse completamente en el futuro.

## 6.3. Producción y desarrollo

En un producto físico, esta etapa incluye la transformación de materias primas, la fabricación de componentes y el montaje.

En un producto digital incluye el diseño de la interfaz, la escritura y prueba del código, la creación de imágenes, vídeos y documentos, y el uso de equipos y entornos de desarrollo y de prueba.

Aunque el resultado sea digital, su desarrollo necesita dispositivos, energía, almacenamiento y redes de comunicación.

## 6.4. Distribución y publicación

Los productos físicos deben transportarse hasta los lugares donde serán utilizados.

Los productos digitales pueden distribuirse a través de Internet, pero esta distribución también utiliza infraestructuras: servidores, centros de datos, redes de comunicaciones, tiendas de aplicaciones y redes de distribución de contenidos.

El tamaño de los archivos y la frecuencia de las actualizaciones influyen en los recursos necesarios para distribuir el producto. Una actualización de 20 MB no genera la misma transferencia de datos que una actualización de 2 GB cuando debe descargarse en miles de dispositivos.

## 6.5. Uso y mantenimiento

Esta suele ser la etapa más larga del ciclo de vida. Durante ella se utilizan recursos para que el producto continúe funcionando:

- Energía y procesamiento.
- Almacenamiento y copias de seguridad.
- Transferencia de datos.
- Actualizaciones y corrección de errores.
- Renovación de equipos, certificados y servicios.

Un producto bien diseñado puede reducir el consumo durante el uso y mantenerse durante más tiempo.

Sin embargo, reducir el consumo no debería implicar una pérdida de funcionalidad, seguridad o accesibilidad.

!!! salto-pagina-pdf ""

## 6.6. Retirada del producto

Todo producto llega a un momento en el que deja de utilizarse o es sustituido.

En un producto físico debemos decidir qué ocurre con sus equipos, componentes y materiales. En un producto digital también deben tomarse decisiones sobre:

- Los datos de las personas usuarias y sus copias de seguridad.
- Los archivos almacenados.
- Los dominios, certificados, cuentas y permisos.
- Los servidores contratados.
- El código fuente y la documentación.
- Los componentes que pueden reutilizarse.

Cerrar una aplicación no consiste únicamente en apagar el servidor. Es necesario permitir la exportación de los datos, eliminar la información que ya no debe conservarse y recuperar los elementos que puedan reutilizarse.

## 6.7. Cómo analizar el ciclo de vida

Un **análisis de ciclo de vida** (ACV) completo sigue un método normalizado, recogido en las normas ISO 14040 e ISO 14044, y necesita muchos datos. Aquí utilizaremos una versión simplificada en cinco pasos.

### 1. Definir el producto y su función

Debemos indicar qué producto estamos analizando y qué servicio proporciona.

No sería suficiente analizar «una página web». Tendríamos que concretar, por ejemplo:

> Plataforma FestWeb para consultar y gestionar información sobre festivales durante un curso académico.

Esto permite establecer unos límites claros para el análisis.

### 2. Identificar las etapas

Se describen las actividades realizadas durante el diseño, el desarrollo, la publicación, la utilización, el mantenimiento y la retirada.

!!! salto-pagina-pdf ""

### 3. Identificar las entradas y salidas

En cada etapa se estudia qué recursos entran y qué resultados se generan.

| Entradas { .table-main-column .table-bg-principal .table-cl-secundario } | Salidas { .table-bg-principal .table-cl-secundario } |
|---|---|
| Energía | Producto o servicio |
| Equipos | Datos procesados |
| Materiales | Emisiones |
| Almacenamiento | Residuos |
| Transferencia de datos | Equipos sustituidos |
| Trabajo de las personas | Archivos y copias |
| Servicios contratados | Componentes reutilizables |

### 4. Localizar los impactos principales

No todos los impactos tienen la misma importancia. El análisis debe identificar las etapas que:

- Consumen más recursos.
- Generan más residuos.
- Se realizan con mayor frecuencia.
- Afectan a más personas usuarias.
- Ofrecen mayores posibilidades de mejora.

!!! salto-pagina-pdf ""

### 5. Proponer mejoras

Las mejoras deben dirigirse a los impactos más relevantes. Por ejemplo:

- Reducir el tamaño de las imágenes.
- Eliminar archivos duplicados.
- Ajustar los recursos del servidor.
- Prolongar el soporte de la aplicación.
- Reutilizar componentes.
- Permitir la exportación de los datos.
- Establecer un procedimiento de retirada.

## 6.8. Evitar el traslado de impactos

Una mejora aplicada en una etapa puede aumentar el impacto en otra.

Por ejemplo:

- Comprimir demasiado una imagen puede dificultar su lectura.
- Eliminar copias de seguridad puede reducir el almacenamiento, pero aumentar el riesgo de pérdida de datos.
- Mantener un servidor antiguo puede evitar fabricar uno nuevo, pero consumir demasiada energía.
- Crear numerosas versiones adaptadas puede reducir la transferencia, pero aumentar el almacenamiento y el mantenimiento.
- Reutilizar código desactualizado puede ahorrar desarrollo, pero generar problemas de seguridad.

Por tanto, las decisiones deben analizarse sobre el conjunto del ciclo de vida.

!!! bloque-descriptivo "Importante"
    Una mejora no debe valorarse de forma aislada. Debemos comprobar qué recursos ahorra, qué nuevos impactos genera y si mantiene correctamente la función del producto.

!!! salto-pagina-pdf ""

## 6.9. Ejemplo: ciclo de vida de FestWeb

| Etapa { .table-main-column .table-bg-principal .table-cl-secundario } | Situación en FestWeb { .table-bg-principal .table-cl-secundario } | Posible mejora { .table-bg-principal .table-cl-secundario } |
|---|---|---|
| **Diseño** | Se proponen numerosas funciones para la primera versión. | Priorizar las funciones realmente necesarias. |
| **Desarrollo** | Cada página utiliza componentes diferentes. | Crear componentes y estilos reutilizables. |
| **Publicación** | Se contrata un servidor sobredimensionado. | Ajustar los recursos a las visitas reales. |
| **Utilización** | Las imágenes se descargan siempre a máxima resolución. | Utilizar tamaños adaptados al dispositivo. |
| **Mantenimiento** | El código dispone de poca documentación. | Documentar la estructura y las decisiones principales. |
| **Retirada** | No existe un procedimiento para exportar los eventos. | Permitir la descarga y migración de los datos. |

!!! bloque-descriptivo "Pregunta de reflexión"
    ¿En qué etapa del ciclo de vida de FestWeb crees que podrían conseguirse las mejoras más importantes?

!!! salto-pagina-pdf ""
