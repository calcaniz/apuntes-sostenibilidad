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

    classDef proceso fill:#ff9944,stroke:#81501c,color:#3d260d,stroke-width:2px;

    class A,B,C,D,E proceso;
```

Cada una de estas fases necesita recursos y puede incorporar criterios de sostenibilidad.

!!! salto-pagina-pdf ""

## 7.2. Fases del proceso y decisiones sostenibles

| Fase { .table-main-column .table-bg-principal .table-cl-secundario } | Qué se hace { .table-bg-principal .table-cl-secundario } | Decisiones sostenibles { .table-bg-principal .table-cl-secundario } |
|---|---|---|
| **Planificación** | Se define el problema, las necesidades de las personas usuarias y los requisitos. | Evitar funciones que no aporten valor, calcular los recursos necesarios y prever la duración y el mantenimiento. |
| **Diseño** | Se organizan la arquitectura, los datos y la interfaz. | Separar los componentes, reutilizar los existentes y fijar la compatibilidad y la accesibilidad. |
| **Desarrollo** | Se construye el producto. | Usar solo las bibliotecas necesarias, evitar el código duplicado, optimizar los contenidos, documentar y usar control de versiones. |
| **Pruebas y publicación** | Se comprueba el producto y se despliega. | Medir el tiempo de carga, el peso de las páginas y la accesibilidad, y ajustar el alojamiento a la demanda real. |
| **Mantenimiento y mejora** | Se corrigen errores y se adapta el producto a nuevas necesidades. | Instalar las actualizaciones de seguridad, retirar funciones y datos que ya no se usan y revisar los recursos contratados. |

Algunos recursos no se ven a primera vista. Una biblioteca gratuita no tiene coste de compra, pero puede aumentar el tamaño de la aplicación y obligar a actualizarla en el futuro. Del mismo modo, contratar más capacidad de servidor de la necesaria no mejora automáticamente el servicio y aumenta su coste y su consumo.

!!! bloque-descriptivo "Importante"
    El objetivo no es escribir la menor cantidad posible de código, sino crear una solución comprensible, eficiente y fácil de mantener durante toda su vida útil.

!!! salto-pagina-pdf ""

## 7.3. Criterios de sostenibilidad

Los **criterios de sostenibilidad** son condiciones que se utilizan para tomar decisiones y comprobar si un proceso se está realizando de forma responsable.

| Criterio { .table-main-column .table-bg-principal .table-cl-secundario } | Pregunta que debemos plantearnos { .table-bg-principal .table-cl-secundario } | Ejemplo digital { .table-bg-principal .table-cl-secundario } |
|---|---|---|
| **Necesidad** | ¿El producto o la función son realmente necesarios? | No añadir una reproducción automática si la persona usuaria no la necesita. |
| **Eficiencia** | ¿Puede realizarse la misma tarea utilizando menos recursos? | Reducir el tamaño de las imágenes. |
| **Duración** | ¿Podrá utilizarse y mantenerse durante un periodo razonable? | Mantener actualizadas las dependencias del proyecto. |
| **Reutilización** | ¿Pueden aprovecharse componentes o recursos existentes? | Reutilizar un componente de navegación. |
| **Compatibilidad** | ¿Funcionará en diferentes dispositivos y sistemas? | Evitar requisitos técnicos innecesarios. |
| **Accesibilidad** | ¿Puede utilizarlo el mayor número posible de personas? | Permitir la navegación mediante teclado. |
| **Mantenimiento** | ¿Podrá modificarse sin sustituir el producto completo? | Utilizar una arquitectura modular. |
| **Trazabilidad** | ¿Podemos conocer las decisiones y cambios realizados? | Utilizar control de versiones y documentación. |
| **Retirada** | ¿Se ha previsto qué ocurrirá cuando deje de utilizarse? | Permitir exportar y eliminar los datos. |

!!! salto-pagina-pdf ""

## 7.4. Selección de proveedores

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

!!! bloque-descriptivo "Certificaciones que pueden ayudar a elegir"
    - **ISO 14001:** sistema de gestión ambiental de la empresa.
    - **ISO 50001:** sistema de gestión de la energía.
    - **EPEAT** y **TCO Certified:** sellos para equipos informáticos más eficientes, duraderos y reparables.
    - **Garantías de origen:** acreditan que la electricidad contratada procede de fuentes renovables.
    - **Código de Conducta Europeo para Centros de Datos:** buenas prácticas de eficiencia energética en los centros de datos.

!!! salto-pagina-pdf ""

## 7.5. Indicadores del proceso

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

!!! salto-pagina-pdf ""

## 7.6. Ejemplo: proceso productivo de FestWeb

| Fase { .table-main-column .table-bg-principal .table-cl-secundario } | Decisión de FestWeb { .table-bg-principal .table-cl-secundario } | Criterio aplicado { .table-bg-principal .table-cl-secundario } |
|---|---|---|
| **Planificación** | Se priorizan las funciones que más necesitan las personas usuarias. | Necesidad. |
| **Diseño** | La aplicación se divide en componentes independientes. | Mantenimiento. |
| **Desarrollo** | Se reutilizan estilos y componentes comunes. | Reutilización. |
| **Contenidos** | Las imágenes se preparan en varios tamaños. | Eficiencia. |
| **Pruebas** | Se comprueba el funcionamiento con teclado y móvil. | Accesibilidad y compatibilidad. |
| **Publicación** | El alojamiento se ajusta al número esperado de visitas. | Uso eficiente de recursos. |
| **Mantenimiento** | Se revisan dependencias, contenidos y copias. | Duración y seguridad. |
| **Retirada** | Los eventos pueden exportarse antes de cerrar el servicio. | Recuperación de datos. |

!!! bloque-descriptivo "Pregunta de reflexión"
    ¿Qué fase del proceso productivo sería más difícil de corregir si no se hubieran aplicado criterios de sostenibilidad desde el principio?

!!! salto-pagina-pdf ""
