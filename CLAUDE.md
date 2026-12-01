# CLAUDE.md — Cálculo (UNED, Grado Ingeniería Industrial, curso 2026-27)

**Objetivo del proyecto:** que el usuario apruebe la asignatura y sepa resolver los ejercicios del libro de ejercicios.
**Producto principal:** un resumen HTML por cada tema/sección (`temas/tema_X_Y_nombre.html`), pensado para alguien que lo estudia **por primera vez**, con ejercicios resueltos y **la fuente (libro + página/capítulo) visible en lateral o al pasar el ratón**.

Idioma: **español** (todo el contenido, comentarios y comunicación con el usuario).

## 1. Fuentes (carpeta padre `E:\UNED\CALCULO\`)

| Clave | Libro | PDF | Texto extraído (`fuentes_txt/`) | Uso |
|---|---|---|---|---|
| **U** | *Cálculo para Ingenieros* — Franco, Gil, Ruiz (UNED, 2023). **Libro oficial** del cronograma | `Cálculo para ingenieros.pdf` (nombre con tilde descompuesta) | `ingenieros.txt` | Estructura, definiciones, notación y enunciados de referencia. **Manda el temario.** |
| **E** | *Libro de ejercicios Cálculo curso 24-25* (UNED) | `Libro ejercicios_Calculo_curso2425.pdf` | `ejercicios.txt` | Ejercicios a resolver (Tema 1 = pp. 5-50; en el cronograma, hasta la p. 41). Incluye soluciones/desarrollos. |
| **S** | *Cálculo de una variable. Trascendentes tempranas* — Stewart | `Cálculo_de_una_variable_Trascendentes.pdf` | `stewart.txt` | Mejores explicaciones intuitivas (límites cap. 2, series cap. 11, Apéndice A = números y desigualdades). |
| **L** | *Cálculo Tomo 1* — Ron Larson | `Cálculo_Tomo_1_Ron_Larson,.pdf` | `larson.txt` | Explicaciones paso a paso, muchos ejemplos (límites cap. 1, series cap. 9, Taylor 9.7). |
| **X** | *Exámenes resueltos de Cálculo* (pruebas presenciales UNED 2010-…, Ing. Industrial) | `Examenes-resueltos-Calculo.pdf` (153 págs.; carpeta `Examenes/` = enunciados sueltos) | `examenes.txt` (fórmulas desordenadas) + `indice_examenes_*.md` (índice por pregunta y tema) | Problemas reales de examen por tema. Citar `X p.NN (año, convocatoria)` con página PDF. **Leer el enunciado y la solución como imagen**: `Read` no renderiza PDFs aquí (falta pdftoppm); renderizar la página con PyMuPDF (`import fitz; fitz.open(pdf)[pág-1].get_pixmap(dpi=110).save('x.png')`, en el scratchpad) y leer el PNG. No fiarse del `.txt`. Algunas soluciones impresas tienen erratas: verificar con sympy y avisar. |
| **N** | NotebookLM «Calculo» | id `40b5c11a-b444-4528-abfd-9dc861ab982c` (MCP `gemini-notebook-mcp`) | — | Además de los libros: cronograma, vídeos UNED (T1.1, T1.2…), informe de vídeos, ejercicio 10 web. Sirve para consultas rápidas; **no fiarse de sus índices/páginas**, verificar en los `.txt`. |

Los `.txt` están generados con `pdftotext -layout -enc UTF-8` (las páginas se separan con `\f`). Regenerar copiando antes el PDF a un nombre ASCII (pdftotext de Git Bash falla con tildes).
Otros ficheros previos del usuario: `resumen_modulo1_calculo.html` (resumen antiguo del módulo 1), `tema1_1_espacio_R.html` (primer intento del 1.1, se sustituye por la versión con fuentes).

