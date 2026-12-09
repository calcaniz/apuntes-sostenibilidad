---
title: UP04 · Ecodiseño y economía circular en productos digitales · Ecodiseño de productos digitales
---

# 5. Ecodiseño de productos digitales

El **ecodiseño** consiste en incorporar criterios ambientales y de sostenibilidad durante el diseño de un producto o servicio.

Su objetivo es reducir los impactos a lo largo de toda su vida útil sin impedir que el producto cumpla correctamente su función.

No se trata de añadir una mejora sostenible cuando el producto ya está terminado. La sostenibilidad debe formar parte de las decisiones iniciales del proyecto.

!!! bloque-descriptivo "Idea clave"
    El ecodiseño intenta prevenir los impactos antes de que aparezcan, actuando sobre las decisiones que se toman durante la planificación y el desarrollo.

## 5.1. Diseñar antes de optimizar

Optimizar un producto terminado puede mejorar su funcionamiento, pero algunas decisiones resultan difíciles o costosas de modificar posteriormente.

Por ejemplo, si una aplicación se ha construido sin separar sus componentes, actualizar una funcionalidad concreta puede obligar a modificar una gran parte del sistema.

El ecodiseño comienza planteando preguntas como:

- ¿Qué necesidad debe resolver el producto?
- ¿Son necesarias todas las funciones propuestas?
- ¿Qué recursos necesitará para funcionar?
- ¿Durante cuánto tiempo debería poder utilizarse?
- ¿Podrá mantenerse y actualizarse?
- ¿Funcionará en diferentes dispositivos?
- ¿Qué ocurrirá con los datos cuando deje de utilizarse?
- ¿Puede reutilizarse parte de una solución existente?

Estas preguntas permiten detectar impactos antes de comenzar el desarrollo.

## 5.2. Principios de ecodiseño digital

### Diseñar únicamente lo necesario

Cada función añadida necesita código, almacenamiento, procesamiento, pruebas y mantenimiento.

Antes de incorporar una funcionalidad, debe comprobarse si realmente aporta valor al usuario.

Eliminar funciones innecesarias puede producir una aplicación:

- Más sencilla.
- Más rápida.
- Más fácil de utilizar.
- Más segura.
- Más fácil de mantener.
- Menos exigente para los dispositivos.

### Reducir el consumo de recursos

Una aplicación eficiente necesita menos datos, procesamiento y almacenamiento para realizar la misma tarea.

Algunas medidas son:

- Optimizar imágenes, audio y vídeo.
- Evitar archivos y bibliotecas innecesarias.
- Reducir las peticiones realizadas al servidor.
- Cargar los contenidos únicamente cuando sean necesarios.
- Eliminar datos duplicados.
- Utilizar sistemas de caché.
- Revisar periódicamente los recursos contratados.

### Prolongar la vida útil

Un producto digital debería poder utilizarse durante un periodo razonable sin exigir renovaciones constantes.

Para ello puede ser necesario:

- Mantener la compatibilidad con distintos dispositivos.
- Evitar requisitos técnicos innecesariamente elevados.
- Utilizar formatos y estándares ampliamente aceptados.
- Proporcionar actualizaciones.
- Permitir la migración de los datos.
- Evitar la dependencia de una tecnología difícil de sustituir.

### Facilitar el mantenimiento

Un producto mantenible puede corregirse, adaptarse y actualizarse sin tener que desarrollarlo de nuevo.

El mantenimiento mejora cuando el proyecto dispone de:

- Una estructura clara.
- Código legible.
- Componentes independientes.
- Documentación actualizada.
- Pruebas que detecten errores.
- Control de versiones.
- Procedimientos de copia y recuperación.

### Reutilizar componentes

La reutilización evita repetir trabajo y permite aprovechar recursos que ya han sido desarrollados y comprobados.

Se pueden reutilizar:

- Componentes de interfaz.
- Plantillas.
- Bibliotecas.
- Módulos.
- Estilos.
- Documentación.
- Contenidos.
- Infraestructura existente.

