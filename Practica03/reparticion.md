# Repartición – Práctica 3: Pearson, Spearman, Kendall y Chi cuadrada

> **Todo va en un solo notebook (.ipynb).** Cada persona trabaja su bloque completo, en orden, y no regresa a bloques anteriores.

## Orden del notebook

| Bloque | Contenido | Responsable |
|---|---|---|
| 0 | Cabecera, imports, carga de datos y funciones comunes | Persona 1 |
| A | Conjunto A – Pearson | Persona 1 |
| B | Conjunto B – Spearman | Persona 2 |
| C | Conjunto C – Kendall + Comparativa (punto 7) | Persona 3 |
| D | Conjunto D – Chi cuadrada | Persona 4 |
| T | Tablero interactivo (punto 8) + cierre del reporte | Persona 4 |

---

## Persona 1: Bloque 0 + Conjunto A (Pearson)

### Bloque 0: base del notebook
- Cabecera del notebook (según "ReglasEvaluación"), imports y carga de los 4 CSV.
- **Funciones comunes** (todos las usan): ver el [índice de funciones del Bloque 0](#índice-de-funciones-del-bloque-0).
- Plantilla del reporte (portada, índice y estructura por secciones).

### Conjunto A
- Limpieza (1a) y justificación de por qué no se usan nominales ni identificadores.
- EDA univariado (2a) y matriz de dispersión (2b).
- Supuestos (2c): i, ii (normalidad), iii (linealidad), iv (homocedasticidad) y v.
- Tabla de decisión (2d).
- **Punto 3 completo**: matriz de Pearson y p-values, IC con z de Fisher, r², magnitud y el registro artificial (120 °C / 400 min) comparando r y ρs.

---

## Persona 2: Conjunto B (Spearman)

- Limpieza (1a), EDA (2a), matriz de dispersión (2b).
- Supuestos (2c): i, v, vi (monotonía) y vii (empates).
- Tabla de decisión (2d).
- **Punto 4 completo**:
  - Matriz de Spearman y p-values de los 10 pares.
  - ρs manual en al menos 2 pares (uno con empates) con las dos fórmulas, y explicar la diferencia.
  - IC bootstrap (2,000 remuestras, semilla 42) en al menos 4 pares.
  - r vs ρs en los 10 pares; logaritmo de `vibracion_mm_s` y `costo_mantenimiento_kUSD` vs `antiguedad_anios`.
- Guardar el resultado como `dfB_limpio` (lo usa la Persona 3).

---

## Persona 3: Conjunto C (Kendall) + Comparativa

### Conjunto C
- Limpieza (1a) y codificación ordinal según el diccionario de datos (1b).
- EDA (2a) y heatmaps de frecuencias por par (2b).
- Supuestos (2c): i, v, vi y vii.
- Tabla de decisión (2d).
- **Punto 5 completo**:
  - τb y p-value de los 6 pares.
  - τb vs τc en `estado_estructural`–`prioridad_intervencion`, y por qué no tau-a.
  - ρs de los mismos pares vs τb.
  - Codificación alfabética y comparación con la del diccionario.

### Comparativa (punto 7)
- τb sobre los pares de `dfB_limpio` y tabla con r, ρs y τ por par.
- Similitudes y diferencias, y sus causas.
- Significancia vs relevancia práctica, comparaciones múltiples y ancho de los IC.
- Por qué vibración y costo se correlacionan sin causalidad.
- Recomendaciones finales: qué coeficiente o prueba usar en cada escenario.

---

## Persona 4: Conjunto D (Chi²) + Tablero + cierre

### Conjunto D
- Limpieza (1a) y unificación de categorías de texto (1c), con tabla antes/después.
- EDA (2a), tablas de contingencia y barras apiladas (2b).
- Supuestos (2c): i y v.
- Tabla de decisión (2d).
- **Punto 6 completo** (usando `chi2_completo`):
  - Los 3 pares con H0/H1, χ², gl, p y decisión (α = 0.05).
  - Tablas observada y esperada.
  - V de Cramér, residuos estandarizados y heatmap de residuos.
  - Prueba de 10,000 permutaciones.

### Tablero interactivo (punto 8)
- Selector de conjunto, variables X/Y y método.
- Dispersión (y rangos para Spearman), coeficiente, p, IC 95 % y n.
- Heatmap de la matriz del conjunto y método.
- Semáforo de supuestos y advertencia si el método no es adecuado.
- Sección de Chi² con tablas, χ², gl, p, V de Cramér y heatmap de residuos.

### Cierre del reporte
- Integración final: numeración de figuras y tablas, índice y revisión de formato.

---

## Índice de funciones del Bloque 0

> **Ya están programadas y probadas** en el Bloque 0 del notebook (celda 0.8: 12 pruebas). En el notebook, cada función tiene su propia celda con el título `0.x.y nombre(...)`, y debajo de cada `def` viene: **Inciso, Qué hace, Recibe, Regresa y Ejemplo**.

**Reglas comunes a todas las funciones**
- Regresan datos (`DataFrame`, `dict` o números), así que también sirven para el tablero.
- Las que dibujan tienen `graficar=True`. Con `titulo="Figura X.n. ..."` titulan la figura y con `archivo="figura_X.n_nombre"` la guardan en `figuras/`.
- `metodo` siempre es `"pearson"`, `"spearman"` o `"kendall"`; Kendall es siempre **tau-b**.
- Las ordinales de texto (conjunto C) deben ir **ya codificadas** antes de pasarlas a funciones numéricas.

| # | Función | Inciso | Regresa | La usan |
|---|---|---|---|---|
| 0.1.1 | `cargar_datos()` | 1a | `dict` `{"A": df, "B": df, "C": df, "D": df}` (ya cargados como `dfA`…`dfD`) | Todos |
| 0.1.2 | `columnas_por_escala(conjunto, *escalas)` | 1a | `list` de columnas con esa escala, p. ej. `columnas_por_escala("B", "cuantitativa", "ordinal")` | Todos, T |
| 0.1.3 | `guardar_figura(fig, archivo)` / `cerrar_figura(fig, titulo, archivo)` | 9a | Ruta del PNG / nada (titula, guarda y muestra) | Todos |
| 0.1.4 | `perfil_datos(df, nombre)` | 1a | `DataFrame`: variable, tipo_dato, escala_anexo_A, no_nulos, faltantes, valores_unicos, categorias_unicas | A, B, C, D |
| 0.2.1 | `limpiar(df, nombre)` | 1a | `(df_limpio, conteos)`; quita duplicados exactos y luego faltantes, y conserva el orden de registro | A, B, C, D |
| 0.3.1 | `eda_cuantitativa(df, cols)` | 2a | `DataFrame` de descriptivos + asimetría + curtosis; figura de histograma y caja | A, B, D |
| 0.3.2 | `eda_categorica(df, cols, orden=None)` | 2a | `dict` `{variable: tabla de frecuencias}`; figura de barras | A, B, C, D |
| 0.4.1 | `coeficiente(x, y, metodo)` | 3, 4, 5 | `(coef, p)` | Todos, T |
| 0.4.2 | `matriz_corr(df, cols, metodo)` | 3a, 4a, 5a | `(matriz, pares)`; pares: variable_x, variable_y, coeficiente, p, n, significativo; mapa de calor | A, B, C, T |
| 0.4.3 | `ic_fisher(r, n)` | 3b | `(li, ls)` | A, T |
| 0.4.4 | `interpretar_magnitud(r)` | 3b | `str`, p. ej. `"moderada negativa"` | A, B, C |
| 0.4.5 | `ic_bootstrap(x, y, metodo, B=2000, seed=42)` | 4c | `(li, ls)`; con `regresar_distribucion=True`, también los B coeficientes | B, C, T |
| 0.4.6 | `correlacion(x, y, metodo)` | 8b | `dict`: coeficiente, p, ic_inferior, ic_superior, metodo_ic, n, magnitud, significativo | T |
| 0.5.1 | `autocorr_lag1(df, cols)` | 2c-i | `DataFrame`: variable, autocorr_lag1, valor_absoluto, cumple, decision | A, B, C, D |
| 0.5.2 | `normalidad(df, cols)` | 2c-ii | `DataFrame`: variable, W, p, cumple, decision; figura Q-Q | A, T |
| 0.5.3 | `linealidad(x, y, ax=None)` | 2c-iii | `dict`: c, t, p, cumple, decision, ajustados, residuos; gráfica de residuos | A, T |
| 0.5.4 | `homocedasticidad(x, y, graficar=False, ax=None)` | 2c-iv | `dict`: bp_estadistico, bp_p, levene_estadistico, levene_p, cumple (decide Breusch-Pagan), cumple_levene, decision | A |
| 0.5.5 | `atipicos(df, cols, pares=None, metodo="pearson")` | 2c-v | `dict`: `"resumen"` (marcados por variable), `"marcas"` (máscara booleana), `"pares"` (coeficiente con y sin atípicos) | A, B, C, D, T |
| 0.5.6 | `monotonia_cuartiles(x, y)` | 2c-vi | `dict`: `"tabla"` (mediana de Y por cuartil de X), `"direccion"`, `"cumple"` | B, C, T |
| 0.5.7 | `empates(df, cols)` | 2c-vii | `DataFrame`: valores_repetidos, observaciones_empatadas, pares_empatados, pct_pares_empatados, hay_empates | B, C |
| 0.6.1 | `interpretar_v_cramer(v)` | 6c | `str`: despreciable, pequeño, mediano o grande (cortes 0.07, 0.21 y 0.35) | D, T |
| 0.6.2 | `chi2_completo(df, var1, var2, orden1=None, orden2=None)` | 6a–6c | `dict`: observada, esperada, chi2, gl, p, decision, v_cramer, interpretacion_v, residuos_estandarizados, residuos_ajustados, pct_esperadas_menor_5, resumen; mapa de calor de residuos | D, T |
| 0.7.1 | `tabla_decision(filas)` | 2d | `DataFrame`: Par, Supuesto, Evidencia, Decisión, Recomendado. Recibe una lista de `dict` con par, supuesto, evidencia, cumple (bool) y recomendado | A, B, C, D |
| 0.7.2 | `semaforo_supuestos(df, x, y, metodo, conjunto)` | 8d | `dict`: `"semaforo"` (verde/amarillo/rojo por supuesto) y `"advertencias"` (p. ej. Pearson sobre ordinal) | T |
| 0.8 | Pruebas del Bloque 0 | — | 12 comprobaciones con `assert` | — |

**Constantes del Bloque 0**

| Constante | Qué contiene |
|---|---|
| `SEED` | 42 |
| `ALFA` | 0.05 |
| `UMBRAL_AUTOCORR` | 0.15 |
| `METODOS`, `NOMBRE_METODO` | Los tres métodos y su nombre para títulos |
| `ESCALAS` | La escala de cada variable de A a D, según el Anexo A |
| `ORDEN_C` | El orden de las ordinales de texto del conjunto C, de menor a mayor (insumo del inciso 1b) |
| `COLOR_PRINCIPAL`, `COLOR_RESALTE`, `COLORES_CATEGORIAS`, `CMAP_DIVERGENTE`, `CMAP_SECUENCIAL` | Colores de las gráficas |

**Numeración de figuras y tablas:** cada una lleva la letra de su bloque (Figura B.3, Tabla D.2), para que nadie tenga que renumerar lo de otro.

---

## Reglas del equipo

1. **Un solo notebook** para toda la práctica, con los bloques en el orden de arriba.
2. **La Persona 1 entrega primero el Bloque 0 ya probado.** Antes de que lo escriba, definan juntos los nombres y parámetros de las funciones para que nadie tenga que reabrirlo.
3. Cada dataframe limpio se guarda como `dfA_limpio`, `dfB_limpio`, `dfC_limpio` y `dfD_limpio` para que los bloques siguientes y el tablero los usen sin tocar código ajeno.
4. Cada quien comenta su código y escribe su parte del reporte, con figuras y tablas tituladas y evidencia de resultados (las capturas de código no cuentan).
5. En la evaluación cada pregunta la contesta alguien distinto, así que cada quien debe dominar su método completo.