### Numeración de páginas (citar SIEMPRE la página **impresa**)
- **U**: pág. impresa = pág. PDF + 2 (p.ej. §1.1 empieza en p. 12 = PDF 10).
- **E**: impresa = PDF.
- **L**: impresa = PDF − 17 (capítulo 9 «Series infinitas» empieza en p. 583). Apéndice C (números reales) es «en línea», no está en el PDF.
- **S**: no hay offset fijo fiable en el `.txt` (algunas páginas se parten). Localizar la página impresa por la cabecera («SECCIÓN 1.3 …», «254 CAPÍTULO 3 …») o el pie. Apéndices con prefijo A (A2 = Apéndice A).
- El índice que devuelve NotebookLM es poco fiable: confirmar siempre contra el texto.

## 2. Temario y cronograma (curso 2026-27)

| Semana | Módulo | Libro de teoría **U** | Ejercicios **E** |
|---|---|---|---|
| 1-11 oct | **I. El paso al límite** | Tema 1, secciones **1.1-1.4** (p. 11-56) | Tema 1 hasta p. 41 (ej. 1.1 … ~1.41) |
| 12-25 oct | II. Funciones derivables | Tema 2 (p. 71+) | Tema 2 (E p. 51+) |
| 26 oct | PA1 (módulos I, II) | | |
| 26 oct-8 nov | III. Aplicaciones de la derivada | Tema 3 + **notas adicionales** (Landau, forma de Lagrange en interpolación, Taylor) | Tema 3 (E p. 87+) |
| 9-22 nov | IV. Funciones de varias variables | Tema 4 + material adicional (f: ℝⁿ→ℝᵐ) | Tema 4 (E p. 135+) |
| 23 nov | PA2 (módulos III, IV) | | |
| 23 nov-6 dic | V. Aplicaciones de la diferencial | Tema 5 | Tema 5 (E p. 167+) |
| 11-13 dic | PEC única (módulos I-V) | | |
| 7-20 dic, 8-13 ene | VI. Integral de Riemann | Tema 6 | Tema 6 (E p. 213+) |
| 14 ene | PA3 (módulos V, VI) | | |
| 14-24 ene | Repaso y pruebas presenciales | | |

**No es materia de examen:** sucesiones y series *funcionales* (§1.5 de U, p. 54-70). De series de funciones solo **series de Taylor** (módulo III).

### Estructura real del Tema 1 de U (comprobada en el texto)
- 1.1 El espacio ℝ (p. **12-21**): motivación, números reales, orden, valor absoluto, intervalos, cotas, supremo/ínfimo, axioma del supremo (p. 21, la fórmula impresa omite «acotado superiormente»). **U no define máximo/mínimo ni enuncia arquimediana, densidad ni caracterización ε del supremo**: se explican aparte (etiqueta `P` o S/L). Ejercicios de E propios de 1.1: **1.1-1.5** (E pp. 6-10; las sucesiones empiezan en 1.6). E tiene erratas en 1.2, 1.4, 1.5 (ver `fuentes_txt/soluciones_1_1.md`).
- Aviso de extracción: `pdftotext` pierde la barra de ≠, ∉, ⊄ en los `.txt`; confirmar en el PDF si importa.
- 1.2 Sucesiones (p. 22-33) incluye límites de sucesiones. 1.3 Series (p. 33-41; 1.3 empieza a mitad de la p.33) (autoevaluación al final del cap.). 1.4 Límites y continuidad de funciones (p. 42-56; bisección con cota de error p.54, Ej. 1.49 pp.55-56).
- 1.5 Sucesiones y series de funciones (p. 54-71): **fuera de examen**.
- Tema 2 (U pp. 74-101): 2.1 Derivada, 2.2 Reglas de derivación, 2.3 L'Hôpital, 2.4 Newton y punto fijo, **2.5 Rolle, valor medio y funciones monótonas** (el índice de NotebookLM omitía la 2.5). **Tema 3 de U (pp. 104-139)**: 3.1 Teorema de Taylor (pp.104-112), 3.2 Aplicaciones a series y sucesiones de funciones (pp.113-118: solo lo relativo a series de Taylor/funciones analíticas es examen), 3.3 Interpolación polinómica (pp.119-124), 3.4 Optimización. Extremos relativos y absolutos (pp.125-134), 3.5 Concavidad y convexidad (pp.134-140). Mapa E: 3.1 → E 3.1-3.14; 3.2 → E 3.15-3.20 (3.15-3.17 fuera de examen; 3.18-3.20 series de Taylor); 3.3 → E 3.21-3.28; 3.4/3.5 → E 3.29-3.48 (por confirmar). Tema 3: valor medio, crecimiento/concavidad/extremos, gráficas, Taylor e interpolación. Tema 4: ℝⁿ, funciones de varias variables, límites/continuidad, derivada parcial/gradiente. Tema 5: diferencial, regla de la cadena, TVM, función implícita, extremos, Lagrange. Tema 6: Riemann, teoremas fundamentales, técnicas, numérica, impropias (6.5.3 sucesiones funcionales: probablemente fuera).
- Los vídeos del notebook siguen la numeración «T1.1 El espacio R», «T1.2 Sucesiones»… (vídeos UNED del Grado en Ing. Industrial).

