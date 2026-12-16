---
title: UP05 · Actividad informática sostenible · Estrategias sostenibles
---

# 5. Estrategias sostenibles

Ya sabemos medir. Ahora toca actuar, empezando por lo que más pesa. Este apartado recoge medidas que puedes aplicar esta misma semana, con los [principios de ecodiseño](../up04/05-ecodiseno-productos-digitales.md#52-principios-de-ecodiseno-digital) de la UP04 como guía.

## 5.1. Por dónde empezar

| Prioridad { .table-full-container .table-content .table-bg-principal .table-cl-secundario } | Estrategia { .table-bg-principal .table-cl-secundario } | Por qué { .table-bg-principal .table-cl-secundario } |
|---|---|---|
| **1** { .table-main-column .table-bg-principal .table-cl-secundario } | Alargar la vida de los equipos | Suele ser la mayor parte de la huella personal. |
| **2** { .table-main-column .table-bg-principal .table-cl-secundario } | Apagar y ajustar lo que está siempre encendido | Las horas multiplican el consumo. |
| **3** { .table-main-column .table-bg-principal .table-cl-secundario } | Reducir lo que enviamos a muchas personas | Una página se descarga miles de veces. |
| **4** { .table-main-column .table-bg-principal .table-cl-secundario } | Ordenar datos y hábitos | Ahorra poco por persona, pero evita que todo crezca sin control. |

!!! bloque-descriptivo "Idea clave"
    Una hora optimizando una página con 20.000 visitas al mes sirve más que un año borrando correos.

!!! salto-pagina-pdf ""

## 5.2. Equipos

- **Mantener:** limpiar ventiladores, cambiar la pasta térmica y vigilar la batería.
- **Ampliar:** más memoria o un disco SSD dan años de vida a un portátil lento.
- **Cambiar el sistema:** una distribución ligera de Linux recupera equipos que ya no admiten Windows.
- **Ajustar la energía:** pantalla a un brillo razonable, suspensión a los 10 minutos y apagado al final del día.
- **Cuidar la batería:** evitar el calor y, si el equipo está siempre enchufado, limitar la carga al 80 %.

## 5.3. Código y contenidos web

Estas medidas las puedes comprobar en la pestaña **Red** (*Network*) del navegador.

| Medida { .table-full-container .table-content .table-bg-principal .table-cl-secundario } | Cómo se hace { .table-bg-principal .table-cl-secundario } |
|---|---|
| **Imágenes al tamaño que se ven** { .table-main-column .table-bg-principal .table-cl-secundario } | Si se muestra a 600 px, no subas una de 4.000 px. Usa `srcset` para varios tamaños. |
| **Formatos modernos** { .table-main-column .table-bg-principal .table-cl-secundario } | WebP o AVIF en lugar de PNG para fotografías. |
| **Carga diferida** { .table-main-column .table-bg-principal .table-cl-secundario } | `loading="lazy"` en lo que no se ve al entrar. Nunca en la imagen principal. |
| **Menos librerías** { .table-main-column .table-bg-principal .table-cl-secundario } | Antes de instalar una, mira si el navegador ya lo hace: `fetch`, `Intl`, `<dialog>`, CSS Grid. |
| **Código que se usa** { .table-main-column .table-bg-principal .table-cl-secundario } | Minificar, eliminar CSS sobrante e importar solo lo necesario. |
| **Caché** { .table-main-column .table-bg-principal .table-cl-secundario } | Los archivos que no cambian no deberían descargarse dos veces. |
| **Vídeo bajo demanda** { .table-main-column .table-bg-principal .table-cl-secundario } | Una imagen y un botón. Sin reproducción automática. |
| **Tipografías** { .table-main-column .table-bg-principal .table-cl-secundario } | Una familia, dos grosores y formato WOFF2, o las del sistema. |

!!! salto-pagina-pdf ""

### Un ejemplo con código

Antes:

```html
<img src="cartel.png">
<video src="promo.mp4" autoplay loop></video>
```

Después:

```html
<img src="cartel-800.webp"
     srcset="cartel-400.webp 400w, cartel-800.webp 800w"
     sizes="(max-width: 600px) 100vw, 600px"
     width="800" height="450"
     alt="Cartel del festival: 12 de junio, entrada libre">
<video src="promo.mp4" poster="promo.webp" controls preload="none"></video>
```

La segunda versión descarga mucho menos y, además, es **accesible**: la imagen tiene texto alternativo y el vídeo no empieza solo.

## 5.4. Servidores y despliegue

- **Contratar lo que se usa.** Revisar cada pocos meses la capacidad y apagar los entornos de prueba por la noche.
- **Menos trabajo repetido.** Usar caché, índices en la base de datos y paginación.
- **Integración continua con cabeza.** No hace falta ejecutar todas las pruebas si solo ha cambiado un texto.
- **Copias con plazo.** Por ejemplo, 7 diarias, 4 semanales y 12 mensuales. Después, se borran.
- **Elegir bien el proveedor**, con los [criterios del apartado 7.4 de la UP04](../up04/07-procesos-productivos-sostenibles.md#74-seleccion-de-proveedores).

!!! salto-pagina-pdf ""

## 5.5. Trabajo diario y hábitos

- Compartir un **enlace** en lugar de enviar el mismo archivo a diez personas.
- Imprimir solo si es necesario, a doble cara.
- Ver vídeos en la calidad que necesita la pantalla y por wifi mejor que por datos móviles.
- Pedir a la IA lo que de verdad aporta y reutilizar las respuestas.
- Revisar una vez al trimestre las copias, las fotos repetidas y las cuentas que ya no usamos.

## 5.6. Cuidado con las soluciones que trasladan el impacto

| Parece buena idea { .table-full-container .table-content .table-bg-principal .table-cl-secundario } | El problema { .table-bg-principal .table-cl-secundario } |
|---|---|
| Cambiar todos los equipos por otros más eficientes { .table-main-column .table-bg-principal .table-cl-secundario } | El ahorro eléctrico casi nunca compensa fabricar uno nuevo. |
| Guardar una web con las imágenes muy comprimidas { .table-main-column .table-bg-principal .table-cl-secundario } | Si no se ven bien, la página no cumple su función. |
| Dejar de actualizar para no descargar datos { .table-main-column .table-bg-principal .table-cl-secundario } | Aparecen fallos de seguridad. |
| Pasar todo a la nube «porque es verde» { .table-main-column .table-bg-principal .table-cl-secundario } | El consumo no desaparece: cambia de sitio y deja de verse. |

## 5.7. Comprobar el resultado

Una mejora está terminada cuando se puede enseñar así:

| Qué se ha medido { .table-full-container .table-content .table-bg-principal .table-cl-secundario } | Antes { .table-bg-principal .table-cl-secundario } | Después { .table-bg-principal .table-cl-secundario } | Mejora { .table-bg-principal .table-cl-secundario } |
|---|---|---|---|
| **Peso de la página** { .table-main-column .table-bg-principal .table-cl-secundario } | 4.200 KB | 900 KB | −79 % |
| **Peticiones** { .table-main-column .table-bg-principal .table-cl-secundario } | 48 | 17 | −65 % |
| **Accesibilidad (Lighthouse)** { .table-main-column .table-bg-principal .table-cl-secundario } | 71 | 96 | +25 puntos |

La reducción en porcentaje se calcula así:

```text
reducción (%) = (antes − después) ÷ antes × 100
```

!!! bloque-descriptivo "Pregunta de reflexión"
    Has reducido el peso de tu web un 70 % y ahora recibe el triple de visitas. ¿Ha bajado el impacto total? ¿Ha merecido la pena?
