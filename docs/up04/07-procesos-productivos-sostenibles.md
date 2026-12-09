---
title: UP04 · Ecodiseño y economía circular en productos digitales · Procesos productivos sostenibles
---

# 7. Procesos productivos sostenibles

En el apartado anterior analizamos las etapas del ciclo de vida de un producto. Ahora nos centraremos en los **procesos productivos**, es decir, en las actividades necesarias para crear, publicar y mantener ese producto.

Un proceso productivo transforma unas entradas —como materiales, energía, datos o trabajo— en un producto o servicio.

En el sector digital, el resultado puede ser una página web, una aplicación, una base de datos o un servicio en línea.

!!! bloque-descriptivo "Idea clave"
    El ciclo de vida muestra el recorrido completo del producto. Los procesos productivos explican las tareas, recursos y decisiones necesarias para hacerlo posible.

## 7.1. El proceso de producción digital

El desarrollo de un producto digital puede representarse mediante el siguiente proceso:

```mermaid
flowchart LR
    A["Planificar<br>necesidades"] --> B["Diseñar<br>la solución"]
    B --> C["Desarrollar<br>el producto"]
    C --> D["Probar y<br>publicar"]
    D --> E["Mantener<br>y mejorar"]

    classDef proceso fill:#ff9944,stroke:#81501c,color:#ffffff,stroke-width:2px;

    class A,B,C,D,E proceso;
```

Cada una de estas fases necesita recursos y puede incorporar criterios de sostenibilidad.

## 7.2. Planificación

Durante la planificación se define qué problema debe resolver el producto y qué funciones serán necesarias.

Las principales decisiones son:

- Identificar las necesidades reales de los usuarios.
- Evitar funcionalidades que no aporten valor.
- Establecer los requisitos del producto.
- Calcular los recursos necesarios.
- Determinar su duración prevista.
- Planificar el mantenimiento.
- Establecer criterios de sostenibilidad.

Una planificación incorrecta puede provocar que se desarrollen funciones que no se utilizan o que se contrate una infraestructura mayor de la necesaria.

## 7.3. Diseño

Durante el diseño se decide cómo se organizará el producto y cómo podrán utilizarlo las personas.

En esta fase se determina:

- La arquitectura de la aplicación.
- La organización de la información.
- La estructura de los datos.
- La interfaz.
- Los componentes que podrán reutilizarse.
- Los dispositivos y navegadores compatibles.
- Los criterios de accesibilidad.
- La forma en la que se mantendrá el producto.

Las decisiones de diseño condicionan el consumo de recursos y la posibilidad de actualizar la aplicación en el futuro.

## 7.4. Desarrollo

Durante el desarrollo se construye el producto.

Para conseguir un proceso más sostenible se puede:

- Reutilizar componentes existentes.
- Utilizar únicamente las bibliotecas necesarias.
- Mantener una estructura clara.
- Evitar código duplicado.
- Optimizar imágenes y otros contenidos.
- Documentar las decisiones importantes.
- Utilizar control de versiones.
- Automatizar tareas repetitivas.
- Eliminar archivos y versiones que ya no sean necesarios.

El objetivo no es escribir la menor cantidad posible de código, sino crear una solución comprensible, eficiente y fácil de mantener.

## 7.5. Pruebas y publicación

Antes de publicar el producto debe comprobarse que cumple los requisitos definidos.

Las pruebas pueden verificar:

- El funcionamiento de las características principales.
- La compatibilidad con diferentes dispositivos.
- La accesibilidad.
- El tiempo de carga.
- El tamaño de las páginas.
- El número de peticiones al servidor.
- La seguridad.
- El consumo de almacenamiento.
- La capacidad para recuperar los datos.

Después, la aplicación se despliega en la infraestructura seleccionada.

Esta infraestructura debe ajustarse a las necesidades reales. Contratar más capacidad de la necesaria no mejora automáticamente el servicio y puede aumentar su coste y consumo.

## 7.6. Mantenimiento y mejora

Un producto digital necesita mantenimiento durante toda su vida útil.

Este proceso incluye:

- Corregir errores.
- Instalar actualizaciones de seguridad.
- Revisar el rendimiento.
- Adaptar la aplicación a nuevas necesidades.
- Eliminar funciones que ya no se utilizan.
- Actualizar la documentación.
- Revisar los recursos contratados.
- Comprobar las copias de seguridad.
- Retirar contenidos y datos innecesarios.

El mantenimiento evita que una aplicación quede obsoleta y tenga que sustituirse completamente.

## 7.7. Criterios de sostenibilidad

Los **criterios de sostenibilidad** son condiciones que se utilizan para tomar decisiones y comprobar si un proceso se está realizando de forma responsable.

