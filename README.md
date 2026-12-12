# jenniferteasesora_portfolio

Portafolios comerciales de **Jennifer Te Asesora (JTA)**, la firma boutique de asesoría de imagen de Jennifer Garcés. Este documento es el respaldo del proyecto: reglas, decisiones, sistema visual, fuentes, flujo de trabajo y estado.

---

## 1. Alcance

| Marca | Sitio | En este proyecto |
|---|---|---|
| Jennifer Te Asesora (asesoría de imagen) | jenniferteasesora.com | **Sí** |
| Visa Next Step (asesoría de visados) | visanextstep.com | **No**, está fuera de este trabajo |

Hay dos portafolios, uno por público:

| Portafolio | Público | Texto base | Estado |
|---|---|---|---|
| **Consultoría Privada 2027** | Personas | `JTA_Privado_2027_Integral.docx` | En revisión. Está en `privado/` |
| **Corporativo 2027** | Empresas | `JTA_Corporativo_2027_Integral.docx` | Pendiente. Se hace después del Privado y con el mismo sistema |

## 2. Reglas que no se negocian

1. **Ningún portafolio lleva precios ni cotizaciones.** Las cotizaciones irán en un formato aparte, más adelante.
2. **La referencia de marca vigente es la web** (`jta.css` y las páginas del sitio): tipos, tamaños, colores, diagramación y voz. El brandguideline en PDF es anterior a la evolución de la marca.
3. **No usar `#D9C9A3`** (el gold-light de la web): se ve rosado y fue rechazado.
4. **Sin mayúsculas sostenidas** en títulos, etiquetas ni cabeceras. Todo va en tipo oración.
5. **Imágenes nunca pixeladas.** Se recortan a 2x de su caja CSS desde originales de alta resolución y nunca se reescalan hacia arriba.
6. **Sin etiquetas ni avisos sobre las imágenes** dentro del portafolio.
7. **Solo español.**
8. **Los materiales de clientes anteriores son solo referencia.** No se reproducen.
9. **Testimonios y logos de clientes** van como marcadores de posición hasta que Gustavo cargue los reales.

## 3. Formato y producción

- **Formato:** vertical tipo magazine, pensado para leer en el móvil.
- **Página:** carta, **612 × 792 px** (equivale a 612 × 792 pt).
- **Fuente de verdad:** HTML. Se eligió frente a Figma por las fuentes de la web.
- **Entregable:** el HTML de este repositorio. **No se entrega PDF** salvo que se pida expresamente.
- Si alguna vez hace falta un PDF, se exporta con Chrome headless (ya está definido en el CSS: `@page{size:612pt 792pt}` y `zoom:1.333333` en print):
  ```
  google-chrome --headless=new --no-pdf-header-footer --print-to-pdf=salida.pdf privado/index.html
  ```

## 4. Sistema visual

### Color (de `jta.css`)
| Token | Hex | Uso |
|---|---|---|
| ivory | `#F7F4EF` | fondo principal |
| linen | `#E4E2D4` | fondo alterno |
| linen-soft | `#EEEBE1` | tarjetas |
| ink | `#1D1E20` | texto principal |
| gunmetal | `#414042` | texto secundario e iconos |
| graphite | `#2E2D2F` | oscuros |
| muted | `#66645F` | notas |
| line | `#D6D2C4` | filetes |
| Brown Red | `#A71C21` | **solo como acento**: palabras clave y numerales |
| gold | `#A88F5C` | líneas, marcos, subrayados e iconos |

- **Fondos oscuros:** degradado en escala de grises `linear-gradient(165deg,#414042 0%,#2E2D2F 46%,#1D1E20 100%)`. Nunca escarlata.
- **Sobre oscuro:** texto en marfil y dorado solo en filetes.

### Tipografía
- **Instrument Serif:** titulares. La itálica se usa en etiquetas y numerales.
- **Acumin Pro:** texto corrido.
- **Better Chill:** script. Se usa en la firma, en "Signature" y en las **palabras clave** de los titulares.

