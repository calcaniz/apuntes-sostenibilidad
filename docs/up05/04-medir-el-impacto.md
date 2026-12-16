---
title: UP05 · Actividad informática sostenible · Medir el impacto
---

# 4. Medir el impacto

Para decidir bien necesitamos números. No hace falta que sean perfectos: basta con que sean **razonables**, se calculen siempre igual y digan de dónde salen.

## 4.1. Las tres partes de la huella

La **huella de carbono** es la cantidad de gases de efecto invernadero que provoca una actividad. Se expresa en **kg de CO₂ equivalente (CO₂e)**, una unidad que suma todos los gases.

| Parte { .table-full-container .table-content .table-bg-principal .table-cl-secundario } | De dónde viene { .table-bg-principal .table-cl-secundario } | Cómo se calcula { .table-bg-principal .table-cl-secundario } |
|---|---|---|
| **Fabricación** { .table-main-column .table-bg-principal .table-cl-secundario } | Extraer materiales, fabricar y transportar el equipo. | Huella del equipo ÷ años de uso. |
| **Electricidad** { .table-main-column .table-bg-principal .table-cl-secundario } | Tener los equipos encendidos. | Consumo en kWh × factor de emisión. |
| **Datos y servicios** { .table-main-column .table-bg-principal .table-cl-secundario } | Redes, servidores y servicios que usamos a distancia. | Datos transferidos × factor, o el dato que dé el proveedor. |

!!! salto-pagina-pdf ""

## 4.2. La electricidad

El consumo depende de la **potencia** (vatios, W) y del **tiempo**:

```text
kWh al año = potencia (W) × horas al día × días al año ÷ 1.000
```

Para pasar de kWh a emisiones se multiplica por el **factor de emisión**:

```text
kg CO₂e = kWh × factor de emisión
```