| Criterio { .table-main-column .table-bg-principal .table-cl-secundario } | Pregunta que debemos plantearnos { .table-bg-principal .table-cl-secundario } | Ejemplo digital { .table-bg-principal .table-cl-secundario } |
|---|---|---|
| **Necesidad** | ¿El producto o la función son realmente necesarios? | No añadir una reproducción automática si el usuario no la necesita. |
| **Eficiencia** | ¿Puede realizarse la misma tarea utilizando menos recursos? | Reducir el tamaño de las imágenes. |
| **Duración** | ¿Podrá utilizarse y mantenerse durante un periodo razonable? | Mantener actualizadas las dependencias del proyecto. |
| **Reutilización** | ¿Pueden aprovecharse componentes o recursos existentes? | Reutilizar un componente de navegación. |
| **Compatibilidad** | ¿Funcionará en diferentes dispositivos y sistemas? | Evitar requisitos técnicos innecesarios. |
| **Accesibilidad** | ¿Puede utilizarlo el mayor número posible de personas? | Permitir la navegación mediante teclado. |
| **Mantenimiento** | ¿Podrá modificarse sin sustituir el producto completo? | Utilizar una arquitectura modular. |
| **Trazabilidad** | ¿Podemos conocer las decisiones y cambios realizados? | Utilizar control de versiones y documentación. |
| **Retirada** | ¿Se ha previsto qué ocurrirá cuando deje de utilizarse? | Permitir exportar y eliminar los datos. |

## 7.8. Recursos utilizados por el proceso

Para analizar un proceso productivo debemos identificar sus entradas y salidas.

| Elemento { .table-main-column .table-bg-principal .table-cl-secundario } | Ejemplos en el desarrollo web { .table-bg-principal .table-cl-secundario } |
|---|---|
| **Equipos** | Ordenadores, servidores y dispositivos de prueba. |
| **Energía** | Electricidad utilizada por los equipos y centros de datos. |
| **Software** | Editores, sistemas operativos, bibliotecas y plataformas. |
| **Datos** | Bases de datos, imágenes, vídeos, documentos y copias. |
| **Servicios** | Alojamiento, dominios, almacenamiento y herramientas externas. |
| **Trabajo** | Diseño, programación, pruebas, documentación y mantenimiento. |
| **Resultados** | Aplicación publicada, datos procesados y documentación generada. |
| **Residuos** | Equipos sustituidos, archivos duplicados y recursos abandonados. |

Este análisis permite descubrir recursos que no son visibles a primera vista.

Por ejemplo, una biblioteca gratuita no tiene un coste de compra, pero puede aumentar el tamaño de la aplicación y necesitar futuras actualizaciones.

## 7.9. Selección de proveedores

Una parte del proceso puede depender de empresas externas.

Al seleccionar un proveedor se pueden valorar cuestiones como:

- Consumo energético de sus infraestructuras.
- Origen de la energía utilizada.
- Posibilidad de ajustar los recursos contratados.
- Ubicación de los centros de datos.
- Duración del soporte.
- Posibilidad de exportar los datos.
- Utilización de formatos estándar.
- Transparencia de la información.
- Condiciones laborales y sociales.
- Procedimiento de eliminación de los datos.

Elegir un proveedor únicamente por su precio puede generar problemas de dependencia, mantenimiento o migración.

## 7.10. Indicadores del proceso

Los criterios deben transformarse, siempre que sea posible, en datos medibles.

| Criterio { .table-main-column .table-bg-principal .table-cl-secundario } | Posible indicador { .table-bg-principal .table-cl-secundario } |
|---|---|
| **Eficiencia** | Tamaño medio de las páginas. |
| **Transferencia** | Datos enviados por cada visita. |
| **Mantenimiento** | Tiempo necesario para corregir una incidencia. |
| **Reutilización** | Porcentaje de componentes reutilizados. |
| **Compatibilidad** | Número de dispositivos o navegadores compatibles. |
| **Accesibilidad** | Número de errores detectados durante la revisión. |
| **Almacenamiento** | Espacio ocupado por datos y copias. |
| **Infraestructura** | Porcentaje de recursos contratados que se utilizan realmente. |

Un indicador no explica por sí solo si un producto es sostenible, pero permite comprobar su evolución y detectar posibles mejoras.

## 7.11. Ejemplo: proceso productivo de FestWeb

| Fase { .table-main-column .table-bg-principal .table-cl-secundario } | Decisión de FestWeb { .table-bg-principal .table-cl-secundario } | Criterio aplicado { .table-bg-principal .table-cl-secundario } |
|---|---|---|
| **Planificación** | Se priorizan las funciones que utilizará el alumnado. | Necesidad. |
| **Diseño** | La aplicación se divide en componentes independientes. | Mantenimiento. |
| **Desarrollo** | Se reutilizan estilos y componentes comunes. | Reutilización. |
| **Contenidos** | Las imágenes se preparan en varios tamaños. | Eficiencia. |
| **Pruebas** | Se comprueba el funcionamiento con teclado y móvil. | Accesibilidad y compatibilidad. |
| **Publicación** | El alojamiento se ajusta al número esperado de visitas. | Uso eficiente de recursos. |
| **Mantenimiento** | Se revisan dependencias, contenidos y copias. | Duración y seguridad. |
| **Retirada** | Los eventos pueden exportarse antes de cerrar el servicio. | Recuperación de datos. |

!!! bloque-descriptivo "Pregunta de reflexión"
    ¿Qué fase del proceso productivo sería más difícil de corregir si no se hubieran aplicado criterios de sostenibilidad desde el principio?