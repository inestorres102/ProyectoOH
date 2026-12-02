# ProyectoOH
# GIFM | Generación y Optimización de Horarios Académicos

Sistema de planificación y optimización de horarios del **Grado en Ingeniería Física y Matemática (GIFM)** de la Universidad de Las Palmas de Gran Canaria (ULPGC), desarrollado para la asignatura **Optimización y Heurística**.

La implementación abarca los cuatro cursos y sus dos cuatrimestres, con un total de **84 sesiones académicas y 27 aulas**.

Se combinan dos métodos de resolución:

- **CP-SAT (Google OR-Tools):** modelo de programación con restricciones para obtener soluciones óptimas.
- **Recocido Simulado (Simulated Annealing):** metaheurística propia para generar y mejorar soluciones mediante búsqueda de vecindad.

El desarrollo destaca por el tratamiento de las semanas activas y la descomposición de las sesiones en bloques horarios.

---

## Estructura del proyecto

```text
GIFM/
├── datos/
│   ├── aulas.csv
│   ├── clases.csv
│   └── originales/
│
├── src/
│   ├── modelo_base.py
│   ├── restricciones.py
│   ├── visualizador.py
│   └── metaheuristica/
│       ├── evaluacion.py
│       ├── movimientos.py
│       └── recocido_simulado.py
│
├── resultados/
│   ├── Primero/
│   ├── Segundo/
│   ├── Tercero/
│   └── Cuarto/
│
├── horario_GIFM_2026_2027.pdf
└── README.md
```

### Componentes principales

- `modelo_base.py`: construcción y ejecución del modelo CP-SAT y coordinación de los algoritmos.
- `restricciones.py`: definición de las restricciones y preferencias.
- `evaluacion.py`: validación de horarios y cálculo del coste.
- `movimientos.py`: generación de soluciones vecinas.
- `recocido_simulado.py`: implementación de la metaheurística.
- `visualizador.py`: generación de los horarios gráficos.

---

## Características del modelo

La planificación utiliza cinco días lectivos, de lunes a viernes, con una jornada estándar de `08:30–14:30`, dividida en seis franjas de una hora.

Para tercero del segundo cuatrimestre se permite una ampliación excepcional hasta las `16:30`.

Entre las particularidades modeladas destacan:

- **Semanas activas:** los conflictos se comprueban teniendo en cuenta las semanas reales de impartición de cada sesión.
- **Desglose en bloques:** las sesiones se distribuyen en bloques de dos horas y, cuando corresponde, uno adicional de una hora.
- **Compatibilidad de grupos:** se evitan coincidencias entre sesiones que comparten alumnado.
- **Asignación de aulas:** se comprueban la disponibilidad, la tipología y la capacidad de los espacios.

### Restricciones y función objetivo

El modelo garantiza la ausencia de conflictos de estudiantes, profesorado y aulas, además de respetar la duración y distribución temporal de las sesiones.

Para mejorar la calidad de los horarios se minimizan dos penalizaciones:

| Preferencia | Penalización |
|---|---:|
| Sesiones que comienzan en las dos últimas franjas del viernes | +10 |
| Sesiones teóricas asignadas a un aula distinta de A3-1 | +2 |

---

## Métodos de resolución

**CP-SAT**

Se construye un modelo de optimización con OR-Tools que incorpora las variables de decisión, las restricciones académicas y la función objetivo. En las pruebas realizadas, el solver obtuvo soluciones óptimas para las ocho instancias.

**Recocido Simulado**

Se desarrolla una implementación propia que parte de una solución inicial independiente y explora alternativas mediante tres movimientos:

- Desplazamiento temporal de sesiones.
- Intercambio de sesiones.
- Cambio de aula.

Las soluciones se evalúan comprobando su validez y calculando su coste. Se utiliza el criterio de Metropolis y un enfriamiento geométrico para guiar la búsqueda.

| Parámetro | Valor |
|---|---:|
| Iteraciones | 1.000 |
| Temperatura inicial | 10 |
| Temperatura final | 0,01 |
| Factor de enfriamiento | 0,995 |
| Semilla | 42 |

---

## Instalación y ejecución

Se requiere Python 3.10 o superior.

```bash
pip install ortools pandas matplotlib
```

Desde la raíz del repositorio:

```bash
python GIFM/src/modelo_base.py
```

También puede ejecutarse desde la carpeta `GIFM/`:

```bash
python -m src.modelo_base
```

El proceso genera los horarios de CP-SAT y Recocido Simulado para los cuatro cursos y sus dos cuatrimestres.

---

## Resultados experimentales

Se evaluaron las ocho instancias del GIFM, comparando los costes y tiempos de ejecución de ambos métodos.

| Curso | Cuatrimestre | Sesiones | Coste CP-SAT | Coste inicial SA | Coste final SA | Tiempo CP-SAT | Tiempo SA |
|---|---|---:|---:|---:|---:|---:|---:|
| 1.º | 1.º | 7 | 0 | 26 | 2 | 0,090 s | 4,92 s |
| 1.º | 2.º | 6 | 0 | 14 | 2 | 0,073 s | 5,34 s |
| 2.º | 1.º | 9 | 0 | 14 | 4 | 0,083 s | 5,97 s |
| 2.º | 2.º | 12 | 0 | 28 | 4 | 0,291 s | 11,66 s |
| 3.º | 1.º | 10 | 0 | 42 | 10 | 0,231 s | 6,72 s |
| 3.º | 2.º | 16 | 0 | 42 | 18 | 1,326 s | 21,90 s |
| 4.º | 1.º | 16 | 0 | 40 | 4 | 0,304 s | 5,43 s |
| 4.º | 2.º | 8 | 0 | 8 | 0 | 0,068 s | 2,54 s |

**Conclusiones:**

- CP-SAT obtuvo soluciones `OPTIMAL` en las ocho instancias, todas con coste cero.
- Recocido Simulado generó soluciones válidas en los ocho casos.
- La metaheurística redujo el coste total de 214 a 44 puntos.
- La instancia de tercero del segundo cuatrimestre presentó el mayor tiempo de ejecución.
- Ambos métodos alcanzaron coste cero en cuarto curso, segundo cuatrimestre.

Los resultados muestran la eficacia de CP-SAT para resolver estas instancias y la capacidad del Recocido Simulado para generar soluciones alternativas y mejorar progresivamente su calidad.

---

## Resultados generados

Los archivos se organizan por curso dentro de `resultados/` e incluyen:

- 8 horarios PNG de CP-SAT.
- 8 horarios PNG de Recocido Simulado.
- Archivos CSV con las asignaciones.
- Estadísticas y resultados comparativos de los algoritmos.

--