### Mapa de ejercicios de E por sección (Tema 1 y 2)
- 1.1: 1.1-1.5 · 1.2: 1.6-1.16 · 1.3: 1.17-1.22 · 1.4: 1.23-1.41 (cronograma hasta E p.41; 1.42-1.50 son sucesiones/series de funciones: fuera de examen).
- 2.1: 2.1, 2.2, 2.6-2.9, 2.14, 2.17-2.23 · 2.2: 2.3-2.5, 2.10-2.13, 2.15-2.16 · 2.3: 2.24-2.33 · 2.4: 2.34-2.38.
- **2.5 Teoremas de Rolle y del valor medio. Funciones monótonas** (U §2.5, pp. 94-101; **sí es parte del Tema 2**): E 2.39-2.51 (2.50-2.51 usan además extremos y concavidad de U §3.4-3.5).

### Unidades de resumen
Un HTML por sección del cronograma: `1.1, 1.2, 1.3, 1.4, 2.1, 2.2, 2.3, 2.4, 2.5, 3.1…3.4, 4.1…4.3, 5.1…5.5, 6.1…6.5`. Orden de trabajo = orden del cronograma. El usuario pide cada tema por su número («tema 1.2»).

## 3. Formato de los resúmenes HTML

Ficheros y estructura:
```
E:\UNED\CALCULO\claude\
  CLAUDE.md
  index.html                      índice de todos los temas (actualizarlo al terminar cada tema)
  assets/resumen.css, resumen.js  estilo y comportamiento COMPARTIDOS (no duplicar en cada tema)
  assets/katex/                   KaTeX local (offline)
  assets/three/                   three.js r147 local (hecho) + assets/interactivos.js|css y assets/escenas/ (ver threejs_interactivos.md §6)
  threejs_interactivos.md         catálogo de ejemplos interactivos por tema y criterios
  plantilla_tema.html             esqueleto que se copia para cada tema
  temas/tema_1_1_espacio_R.html   …
  fuentes_txt/                    texto de los PDF
  .claude/agents/, .claude/skills/
```