La reutilización no consiste en copiar código sin analizarlo. Antes de incorporar un componente debe comprobarse que sea necesario, compatible, seguro y mantenible.

### Diseñar para diferentes usuarios

Un producto responsable debe poder utilizarse desde diferentes dispositivos, conexiones y situaciones personales.

Esto implica considerar:

- La accesibilidad.
- El diseño adaptable.
- Las conexiones lentas.
- Los dispositivos con pocas prestaciones.
- La claridad de la información.
- La facilidad de navegación.

Una aplicación ligera y accesible reduce la exclusión y puede prolongar la utilización de dispositivos antiguos.

## 5.3. Decisiones de ecodiseño

| Decisión inicial { .table-main-column .table-bg-principal .table-cl-secundario } | Aplicación del ecodiseño { .table-bg-principal .table-cl-secundario } |
|---|---|
| **Definir las funcionalidades** | Incluir únicamente aquellas que respondan a una necesidad real. |
| **Seleccionar las tecnologías** | Elegir tecnologías mantenibles, compatibles y adecuadas al proyecto. |
| **Diseñar la arquitectura** | Separar los componentes para poder actualizarlos de forma independiente. |
| **Preparar los contenidos** | Optimizar imágenes, vídeos, fuentes y documentos. |
| **Gestionar los datos** | Recopilar y conservar solamente los datos necesarios. |
| **Diseñar la interfaz** | Crear una interfaz accesible, sencilla y adaptable. |
| **Contratar la infraestructura** | Ajustar los recursos a la demanda real del servicio. |
| **Planificar el mantenimiento** | Documentar, probar y actualizar el producto periódicamente. |
| **Preparar la retirada** | Permitir exportar los datos y eliminar los recursos que ya no sean necesarios. |

## 5.4. El proceso de ecodiseño

Aplicar el ecodiseño requiere seguir un proceso ordenado.

### 1. Identificar la necesidad

Antes de diseñar la solución debe definirse el problema que se quiere resolver y las personas que utilizarán el producto.

### 2. Analizar los posibles impactos

Se estudian los recursos que necesitará el producto durante su desarrollo, uso, mantenimiento y retirada.

### 3. Establecer criterios de diseño

Se fijan condiciones que deberá cumplir el producto.

Por ejemplo:

- Tamaño máximo de las páginas.
- Compatibilidad mínima.
- Periodo de mantenimiento.
- Nivel de accesibilidad.
- Consumo máximo de almacenamiento.
- Posibilidad de exportar los datos.

### 4. Diseñar y desarrollar

Las decisiones anteriores se incorporan a la arquitectura, la interfaz, el código, los contenidos y la infraestructura.

### 5. Comprobar el resultado

Una vez desarrollado el producto, se verifica si los criterios establecidos se han cumplido.

Para ello deben utilizarse datos medibles, como el tamaño de las páginas, el tiempo de carga, las peticiones realizadas o los recursos consumidos.

## 5.5. Ejemplo aplicado a FestWeb

FestWeb quiere añadir una galería con imágenes y vídeos de los festivales.

Una solución sin criterios de ecodiseño podría:

- Subir todas las imágenes en su resolución original.
- Reproducir los vídeos automáticamente.
- Cargar toda la galería al abrir la página.
- Utilizar varias bibliotecas para crear los efectos visuales.
- Duplicar los archivos en diferentes apartados.

Una solución basada en ecodiseño podría:

- Generar imágenes adaptadas a diferentes tamaños de pantalla.
- Utilizar formatos optimizados.
- Mostrar una imagen de previsualización para cada vídeo.
- Cargar los contenidos cuando el usuario los solicite.
- Reutilizar los mismos archivos mediante referencias.
- Utilizar únicamente las bibliotecas necesarias.
- Establecer un procedimiento para retirar contenidos antiguos.

Las dos soluciones ofrecen una galería, pero la segunda necesita menos recursos y resulta más fácil de mantener.
