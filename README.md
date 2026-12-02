# Proyecto de Optimización y Heurística — Planificación de Horarios EII (ULPGC)

Sistema integrado de optimización combinatoria y cuadro de mandos interactivo para el **Diseño Automático de Horarios de la Escuela de Ingeniería Informática (EII - ULPGC)**, curso académico **2026–2027** (Propuesta **D1**, asignatura *Optimización y Heurística*, GCID).

El repositorio unifica de forma modular e independiente las **tres titulaciones de grado** de la Escuela bajo una arquitectura común y una interfaz web en **Streamlit**:

- **`GII/`** — Grado en Ingeniería Informática *(Yone Suárez Viera)*
- **`GCID/`** — Grado en Ciencia e Ingeniería de Datos *(Inés Torres Sánchez)*
- **`GIFM/`** — Grado en Ingeniería Física y Matemática *(María Naranjo Peñate)*

---

## Estructura del Repositorio

```text
ProyectoOH/
├── app.py                         # Cuadro de mandos interactivo unificado (Streamlit)
├── interactive_tools.py           # Exportador .ics, Modo Estudiante y Editor Manual en tiempo real
├── live_runner.py                 # Ejecutor aislado: What-If, Replay del SA y Carrera de Algoritmos
├── generar_activos_integracion.py # Generador reproducible de activos unificados y horarios SA de GII
├── dashboard_data/                # Caché unificada de horarios resueltos (horarios_unificados.csv)
├── .streamlit/config.toml         # Configuración visual (tema académico ULPGC)
├── requirements.txt               # Dependencias unificadas del proyecto completo
├── MEMORIA.md                     # Memoria académica unificada del equipo (11 apartados + uso de IA)
├── README.md                      # Documentación general del proyecto integrado
├── GII/                           # Grado en Ingeniería Informática (4 cursos, mañana y tarde)
│   ├── datos/                     # clases.csv (364 sesiones) y aulas.csv (27 aulas)
│   ├── src/                       # CP-SAT, Recocido Simulado propio, restricciones, visualizador y benchmark
│   ├── horarios/                  # 18 horarios PNG de CP-SAT (1º–4º, Grupos 1, 2, 3 y conjuntos) + gráfica SA
│   ├── horarios_SA/               # 18 horarios PNG generados por Recocido Simulado
│   ├── memoria/                   # MEMORIA.md, benchmark_resultados.csv y gráficas experimentales
│   ├── horario_GII_2026_2027.pdf  # Horario oficial EII 2026–2027 (contraste visual)
│   ├── restricciones.md
│   └── README.md
├── GCID/                          # Grado en Ciencia e Ingeniería de Datos (4 cursos)
│   ├── datos/                     # clases_gcid.csv (150 sesiones) y aulas.csv (26 aulas)
│   ├── src/                       # CP-SAT global, Recocido Simulado (60.000 iter.), restricciones y visualizador
│   ├── horarios_CP-SAT/           # 8 horarios PNG (1º–4º, S1 y S2)
│   ├── horarios_metaheuristica/   # 8 horarios PNG generados por Recocido Simulado
│   ├── graficas/                  # Curvas de convergencia SA (1er y 2º semestre)
│   ├── horario_GCID_2026_2027.pdf # Horario oficial EII 2026–2027 (contraste visual)
│   └── README.md
└── GIFM/                          # Grado en Ingeniería Física y Matemática (4 cursos)
    ├── datos/                     # clases.csv (84 sesiones base), originales/ y aulas.csv (27 aulas)
    ├── src/                       # CP-SAT, unificar_clases.py, metaheuristica/ (SA independiente), restricciones y visualizador
    ├── resultados/                # 16 horarios PNG (8 CP-SAT + 8 SA), CSVs resueltos, estadísticas SA y comparativa
    ├── horario_GIFM_2026_2027.pdf # Horario oficial EII 2026–2027 (contraste visual)
    ├── restricciones.md
    └── README.md
```

---

## Instalación y Ejecución del Cuadro de Mandos (Streamlit)

Se recomienda Python 3.10 o superior. Desde la raíz del repositorio:

```bash
pip install -r requirements.txt
python -m streamlit run app.py
```

### Vistas incluidas en `app.py`