### Recursos gráficos (v4)
- **Palabras clave (v5):** el script (Better Chill) se usa **solo donde Gustavo lo indicó**. El resto de los énfasis vuelve a Instrument Serif itálica en rojo, sin subrayado.
  - **Círculo hecho a mano en rojo:** *Virtual* (p. 6), *Presencial* (p. 8), *se aplica* (p. 15) y *transformar* (p. 19). Clase `.kw.kc`.
  - **Subrayado:** siempre **recto, de una sola línea**. En rojo sobre claro y en blanco sobre oscuro. Solo en *filosofía* (p. 5, en blanco). Clase `.kw` + `.ul-r`. Nada de líneas dobles ni onduladas.
  - **Página 10:** *Signature* y *Experience* en script.
  - **Portada:** *privada* en la fuente principal, sin script y sin subrayado.
- **Iconografía:** iconos de línea angulares con la misma gramática que la web (trazo 1.1, extremos redondeados), dentro de un **marco cuadrado dorado**. Se usan en todos los bullets de "Qué incluye" y del Style Book.
- **Medallas por paquete:** **bronce = Virtual**, **plata = Presencial**, **oro = Signature**. Aparecen en la apertura de cada paquete y en la tabla comparativa.
- Numerales en itálica roja con filete superior y tarjetas con marco interior dorado.

## 5. Estructura del Portafolio Privado (20 páginas)

1. Portada
2. Manifiesto
3. La firma: bio corta, pendiente de que Jennifer la confirme
4. Índice: los cinco caminos
5. Discreción (página oscura)
6. Virtual: apertura
7. Virtual: qué incluye
8. Presencial: apertura
9. Presencial: qué incluye
10. The Signature Experience: apertura
11. Fases 1 a 4
12. Fases 5 a 7, con Personal Shopping
13. Style Book
14. Comparativa: tabla deducida de los textos, pendiente de que Jennifer la valide
15. JTA Academy
16. Experiencias exclusivas
17. Continuidad: con marcadores de posición para testimonios y logos
18. Condiciones
19. Contacto
20. Contraportada

## 6. Imágenes

- Fotografías de Jennifer en alta resolución, recortadas a 2x de su caja (ver `privado/assets/img/`).

## 7. Fuentes de referencia

- **Marca:** la web jenniferteasesora.com (`jta.css`) y el brandguideline anterior.
- **Textos:** documentos integrales de Consultoría Privada y Corporativo 2027.

## 8. Estructura del repositorio

```
privado/
  index.html        Portafolio Consultoría Privada 2027 (fuente)
  assets/fonts/     Instrument Serif, Acumin Pro, Better Chill (woff2)
  assets/logo/      Firma (ivory / red)
  assets/img/       Imágenes recortadas a 2x de su caja
  _previews/        Hojas de contacto para revisar sin abrir el HTML
README.md           Este documento
```

Para verlo, abre `privado/index.html` en Chrome.

## 9. Pendientes

- [ ] Jennifer valida la tabla comparativa (página 14).
- [ ] Jennifer confirma la bio corta (página 3).
- [ ] Gustavo carga los testimonios y logos reales (página 17).
- [ ] Portafolio Corporativo 2027 con el mismo sistema.
- [ ] Formato de cotizaciones, aparte de los portafolios.

## 10. Historial de decisiones

| Fecha | Decisión |
|---|---|
| 11-dic-2026 | Formato magazine vertical, HTML, solo español, Visa Next Step fuera, el Privado primero |
| 11-dic-2026 | Se elimina el rosado `#D9C9A3`; los oscuros pasan a degradado gris; formato carta 612 × 792; imágenes a 2x |
| 12-dic-2026 | Se reemplazan 3 imágenes (ventanal, escritorio, Personal Shopping) |
| 12-dic-2026 | Palabras clave en script con subrayado o círculo; iconografía; medallas bronce, plata y oro |
| 12-dic-2026 | Se retiran las etiquetas y avisos sobre las imágenes |
| 12-dic-2026 | Script solo en puntos concretos; los círculos en rojo; los subrayados rectos y de una línea; portada sin script |
| 12-dic-2026 | Se dejan las mayúsculas sostenidas. El trabajo pasa a este repositorio y no se entrega PDF |
