# CC-232 G02 — Rol B: Grafo, Vecindarios y Similitud

- **Estudiante:** Steven Alexander Villanueva Navarro (`20244660D`)
- **Curso:** CC-232 Algoritmos y Estructuras de Datos (UNI, 2026-2)
- **Repositorio integrado:** [CC232-Proyecto-Final](https://github.com/Marco-H-B/CC232-Proyecto-Final)

## Alcance del Rol B
- **Semanas:** 3, 6, 11, 12 y aporte **CS166-B** (Odd Sketch, saturación e identidad).
- **Código propio:** `src/b_grafo/` (`TransferBatch`, `BalancedAccounts`, `AccountGraph`, `OddSketch`, `NeighborhoodSimilarity`).

## Compilación, ejecución y pruebas
Requisitos: JDK 17+ (`javac --release 17`), sin bibliotecas externas ni colecciones de `java.util` en el núcleo.

```bash
# Compilar módulos del Rol B junto con la base común/ledger
javac --release 17 -d out src/comun/*.java src/a_ledger/*.java src/b_grafo/*.java

# Ejecutar pruebas del Rol B (en el repositorio integrado)
bash test.sh --case S03
bash test.sh --case S06
bash test.sh --case S11
bash test.sh --case S12
bash test.sh --case CS166B

# Ejecución completa en el repositorio integrado
bash run.sh --graph matrix --dfs rec
```

## Rutas de entregables
- **Código fuente:** `src/b_grafo/`
- **Pruebas:** `tests/TestsB.java`
- **Evidencia (13 semanas):** [docs/evidencia/B.md](docs/evidencia/B.md)
- **Investigación CS166:** [docs/research/B.md](docs/research/B.md)
- **Contribuciones y atribuciones:** [CONTRIBUTIONS.md](CONTRIBUTIONS.md)
- **Declaraciones:** [DECLARACIONES.md](DECLARACIONES.md)
- **Protocolo y resultados:** [experiments/](experiments/) y [results/](results/)