En España, el factor del año 2025 para una comercializadora **sin garantía de origen renovable** es de unos **0,258 kg de CO₂e por kWh**. Se actualiza cada año en las tablas de la [huella de carbono del MITECO](https://www.miteco.gob.es/es/cambio-climatico/temas/mitigacion-politicas-y-medidas/calculadoras.html).

!!! bloque-descriptivo "Ejemplo"
    Un portátil de **45 W** encendido **6 horas** al día durante **180 días**:

    - 45 × 6 × 180 ÷ 1.000 = **48,6 kWh al año**
    - 48,6 × 0,258 = **12,5 kg de CO₂e al año**

### ¿Cómo sé la potencia de mi equipo?

- **Con un medidor de enchufe.** Es lo más fiable y cuesta unos pocos euros.
- **Con el sistema.** En un portátil desenchufado, `powertop` o `upower` (Linux) y el informe de batería de Windows (`powercfg /batteryreport`) dan pistas del consumo.
- **Con valores orientativos**, si no puedes medir.

| Equipo { .table-full-container .table-content .table-bg-principal .table-cl-secundario } | Potencia orientativa en uso { .table-bg-principal .table-cl-secundario } |
|---|---|
| **Móvil (cargándose)** { .table-main-column .table-bg-principal .table-cl-secundario } | 5-20 W |
| **Portátil** { .table-main-column .table-bg-principal .table-cl-secundario } | 20-65 W |
| **Monitor de 24"** { .table-main-column .table-bg-principal .table-cl-secundario } | 15-30 W |
| **Ordenador de sobremesa** { .table-main-column .table-bg-principal .table-cl-secundario } | 60-150 W |
| **Ordenador de juegos a pleno rendimiento** { .table-main-column .table-bg-principal .table-cl-secundario } | 300-600 W |
| **Router** { .table-main-column .table-bg-principal .table-cl-secundario } | 5-15 W, las 24 horas |

La potencia que aparece en el cargador es la **máxima**, no la que se consume normalmente.

!!! salto-pagina-pdf ""

## 4.3. La fabricación

Fabricar un equipo emite mucho antes de encenderlo por primera vez. Para comparar, repartimos esa huella entre los años que lo usamos:

```text
kg CO₂e al año = huella de fabricación ÷ años de uso
```

| Portátil de 250 kg { .table-full-container .table-content .table-bg-principal .table-cl-secundario } | Huella anual de fabricación { .table-bg-principal .table-cl-secundario } |
|---|---|
| **Usado 3 años** { .table-main-column .table-bg-principal .table-cl-secundario } | 83 kg al año |
| **Usado 6 años** { .table-main-column .table-bg-principal .table-cl-secundario } | 42 kg al año |
| **Usado 8 años** { .table-main-column .table-bg-principal .table-cl-secundario } | 31 kg al año |

Compáralo con los 12,5 kg de electricidad del ejemplo anterior. En los equipos personales, la fabricación suele pesar **más** que la electricidad. Por eso la medida más eficaz es usarlos más tiempo.

!!! bloque-descriptivo "En un servidor puede ser al revés"
    Un servidor funciona las 24 horas. Con 200 W consume 1.752 kWh al año, unos 452 kg de CO₂e. Ahí la eficiencia y el origen de la electricidad importan mucho más.

## 4.4. Los datos

Cada vez que enviamos o recibimos datos trabajan redes y servidores. En clase usaremos el mismo valor simplificado que en la UP04: **0,05 kg de CO₂e por GB**.

Es una aproximación. Una red encendida consume casi lo mismo con mucho o con poco tráfico, así que ahorrar 1 GB no apaga nada por sí solo. Aun así, reducir los datos sirve: las páginas van mejor en conexiones lentas y en móviles antiguos, y a gran escala hacen falta menos servidores.

!!! salto-pagina-pdf ""

## 4.5. La inteligencia artificial

La IA consume en dos momentos: al **entrenar** el modelo y cada vez que lo **usamos** (*inferencia*).

Google publicó en 2025 que una consulta de texto típica a Gemini gasta unos **0,24 Wh**. Es un [dato de la propia empresa](https://cloud.google.com/blog/products/infrastructure/measuring-the-environmental-impact-of-ai-inference), sin verificación independiente. Con esa cifra, 50 consultas al día durante un año suponen unos **4,4 kWh**: poco, comparado con un portátil.

Hay que interpretarlo con cuidado:

- Generar **imágenes o vídeo**, o usar agentes que encadenan muchas consultas, gasta bastante más que una pregunta corta.
- No todas las empresas publican sus datos ni los miden igual.
- El impacto **total** crece porque hay muchísimas consultas. Es el [efecto rebote](../up02/03-retos-ambientales.md#333-el-efecto-rebote) de la UP02.

!!! bloque-descriptivo "Antes de preguntar a la IA"
    ¿Lo resuelve una búsqueda o la documentación? ¿Puedo hacer una sola pregunta bien planteada en lugar de diez? ¿Voy a usar lo que genere?

## 4.6. Los centros de datos: el PUE

Un centro de datos no solo alimenta servidores. También gasta en refrigeración, iluminación y pérdidas. El indicador más usado es el **PUE** (*Power Usage Effectiveness*):

```text
PUE = energía total del centro ÷ energía de los equipos informáticos
```

Un PUE de **1,0** sería perfecto. Con un PUE de **1,5**, por cada kWh que usan los servidores se gasta otro medio kWh en lo demás.

!!! salto-pagina-pdf ""

## 4.7. Los alcances: quién es responsable de qué

Las empresas ordenan sus emisiones en tres **alcances**. Lo usaremos en la UP06.

| Alcance { .table-full-container .table-content .table-bg-principal .table-cl-secundario } | Qué incluye { .table-bg-principal .table-cl-secundario } | Ejemplo en una empresa web { .table-bg-principal .table-cl-secundario } |
|---|---|---|
| **1. Directas** { .table-main-column .table-bg-principal .table-cl-secundario } | Lo que quema la propia empresa. | Una caldera de gas o un coche de empresa. |
| **2. Electricidad** { .table-main-column .table-bg-principal .table-cl-secundario } | La electricidad que compra. | La luz y los equipos de la oficina. |
| **3. Otras indirectas** { .table-main-column .table-bg-principal .table-cl-secundario } | Todo lo demás, antes y después. | Fabricación de los portátiles, servidores contratados, viajes y el uso de la web por el público. |

En una empresa digital, casi todo suele estar en el **alcance 3**. Si una empresa dice que es «neutra» pero solo cuenta los alcances 1 y 2, falta la parte más grande.

## 4.8. Contar bien lo que medimos

Un cálculo serio indica siempre:

1. **Qué** se ha medido y qué se ha dejado fuera.
2. **Durante cuánto tiempo.**
3. **De dónde** sale cada factor.
4. **Qué datos son medidos** y cuáles son estimados.

!!! bloque-descriptivo "Pregunta de reflexión"
    Una compañera ha calculado 61 kg y tú 94 kg para el mismo tipo de portátil. ¿Alguien se ha equivocado? ¿Qué preguntarías antes de responder?
