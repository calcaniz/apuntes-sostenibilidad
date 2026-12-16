---
title: A05.03 · Una web más ligera
---

# A05.03. Una web más ligera

Es el momento de actuar. Vais a **optimizar una página real** y a demostrar con mediciones que pesa menos, funciona igual y es más accesible.

Podéis usar una página de un proyecto vuestro o la página de práctica de FestWeb. Los resultados se registran en el **Laboratorio de la web ligera**.

## 1. Información de la actividad

| Elemento { .table-full-container .table-content .table-bg-principal .table-cl-secundario } | Descripción { .table-bg-principal .table-cl-secundario } |
|---|---|
| **Tipo** { .table-main-column .table-bg-principal .table-cl-secundario } | Actividad práctica en la tutoría colectiva |
| **Duración** { .table-main-column .table-bg-principal .table-cl-secundario } | 1 hora |
| **Agrupamiento** { .table-main-column .table-bg-principal .table-cl-secundario } | Grupos con el alumnado presente en la sesión |
| **Herramienta** { .table-main-column .table-bg-principal .table-cl-secundario } | Laboratorio de la web ligera (en esta página) |
| **Criterios** { .table-main-column .table-bg-principal .table-cl-secundario } | CE05-e y CE05-f |
| **Entrega** { .table-main-column .table-bg-principal .table-cl-secundario } | Informe PDF individual, en Aules |

## 2. Antes de la sesión

Esta actividad sigue el modelo de **aula invertida**. Antes de la tutoría colectiva, cada persona debe:

1. Ver el vídeo de la unidad sobre el apartado [5. Estrategias sostenibles](05-estrategias-sostenibles.md).
2. Elegir la página que va a mejorar y hacer una copia de seguridad.
3. Hacer la **medición inicial** y traer anotados cuatro datos: peso, peticiones, rendimiento y accesibilidad.

### Cómo hacer la medición inicial

1. Abre la página en **Chrome**, en una ventana de incógnito y desde un **servidor local** (por ejemplo, con la extensión Live Server de Visual Studio Code).
2. Abre las herramientas de desarrollo (tecla F12), entra en **Red** y marca **Inhabilitar caché**.
3. Recarga, espera diez segundos y anota abajo el **número de peticiones** y los **datos transferidos**.
4. Entra en **Lighthouse**, elige *Ordenador* y anota **Rendimiento** y **Accesibilidad**.

Si tienes tiempo, adelanta una mejora. En la sesión juntaréis las de todo el grupo.

La sesión comienza con un **billete de entrada** de cinco preguntas sobre el vídeo.

!!! bloque-descriptivo "Si no tienes un proyecto propio"
    Descarga la [página de práctica de FestWeb (zip, 3 MB)](../assets/up05/festweb-practica.zip). Funciona, pero está hecha sin pensar en el peso ni en la accesibilidad. El archivo `LEEME.txt` explica cómo abrirla y qué funciones debe conservar.


## 3. Laboratorio de la web ligera

[Abrir el laboratorio en una pestaña nueva](../assets/up05/a0503-web-mas-ligera.html){ .md-button .md-button--primary target="_blank" }

<iframe src="../../assets/up05/a0503-web-mas-ligera.html"
        title="Laboratorio de la web ligera · A05.03"
        style="width:100%;height:880px;border:1px solid #d9c9b6;border-radius:8px"
        loading="lazy"></iframe>

| Pestaña { .table-full-container .table-content .table-bg-principal .table-cl-secundario } | Qué hay que hacer { .table-bg-principal .table-cl-secundario } | Tiempo orientativo { .table-bg-principal .table-cl-secundario } |
|---|---|---|
| **0. Equipo** { .table-main-column .table-bg-principal .table-cl-secundario } | Escribir el nombre de la consultora y sus integrantes. | 2 min |
| **1. Billete de entrada** { .table-main-column .table-bg-principal .table-cl-secundario } | Responder cinco preguntas sobre el vídeo. Solo hay un intento por pregunta. | 4 min |
| **2. Revisión de código** { .table-main-column .table-bg-principal .table-cl-secundario } | Elegir la medida que corrige ocho fragmentos de código. | 8 min |
| **3. Antes y después** { .table-main-column .table-bg-principal .table-cl-secundario } | Registrar la medición inicial y, al terminar, la final. | 6 min |
| **4. Tres mejoras** { .table-main-column .table-bg-principal .table-cl-secundario } | Aplicar y documentar tres mejoras de tipos diferentes. | 25 min |
| **5. Más allá del código** { .table-main-column .table-bg-principal .table-cl-secundario } | Proponer estrategias para equipos, servidor, IA y hábitos. | 7 min |
| **6. Informe** { .table-main-column .table-bg-principal .table-cl-secundario } | Cada persona responde su pregunta individual y descarga su PDF. | 8 min |

Funcionamiento:

1. Repartíos las mejoras: una persona con las imágenes, otra con el código, otra con la accesibilidad.
2. Medid siempre **en las mismas condiciones**. Si cambian, los datos no se pueden comparar.
3. Después de cada mejora, comprobad que la página **sigue funcionando**.
4. Las mejoras y las estrategias las corrige el profesorado.
5. El trabajo se guarda en el navegador. Para seguir en otro ordenador, descargad el **expediente** en la pestaña 0 y cargadlo allí.

## 4. Entrega

Al terminar, **cada persona del grupo** abre la pestaña **6. Informe**, selecciona su nombre, responde la pregunta individual y descarga su PDF:

`A05.03_Nombre_Apellido.pdf`

Súbelo a la tarea correspondiente de Aules. El informe incluye el trabajo del grupo, tu respuesta individual y un código de comprobación.

!!! bloque-descriptivo "Si falta alguien del grupo"
    Si una persona tiene que irse antes de terminar, puede descargar su informe en cualquier momento: las tareas pendientes aparecerán como tales.

## 5. Puesta en común

1. ¿Qué mejora ha ahorrado más KB? ¿Cuánto tiempo ha costado?
2. ¿Alguna mejora ha empeorado otra cosa?
3. ¿Ha subido igual la puntuación de Lighthouse que el ahorro de peso? ¿Por qué?
4. ¿Qué comprobación añadiríais a todos vuestros proyectos?