Reglas de contenido (para alguien que estudia por primera vez):
1. **Intuición primero**: cada concepto = idea en lenguaje llano + ejemplo/analogía → definición formal → ejemplo → error típico. Nada de «es evidente».
2. **Prerrequisitos** al principio y **mapa del tema** (qué se pide en los ejercicios y en el examen).
3. Cajas: `def` (definición), `thm` (teorema/propiedad), `ex` (ejemplo resuelto), `tip` (truco de examen), `warn` (error típico), `intu` (intuición).
4. **Ejercicios resueltos**: los del libro de ejercicios **E** correspondientes a la sección (con su número: «Ejercicio 1.5»), resueltos paso a paso y con el «por qué» de cada paso, más ejemplos propios sencillos → difíciles. Cada ejercicio enseña un **método reutilizable** (recuadro «Receta»).
4b. **«Así lo preguntan en el examen»** (sección obligatoria, antes de la chuleta): 3-6 problemas reales de X (o de `Examenes/`) de ese tema, enunciado fiel, resolución paso a paso verificada con sympy, «Receta» y fuente `X p.NN (año, convocatoria)`. Si la sección no cubre un tipo de pregunta del tema, decirlo. Los de temas aún no estudiados (p.ej. requieren §3.x) se omiten o se marcan.
4c. **Bloque «Antes de calcular» en cada ejercicio resuelto** (`details.sol`, sobre todo los de examen y los de método no obvio): justo tras el enunciado (`p.enun`) y antes de `ol.steps`, un `<div class="plan"><span class="h">Antes de calcular</span><dl>` con cuatro filas `dt/dd`: **Qué me piden** (el enunciado en una frase y qué objeto matemático hay que obtener), **Cómo lo pienso** (la intuición: qué ocurre, qué estrategia sale de ahí, sin cálculos), **Qué uso** (definiciones/teoremas/fórmulas con su fuente, p.ej. «L'Hôpital (U Teor. 2.x, p.82): …»; omitir la fila si no hay nada que citar) y **Por dónde empiezo** (el primer paso concreto). Máximo 2-3 líneas por fila. Sustituye a la caja `box intu` «La idea en una frase» de los ejercicios de examen (se funde en «Cómo lo pienso»). Si el ejercicio es trivial (una sola operación), puede omitirse. Estilo en `assets/resumen.css`; modelo en Álgebra (`ALGEBRA/claude/temas/tema_2_3_bases_dimension_coordenadas.html`, Ej. 2.23). Sin menciones a erratas (regla 8 bis).

5. Al final: **chuleta** (fórmulas/enunciados clave), **lista de comprobación** («sé hacer…») y errores frecuentes.
6. Matemáticas con **KaTeX** local (`$…$`, `$$…$$`). Figuras en **SVG inline** cuando aclaren (recta real, intervalos, gráficas de sucesiones/funciones). Todo debe verse bien en claro/oscuro y en móvil, e imprimirse.
7. **Fuentes visibles**: cada definición, teorema, ejemplo y ejercicio lleva una etiqueta `<span class="src" …>` con **libro + sección + página impresa** (ej. `U §1.1.2 p.14`, `S App. A p.A3`, `L §9.1 p.584`, `E Ej. 1.5 p.10`). En escritorio aparece en el **lateral** (nota marginal); en móvil/hover se muestra como tooltip; además hay un panel «Fuentes del tema» con todas. Si algo es explicación propia sin fuente, marcarlo `src="propia"`.
8. Prioridad de fuentes: **U** define lo que cae en examen (notación, enunciados); **S/L** se usan para explicar mejor (indicando qué apartado del libro U cubren). Si S/L contradicen U en notación o alcance, gana U (sin mencionar la discrepancia: regla 8 bis).
8 bis. **Sin erratas ni comparativas entre fuentes en el temario.** En los HTML no se escribe nada sobre erratas de libros, solucionarios o exámenes («errata de E», «la oficial se equivoca/omite», «E dice… pero…»), ni sobre incoherencias o diferencias de notación, definición o enfoque entre fuentes (U frente a Lay/Stewart/Larson/Academia_Tec…): nada de cajas «Erratas…», «Aviso sobre el libro», «Cómo lo cuenta Lay», «Tabla Lay ↔ U», ni apartados «Erratas y avisos», ni frases sueltas del tipo «X escribe… debe ser…». Si una fuente falla o difiere de U, se escribe directamente lo correcto (manda U) y no se menciona. Una explicación alternativa de otro libro se integra como explicación normal, sin contrastarla con U. El generador de PDF filtra además los restos que pudieran quedar.
9. **Rigor**: no inventar páginas ni enunciados. Toda cita de página se verifica en `fuentes_txt`. Todo cálculo se comprueba (con Python/sympy cuando sea posible) antes de publicarlo.
9b. **Lo que NO entra en examen** (series/sucesiones funcionales fuera de Taylor, §1.5 y E 1.42-1.50, 3.2 salvo Taylor/analíticas, y lo que el cronograma o el equipo docente excluyan) va **colapsado por defecto** en `<details class="fuera"><summary>Fuera de examen: …</summary>…</details>` (estilo en `assets/resumen.css`). Los datos que solo son «no están en U» pero sí útiles para el examen no se colapsan.
9c. **Estilo de las soluciones de examen** (para quien estudia por primera vez y quiere aprobar): una «idea en una frase» (`box intu`) antes de los pasos; cada paso hace UNA cosa y se entiende sin saber el truco (nada de demostraciones algebraicas auxiliares: se sustituyen por un ejemplo numérico o una frase de gráfica); lo que hay que escribir en el examen se separa de las explicaciones; no usar «por tanto/luego/equivale» encadenados sin explicar; los «argumentos ε» se hacen con un ejemplo concreto primero y luego en general.
9d. **Límites siempre con subíndice**: escribir `\lim_{n\to\infty}` (sucesiones) o `\lim_{x\to a}` (funciones), nunca `\lim` a secas aunque U lo haga (para un principiante no se entiende a qué tiende la variable). Comprobar con Grep `\\lim([^_a-zA-Z]|$)`.
10. Estilo de las cajas y componentes: ver `assets/resumen.css` y `plantilla_tema.html` (no reinventar).

11. **Figuras: preferir recortes de los libros a SVG.** Si el libro (U, E, S o L) ya tiene la figura, se recorta con `python herramientas/extraer_figura.py` (`list` para ver candidatas, `auto <libro> <pág PDF> "<pie>" <nombre>` o `crop`/`page`; ver cabecera del script; páginas PDF: U impresa−2, E igual, L impresa+17) y se guarda en `assets/img/`. En el HTML: `<figure class="bookfig"><img src="../assets/img/nombre.png" alt="descripción" loading="lazy"><figcaption>… <span class="src" …></span></figcaption></figure>` (la etiqueta de fuente va en el pie; comprobar con la imagen que el recorte es correcto). SVG inline **solo** para figuras propias que no existan en los libros (o que haya que adaptar). Las imágenes son solo para uso personal de estudio: no publicar los HTML con ellas.

12. **Ejemplos interactivos con three.js (desde los temas nuevos en adelante).** Al crear un tema, el redactor valora si algún concepto gana con un interactivo (3D: superficies, planos tangentes, gradiente, curvas de nivel, sólidos de revolución; o dinámico: Taylor, Newton, Rolle/TVM, interpolación, ε-δ) y, si es relevante, lo incluye como `<figure class="interactivo">` tras la explicación del concepto, con fuente (`src="propia"` si no viene de los libros), captura estática para impresión y valores verificados con sympy. Si no aporta nada (temas algebraicos), no se fuerza. Máx. 2-3 por tema (los ya hechos pasan de eso en algunos temas por ser muy distintos entre sí); tras añadir uno, ejecutar `python herramientas/capturar_interactivos.py <tema>` para crear su captura estática (se usa en el PDF y sin WebGL); nunca sustituye a los ejercicios ni a las figuras del libro. Criterios, infraestructura común (three local en `assets/three/`, sin CDN, carga perezosa, claro/oscuro, impresión) y catálogo por tema (hechos y futuros) en `threejs_interactivos.md`. Los temas ya hechos se retocan siguiendo ese catálogo, no al vuelo.

11b. **Gráficas con coordenadas y tabla de diferencias divididas (`assets/grafica.js` + `grafica.css`, SVG/HTML puros, se imprimen).** Para que en cada ejercicio se vea lo que se calcula, añadir `<figure class="graf" data-g='{…}'>` (datos `p`, valores pedidos `q`, curvas `c` con `interp` —interpolador de Newton por los puntos— o `e` —expresión en x—; cabecera del script con todas las opciones): al pasar el ratón, tocar o usar ← → se leen las coordenadas de cada curva y, sobre un dato, su (x, y). Las tablas de diferencias divididas se escriben `<div class="dd" data-x="…" data-y="…"></div>` (cálculo exacto con fracciones, cocientes con números y **flechas** hacia las dos casillas de origen; versión compacta en móvil). En los temas con interactivos three.js 2D, `assets/interactivos.js` ya muestra (x, y) de la curva o dato más cercano al pasar el ratón. Cargar en el `<head>`: `grafica.css` y `grafica.js` (tras `interactivos.js`). Probado en el tema 3.3; usarlo en el resto de temas con ejercicios de funciones/puntos.

11c. **Nada de scroll horizontal (ni de página ni dentro de tablas o fórmulas).** `assets/resumen.js` reduce al ancho disponible las tablas (envueltas en `.tfit`, escala en `data-fit`) y las fórmulas en pantalla (`fitMath`, parte en líneas y reduce hasta el 35 %); `assets/grafica.js` hace lo mismo con la escalera de diferencias divididas. Al escribir un tema: fórmulas largas con `\begin{aligned}…\\&…` en varias líneas, tablas con pocas columnas y texto que pueda partirse. Comprobación: abrir el tema a 320 y 390 px con los desplegables abiertos; no debe haber barras horizontales ni recortes.

## 4. Flujo de trabajo por tema (subagentes en `.claude/agents/`)

| Agente | Modelo | Función |
|---|---|---|
| `fuentes-calculo` | haiku | Busca en `fuentes_txt/*.txt` los pasajes de un tema en U, S, L, E y devuelve extractos con página impresa, más enunciados de ejercicios. Solo lectura. |
| `resolutor-ejercicios` | opus | Resuelve paso a paso los ejercicios del tema (compara con el desarrollo de E), verifica con sympy y devuelve soluciones con «receta». |
| `redactor-tema` | sonnet | Escribe el HTML final a partir de la plantilla, integrando teoría, explicaciones, ejercicios y fuentes. |
| `revisor-tema` | opus | Revisa rigor matemático, citas de página, cobertura de ejercicios y accesibilidad (render). Devuelve lista de correcciones. |

Pipeline: (1) `fuentes-calculo` → dossier del tema (incluye las preguntas de X según `fuentes_txt/indice_examenes_*.md`); (2) `resolutor-ejercicios` (en paralelo con 3 si es posible); (3) `redactor-tema`; (4) `revisor-tema`; (5) corregir, actualizar `index.html` y avisar al usuario. Al empezar un tema, la conversación principal coordina y **no** escribe el HTML a mano salvo retoques.
Skills de diseño ya disponibles y a usar por el redactor/maquetador: `frontend-design:frontend-design`, `carattere` (tipografía), `componi` (layout), `scrutinio` (accesibilidad/rendimiento), `lucida` (pulido final). Skill propio del proyecto: `resumen-calculo` (`.claude/skills/`).

## 4b. Publicación en GitHub (obligatorio tras cada cambio)
Repositorio: `git@github.com:luk224/Calculo_I.git` (rama `main`, **público**). Web: https://luk224.github.io/Calculo_I/ (GitHub Pages desde `main`, carpeta raíz; hay `.nojekyll`).
**Cada vez que se termine un tema nuevo o se haga un cambio en el proyecto (temas, assets, CLAUDE.md, agentes, soluciones, index.html), y antes de dar la tarea por cerrada:**
1. Actualizar `index.html` (marcar el tema como «listo») si se añadió o terminó un tema.
2. `git add -A`, revisar `git status` (no debe entrar nada de `.gitignore`: los `.pdf` y los 4 textos completos `fuentes_txt/{ingenieros,ejercicios,larson,stewart}.txt` se quedan fuera; regenerarlos desde los PDF si hacen falta).
3. `git commit` con mensaje en español que diga qué tema o cambio (p. ej. «Tema 3.2: series de Taylor»), terminado con la línea de coautoría que indique el entorno.
4. `git pull --rebase origin main` si hace falta y `git push origin main`.
5. Confirmar con `git log -1` y `git status` que quedó sincronizado, e indicar al usuario el enlace de la web.
Un commit por tema o cambio coherente; no acumular varios temas sin subir. No usar `--force`. Si el push falla (red, credenciales), avisar al usuario en lugar de dejarlo sin subir en silencio.

**Dos equipos (este PC y `wyse`, ver `~/UNED/` en wyse):** el trabajo se hace desde ambos y GitHub es la fuente de verdad. Al **empezar** una sesión: `git pull --rebase --autostash origin main`. Al **terminar cada tema** (y cada cambio coherente): commit y `git push origin main` sin esperar a que lo pida el usuario. No trabajar en el mismo repo desde los dos equipos a la vez. Lo que `.gitignore` deja fuera (PDF y textos completos de `fuentes_txt/`) existe en cada equipo por separado: si falta en uno, copiarlo del otro (`tar` sobre SSH) o regenerarlo con `pdftotext`.

## 4c. Contenido como datos (modelo de Física; piloto: 2.3 y 5.3)
Un tema migrado vive en `contenido/tema_X_Y/` y **se edita ahí, nunca en `temas/*.html`** (cada página generada lleva `<!-- GENERADO desde contenido/tema_X_Y/ … no editar a mano -->` y se sobrescribe). Los temas aún no migrados siguen editándose como HTML hasta que se migren (receta en `PLANNING.md`, Fase M).
- Estructura: `tema.json` (clave, `archivo`, `titulo_pagina`, `head` = líneas del `<head>` con `{{titulo}}`/`{{estilo}}`, hero: `kick`, `titulo`, `descripcion`, `chips`; `pie`; `examenes_requeridos`; `num_ejercicios`; `bloques` = orden de la página, un bloque por línea), `estilo.css` (el `<style>` propio), `leyenda.html`, `partes/*.html` (teoría, cajas, figuras `graf`/`bookfig`/`interactivo`, SVG, tablas, quiz, chuleta… tal cual) y `ejercicios/<id>.json` + cuerpo. Formas de ejercicio: `tarjeta` (`article.ejer`: `<id>.enunciado.html` + `<id>.solucion.html`; campos `tipo` E/propio/examen, `nivel` 1-3, `minimo`, `extra`), `practica` (`details.pr`) y `details` (`details.sol` antiguo; `tipo` = «ejemplo» si la fuente es U/S/L). Bloques: `c` comentario, `h2`, `parte`, `ej`, `cont` (contenedor con hijos, p. ej. `div.pract`).
- Para **añadir un ejercicio**: crear su `.json` + `.html` (o `.enunciado/.solucion`) y una línea `{"t":"ej","ref":"<id>"}` en `bloques`; para **añadir una sección**: parte nueva + línea `{"t":"parte",…}`. Si es un examen X, añadir su id a `examenes_requeridos` y sumar a `num_ejercicios`.
- Comandos: `python3 herramientas/tema_datos.py generar X.Y` (regenera una página), `python3 herramientas/construir.py` (regenera todas las migradas; `--probar` además ejecuta las pruebas), `python3 herramientas/tema_datos.py migrar temas/<archivo>.html X.Y` (una sola vez por tema; comprueba `equivale` y falla si no es idéntico) y `… equivale X.Y [original.html]` (la página regenerada == la publicada, normalizando espacios). Clave de 5.4-5.5: `5.4-5.5`.
- **Pruebas** (`python3 pruebas/ejecutar.py --rapido`, unos segundos): integridad de `contenido/` (referencias, huérfanos, exámenes requeridos presentes y de tipo examen, el nº de ejercicios por tipo no baja, página no retocada a mano), estructura de **todas** las páginas (etiquetas balanceadas, ids únicos, enlaces `#`, JSON de `data-g`, `\lim` con subíndice, `$` pares, regla 8 bis sin erratas) y **resultados numéricos recalculados con sympy** en `pruebas/numerico/tX_Y.py` (modelo: `t2_3.py`; al migrar o escribir un tema, añadir su fichero). **Antes de dar un cambio por bueno: `construir.py` + `pruebas/ejecutar.py --rapido`.**
- `capturar_interactivos.py` también actualiza los fragmentos de `contenido/`; después, `construir.py`. Las fases F1-F6 del `PLANNING.md` se aplican ya sobre `contenido/` (para temas migrados).

**Buscador global** (en `index.html`: botón «🔍 Buscar», tecla `/` o Ctrl+K): `assets/busqueda.js` + índice `assets/busqueda_indice.js` generado por `herramientas/construir_busqueda.py` (temas, apartados, cajas, ejercicios y prácticas de todos los temas; lo regenera `construir.py`; funciona desde `file://`). Regenerarlo tras tocar un tema.

## 5. Comandos útiles
- Buscar en un libro: `Grep pattern=… path=fuentes_txt/ingenieros.txt` (usar `-C` para contexto).
- Leer una página de U: `python -c "print(open('fuentes_txt/ingenieros.txt',encoding='utf8').read().split('\f')[PDF-1])"` (PDF = impresa − 2; p. impresa 12 = PDF 10).
- Verificar cálculos: `python -c "import sympy…"` (instalar `sympy` si falta).
- Previsualizar: abrir el HTML en el navegador (o con Claude in Chrome y captura).

## 6. Impresión y PDF
La hoja de impresión está en `assets/resumen.css` (`@media print`: A4, blanco y negro, sin fuentes `.src` ni `details.fuera`, soluciones abiertas, saltos de página controlados). El botón «Imprimir / PDF» de la barra superior lo inyecta `assets/resumen.js`. Para generar PDF: `python herramientas/exportar_pdf.py [filtro…] [--unir todo.pdf] [--color]` (B/N en `pdf/`, color en `pdf/color/`, ignorado por git; botones «Imprimir / PDF» e «Imprimir en color»; `generar_pdfs.bat` hace ambos). Al crear componentes nuevos, añadirles `break-inside: avoid` en el bloque de impresión si no deben partirse.

## 7. Tema claro/oscuro
Por defecto **siempre claro** (el CSS ya no sigue `prefers-color-scheme`); solo es oscuro si el usuario lo eligió con el botón «Claro / oscuro» (se guarda en `localStorage` con la clave `tema`). Para evitar el parpadeo al abrir, **todo HTML lleva en el `<head>`, justo tras `<meta charset>`, el script mínimo** que lee `localStorage` y pone `data-theme` antes del primer pintado (ya está en `plantilla_tema.html` y en `index.html`; no quitarlo). Reglas CSS propias de un tema para el modo oscuro: usar `:root[data-theme="dark"] …`, no `@media (prefers-color-scheme:dark)`.

## Planning de mejora pedagógica
El plan por temas para aplicar el formato «academia» (camino de estudio, práctica, mapa de decisión, formato corto, autoevaluación) está en `PLANNING.md`, con el estado de cada tema y la plantilla de petición. Prototipo de referencia: `temas/tema_2_3_lhopital.html`. Al empezar una sesión, leerlo y continuar por el primer tema sin marcar; actualizar el estado al terminar cada tema.

## Volver al índice
El enlace «← Índice de temas» (`a[href$="index.html"]`) guarda en `sessionStorage` (`volverA`) la ruta del tema (lo hace `assets/resumen.js`) y un script al final de `index.html` hace scroll hasta esa tarjeta y la resalta 2 s. No quitar ninguno de los dos; todo tema nuevo debe usar ese enlace con `href` acabado en `index.html`.
