# Contribuciones — Rol B (Steven Alexander Villanueva Navarro)

- **Código de estudiante:** `20244660D`
- **Repositorio personal:** `https://github.com/TerroncitoDev08/CC232-G2-Rol-B`
- **Repositorio integrado del equipo:** [CC232-Proyecto-Final](https://github.com/Marco-H-B/CC232-Proyecto-Final)

## Tareas y alcance propio
| Semana / Aporte | Operación / Módulo | Archivo principal | Pruebas |
|---|---|---|---|
| **S03** | Procesamiento por lotes con cola circular, pila LIFO y reversión (`replayBatch`) | `src/b_grafo/TransferBatch.java` | `S03` |
| **S06** | Índice balanceado AVL con rotaciones simples y dobles (`loadAccountCut`) | `src/b_grafo/BalancedAccounts.java` | `S06` |
| **S11 / S12** | Grafo dirigido (lista/matriz), BFS (`traceReachability`), DFS iterativo/recursivo y componentes (`scanIslands`) | `src/b_grafo/AccountGraph.java` | `S11`, `S12` |
| **CS166-B** | Odd Sketch (MinHash SplitMix64, paridad, control de régimen/saturación) y consulta de similitud | `src/b_grafo/OddSketch.java`, `src/b_grafo/NeighborhoodSimilarity.java` | `CS166B` |

## Colaboración y atribución cruzada
- **Rol A (Marco Antonio Huamani Bonifacio, `20232741D`):** provee `Transfer`, `IntList`, `ChainedHashMap` y `ExactNeighborhoods` (baseline).
- **Rol C (Enrique Alejandro Paul Flores, `20222166G`):** implementa `TransferBatch.BatchTarget` en `FraudEngine` y consume `NeighborhoodSimilarity.NeighborSet` y `AccountGraph`.

## Registro de cambios hacia la integración
- **Bloque 1 (para `AccountStats` y `Evaluator`):** `OddSketch.java`, `NeighborhoodSimilarity.java`, `BalancedAccounts.java`.
- **Bloque 2 (subido al repositorio personal):** `AccountGraph.java`, `TransferBatch.java`, `TestsB.java`, `docs/evidencia/B.md`, `docs/research/B.md`.
- *(Los SHA finales personal e integrado se registran en Moodle al cierre de la entrega, sin incluirlos dentro del propio commit que identifican).*