1. **Explorador de Horarios:** cuadrícula interactiva unificada con paleta EII (CP-SAT, Recocido Simulado y comparativa directa con buscador y resaltador), **Modo Mi Horario de Estudiante** (por subgrupo exacto o matrícula mixta multi-curso con cálculo de huecos y exportación a `.ics`), **Editor Manual** con validador de restricciones en tiempo real, contraste directo frente a los 3 PDFs oficiales 2026–2027 recortados al semestre correspondiente y tabla con descargas en CSV, `.ics` y PNG (300 DPI).
2. **Horarios por Profesor y Aula:** calendario semanal individual de cualquier docente (con exportación `.ics`) o aula física, mapa de calor de ocupación de espacios EII y auditoría automática de acoplamiento inter-titulación.
3. **Visión General (EII):** indicadores consolidados de la Escuela (598 sesiones en los CSV de entrada / 645 bloques horarios, 1.127 horas semanales y 27 espacios físicos) y gráficas interactivas por titulación, curso y modalidad.
4. **Resultados y Convergencia:** benchmark multi-semilla de GII (Búsqueda Aleatoria vs. CP-SAT vs. Recocido Simulado), resultados globales de GCID con curvas de convergencia y estadísticas de las 8 instancias de GIFM.
5. **Simulador en Vivo:** laboratorio What-If para reoptimizar en directo ante incidencias (cierre de aulas, bloqueo de días por profesor y ajuste de pesos multiobjetivo), **Replay paso a paso del Recocido Simulado** y **Carrera en directo** entre Búsqueda Aleatoria, CP-SAT y Recocido Simulado.
6. **Modelo Matemático y Catálogo:** formulación formal del problema UCTP, catálogo gráfico de aulas y buscador global de asignaturas y profesorado. Incluye además **Modo Presentación (Proyector)** en la barra lateral.

---

## Memoria Académica Unificada

La memoria grupal completa del proyecto (objetivos, formulación matemática, diseño e implementación de los algoritmos, datos utilizados, resultados experimentales en GII/GCID/GIFM, contraste con los horarios oficiales, limitaciones y declaración del uso de IA) se encuentra en [`MEMORIA.md`](MEMORIA.md).

---

## Ejecución Independiente de cada Titulación

Todos los módulos resuelven sus rutas dinámicamente respecto a su propia carpeta, por lo que pueden ejecutarse directamente desde la raíz del repositorio:

### GII (Grado en Ingeniería Informática)

```bash
python GII/src/modelo_base.py
python GII/src/metaheuristica_sa.py
python GII/src/evaluador_benchmark.py
```

### GCID (Grado en Ciencia e Ingeniería de Datos)

```bash
python GCID/src/modelo_base.py
python GCID/src/metaheuristica.py
```

### GIFM (Grado en Ingeniería Física y Matemática)

```bash
python GIFM/src/modelo_base.py
```

### Regeneración de activos unificados del cuadro de mandos

```bash
python generar_activos_integracion.py
```

---

## Resumen Global de Resultados

| Titulación | Cursos | Sesiones CSV (Bloques) | Horas/Sem | Motores Implementados | Factibilidad | Particularidades Modeladas |
| :--- | :---: | :---: | :---: | :--- | :---: | :--- |
| **GII** | 1º–4º (S1 y S2) | 364 (364) | 625 h | CP-SAT + SA Propio + Random Baseline | 100 % | Turno tarde (G3), subgrupos jerárquicos, laboratorio `LF-4` |
| **GCID** | 1º–4º (S1 y S2) | 150 (150) | 260 h | CP-SAT Global + SA Propio (60.000 iter.) | 100 % | 0 huecos duros, equilibrio 1º, J–V libres 3º S2, aula `A2-5` |
| **GIFM** | 1º–4º (S1 y S2) | 84 (131) | 242 h | CP-SAT + SA Propio Independiente (1.000 iter.) | 100 % | Bloques con semanas activas, aula `A3-1`, jornada ampliada 3º S2 |

---

## Equipo

- **Yone Suárez Viera** — GII, Integración y Cuadro de Mandos Unificado
- **Inés Torres Sánchez** — GCID, Arquitectura Base y Formulación Común
- **María Naranjo Peñate** — GIFM, Desglose en Bloques, Semanas Activas y Recocido Simulado Independiente
