---
title: UP06 · Plan de sostenibilidad de una empresa tecnológica · Métricas y estándares
---

# 6. Métricas y estándares

En la UP01 vimos qué es un [indicador](../up01/07-medicion-y-comunicacion-de-la-sostenibilidad.md#71-indicadores-de-sostenibilidad) y presentamos los estándares. Ahora los utilizaremos para elegir las métricas de FestWeb.

## 6.1. ¿Para qué sirve un estándar?

Si cada empresa mide a su manera, no se pueden comparar. Un **estándar** dice **qué** medir, **cómo** calcularlo y **cómo** presentarlo.

| Estándar { .table-full-container .table-content .table-bg-principal .table-cl-secundario } | Para quién { .table-bg-principal .table-cl-secundario } | Característica principal { .table-bg-principal .table-cl-secundario } |
|---|---|---|
| **GRI** { .table-main-column .table-bg-principal .table-cl-secundario } | Cualquier organización del mundo. Es voluntario. | Se centra en los impactos sobre las personas y el planeta. |
| **ESRS** { .table-main-column .table-bg-principal .table-cl-secundario } | Grandes empresas obligadas por la CSRD. | Exige doble materialidad. En 2026 se publicó una versión simplificada. |
| **Estándar voluntario europeo (VS, antes VSME)** { .table-main-column .table-bg-principal .table-cl-secundario } | Empresas no obligadas, como FestWeb. | Es corto. Su módulo básico tiene once apartados, del B1 al B11. |

El [estándar voluntario](https://eur-lex.europa.eu/eli/reg_del/2026/1560/oj) tiene otra ventaja: las empresas de hasta 1.000 personas pueden negarse a dar a sus grandes clientes más información que la que recoge.

!!! salto-pagina-pdf ""

## 6.2. Métricas para una empresa web

| Asunto { .table-full-container .table-content .table-bg-principal .table-cl-secundario } | Métrica { .table-bg-principal .table-cl-secundario } | GRI { .table-bg-principal .table-cl-secundario } | Estándar voluntario { .table-bg-principal .table-cl-secundario } |
|---|---|---|---|
| **Energía** { .table-main-column .table-bg-principal .table-cl-secundario } | kWh consumidos y porcentaje renovable | GRI 103 | B3 |
| **Emisiones** { .table-main-column .table-bg-principal .table-cl-secundario } | kg de CO₂e por alcance | GRI 102 | B3 |
| **Equipos y residuos** { .table-main-column .table-bg-principal .table-cl-secundario } | kg de residuos y porcentaje recuperado | GRI 306 | B7 |
| **Formación** { .table-main-column .table-bg-principal .table-cl-secundario } | Horas de formación por persona | GRI 404 | B10 |
| **Igualdad** { .table-main-column .table-bg-principal .table-cl-secundario } | Porcentaje de mujeres por puesto y brecha salarial | GRI 405 | B8 y B10 |
| **Plantilla y rotación** { .table-main-column .table-bg-principal .table-cl-secundario } | Altas, bajas y porcentaje de personas que se van | GRI 401 | B8 |
| **Salud laboral** { .table-main-column .table-bg-principal .table-cl-secundario } | Accidentes y bajas | GRI 403 | B9 |
| **Privacidad** { .table-main-column .table-bg-principal .table-cl-secundario } | Reclamaciones e incidentes con datos personales | GRI 418 | No la incluye: métrica propia |
| **Corrupción** { .table-main-column .table-bg-principal .table-cl-secundario } | Condenas y multas | GRI 205 | B11 |
| **Accesibilidad** { .table-main-column .table-bg-principal .table-cl-secundario } | Errores WCAG en las páginas principales | No la incluye: métrica propia | No la incluye: métrica propia |

!!! bloque-descriptivo "Dos normas GRI nuevas"
    GRI 102 (cambio climático) y GRI 103 (energía) sustituyen a las antiguas GRI 305 y GRI 302 en los informes que se publiquen desde el **1 de enero de 2027**. En informes anteriores verás todavía los números antiguos.

Si un asunto material **no aparece** en ningún estándar, se crea una métrica propia y se explica cómo se calcula. Es el caso de la accesibilidad en FestWeb.

!!! salto-pagina-pdf ""

## 6.3. Valores absolutos y de intensidad

- Un valor **absoluto** es el total: «consumimos 14.800 kWh».
- Un valor de **intensidad** lo divide entre la actividad: «0,06 kWh por entrada vendida».

Hacen falta los dos. Si FestWeb vende el doble de entradas y consume un 50 % más, la intensidad mejora, pero el impacto total ha crecido. Enseñar solo el que nos favorece es una forma de *greenwashing*.

```text
intensidad = valor total ÷ unidades de actividad
```

## 6.4. La ficha de una métrica

Para que otra persona obtenga el mismo resultado, cada métrica necesita su ficha:

| Campo { .table-full-container .table-content .table-bg-principal .table-cl-secundario } | Ejemplo { .table-bg-principal .table-cl-secundario } |
|---|---|
| **Nombre** { .table-main-column .table-bg-principal .table-cl-secundario } | Emisiones de la electricidad de la oficina. |
| **Qué mide** { .table-main-column .table-bg-principal .table-cl-secundario } | Alcance 2 de la huella de carbono. |
| **Cálculo** { .table-main-column .table-bg-principal .table-cl-secundario } | kWh de las facturas × factor de emisión del año. |
| **Fuente** { .table-main-column .table-bg-principal .table-cl-secundario } | Facturas de enero a diciembre y factor del MITECO. |
| **Frecuencia** { .table-main-column .table-bg-principal .table-cl-secundario } | Anual. |
| **Responsable** { .table-main-column .table-bg-principal .table-cl-secundario } | Administración. |
| **Valor de partida y objetivo** { .table-main-column .table-bg-principal .table-cl-secundario } | 2.477 kg → 0 kg, al contratar electricidad con garantía de origen. |

!!! salto-pagina-pdf ""

## 6.5. Calcular la huella de FestWeb

Aplicamos los [tres alcances](../up05/04-medir-el-impacto.md#47-los-alcances-quien-es-responsable-de-que) de la UP05. FestWeb no tiene caldera ni vehículos propios, así que su alcance 1 es cero.

| Alcance { .table-full-container .table-content .table-bg-principal .table-cl-secundario } | Dato del año { .table-bg-principal .table-cl-secundario } | Factor { .table-bg-principal .table-cl-secundario } | Emisiones { .table-bg-principal .table-cl-secundario } |
|---|---|---|---|
| **2. Electricidad de la oficina** { .table-main-column .table-bg-principal .table-cl-secundario } | 9.600 kWh | 0,258 kg/kWh | 2.477 kg |
| **3. Alojamiento** { .table-main-column .table-bg-principal .table-cl-secundario } | 5.200 kWh | 0,258 kg/kWh | 1.342 kg |
| **3. Desplazamientos en coche** { .table-main-column .table-bg-principal .table-cl-secundario } | 18.000 km | 0,17 kg/km | 3.060 kg |
| **3. Fabricación de equipos** { .table-main-column .table-bg-principal .table-cl-secundario } | 3,5 portátiles | 250 kg/portátil | 875 kg |
| **Total estimado** { .table-main-column .table-bg-principal .table-cl-secundario } |  |  | **7.754 kg** |

Los viajes pesan más que el alojamiento. Sin calcularlo, casi nadie lo habría dicho.

!!! bloque-descriptivo "Cero en la factura no es cero en el mundo"
    Con electricidad de garantía de origen, el cálculo da 0 kg en el alcance 2. Es correcto según el método, pero los kWh se siguen consumiendo. Por eso el informe debe dar **los kWh y las emisiones**, y la empresa debe seguir ahorrando energía.

## 6.6. Reconocer una mala métrica

- **Mide el esfuerzo y no el resultado:** «hemos dado tres charlas» no dice si alguien ha cambiado algo.
- **Se puede mejorar haciendo trampa:** si solo contamos los incidentes comunicados, basta con no comunicarlos.
- **Nadie puede obtenerla:** si no hay datos, no es una métrica, es un deseo.

!!! bloque-descriptivo "Pregunta de reflexión"
    FestWeb quiere medir el bienestar de su plantilla. ¿Qué métrica propondrías? ¿Cómo evitarías que alguien se sienta vigilado?
