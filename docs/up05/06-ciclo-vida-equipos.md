---
title: UP05 · Actividad informática sostenible · Ciclo de vida de los equipos
---

# 6. Ciclo de vida de los equipos

En la UP04 analizamos el [ciclo de vida](../up04/06-ciclo-vida-producto.md) de una aplicación. Ahora lo haremos con los equipos que utilizamos para trabajar. Nos interesa una pregunta: **¿qué podemos decidir nosotros en cada etapa?**

## 6.1. Etapas y decisiones

```mermaid
flowchart LR
    A["Necesidad<br>y compra"] --> B["Puesta<br>en marcha"]
    B --> C["Uso y<br>mantenimiento"]
    C --> D["Segunda<br>vida"]
    D --> E["Residuo<br>y reciclaje"]
    D -. "Vuelve a usarse" .-> C

    classDef etapa fill:#ff9944,stroke:#81501c,color:#3d260d,stroke-width:2px;
    classDef final fill:#ffe4cc,stroke:#81501c,color:#3d260d,stroke-width:2px;

    class A,B,C,D etapa;
    class E final;
```

| Etapa { .table-full-container .table-content .table-bg-principal .table-cl-secundario } | Decisión { .table-bg-principal .table-cl-secundario } | Criterio de sostenibilidad { .table-bg-principal .table-cl-secundario } |
|---|---|---|
| **Necesidad y compra** { .table-main-column .table-bg-principal .table-cl-secundario } | ¿Hace falta? ¿Nuevo o reacondicionado? | Necesidad, duración y reparabilidad. |
| **Puesta en marcha** { .table-main-column .table-bg-principal .table-cl-secundario } | ¿Qué sistema y qué ajustes de energía? | Eficiencia y compatibilidad. |
| **Uso y mantenimiento** { .table-main-column .table-bg-principal .table-cl-secundario } | ¿Quién lo cuida y cuándo se revisa? | Mantenimiento y trazabilidad. |
| **Segunda vida** { .table-main-column .table-bg-principal .table-cl-secundario } | ¿Puede servir para otra tarea o persona? | Reutilización. |
| **Residuo** { .table-main-column .table-bg-principal .table-cl-secundario } | ¿A quién se entrega? | Cumplimiento de la norma y recuperación de materiales. |

!!! salto-pagina-pdf ""

## 6.2. Comprar con criterio

Casi toda la huella de un equipo se decide el día que se compra. Una **compra responsable** pide por escrito lo que quiere:

- **Reparable:** batería, memoria y disco que se puedan cambiar.
- **Con soporte:** años de actualizaciones de seguridad garantizados.
- **Con repuestos:** piezas disponibles y manual de reparación.
- **Eficiente:** etiqueta energética, EPEAT o TCO Certified.
- **Con final previsto:** el proveedor recoge los equipos retirados y entrega el justificante.

!!! bloque-descriptivo "Del deseo al requisito"
    «Queremos portátiles ecológicos» no se puede exigir a nadie. «Memoria ampliable, batería sustituible y cinco años de actualizaciones de seguridad» sí se puede comprobar.

## 6.3. El inventario

No se puede cuidar lo que no se conoce. Un inventario sencillo evita compras innecesarias y equipos olvidados.

| Dato { .table-full-container .table-content .table-bg-principal .table-cl-secundario } | Para qué sirve { .table-bg-principal .table-cl-secundario } |
|---|---|
| **Código y modelo** { .table-main-column .table-bg-principal .table-cl-secundario } | Identificar el equipo y buscar repuestos. |
| **Fecha de compra** { .table-main-column .table-bg-principal .table-cl-secundario } | Saber su edad y si tiene garantía. |
| **Estado y averías** { .table-main-column .table-bg-principal .table-cl-secundario } | Decidir si se repara. |
| **Fin del soporte** { .table-main-column .table-bg-principal .table-cl-secundario } | Anticipar problemas de seguridad. |
| **Destino final** { .table-main-column .table-bg-principal .table-cl-secundario } | Demostrar qué se hizo con él. |

!!! salto-pagina-pdf ""

## 6.4. Decidir el destino de un equipo

Las preguntas se hacen **en orden**. En cuanto una respuesta es «sí», ese es el destino.

1. ¿Puede **seguir** en su puesto?
2. ¿Puede seguir si lo **reparamos o ampliamos**?
3. ¿Sirve para **otra tarea** más sencilla?
4. ¿Le sirve a **otra persona o entidad**?
5. ¿Tiene **piezas** aprovechables?
6. Si todo es «no», es un **residuo** y se entrega a quien puede tratarlo.

Es la [jerarquía de residuos](../up02/03-retos-ambientales.md#35-la-generacion-de-residuos) aplicada a la informática.

## 6.5. Retirar un equipo sin riesgos

Antes de donar, vender o reciclar un equipo hay que proteger los datos que guarda. El orden es importante:

1. **Copiar** lo que haya que conservar y comprobar que la copia funciona.
2. **Cerrar sesión** en las cuentas y liberar las licencias.
3. **Borrar de forma segura.** Formatear no basta. En un disco SSD se usa el borrado seguro del fabricante o se cifra y se destruye la clave.
4. **Retirar** tarjetas, memorias USB y etiquetas con datos.
5. **Entregar** a la entidad o al gestor y pedir el **justificante**.
6. **Anotar** el destino en el inventario.

!!! bloque-descriptivo "Un descuido muy caro"
    Donar un portátil con datos personales sin borrar es una brecha de seguridad. La buena intención ambiental no evita la responsabilidad de protección de datos.

!!! salto-pagina-pdf ""

## 6.6. Los procesos de trabajo de un equipo de desarrollo

Además de equipos, una empresa web tiene **procesos** que se repiten. En todos se pueden aplicar los [criterios de sostenibilidad](../up04/07-procesos-productivos-sostenibles.md#73-criterios-de-sostenibilidad) de la UP04.

| Proceso { .table-full-container .table-content .table-bg-principal .table-cl-secundario } | Criterio aplicado { .table-bg-principal .table-cl-secundario } | Ejemplo { .table-bg-principal .table-cl-secundario } |
|---|---|---|
| **Alta de una persona** { .table-main-column .table-bg-principal .table-cl-secundario } | Reutilización | Se le asigna un equipo del inventario antes de comprar. |
| **Revisión de código** { .table-main-column .table-bg-principal .table-cl-secundario } | Eficiencia | Se comprueba el peso de la página en cada cambio. |
| **Despliegue** { .table-main-column .table-bg-principal .table-cl-secundario } | Necesidad | Los entornos de prueba se apagan solos. |
| **Incidencias** { .table-main-column .table-bg-principal .table-cl-secundario } | Duración | Se repara antes de sustituir. |
| **Baja de un servicio** { .table-main-column .table-bg-principal .table-cl-secundario } | Retirada | Se exportan los datos y se borra lo que sobra. |

!!! bloque-descriptivo "Pregunta de reflexión"
    ¿Qué proceso de tu clase se repite más veces a lo largo del curso? ¿Qué criterio le falta?
