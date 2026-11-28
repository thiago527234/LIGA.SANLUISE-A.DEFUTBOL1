## Liga Sanluiseña de Fútbol

Programa de la Liga Sanluiseña de Fútbol en Python.

## Diagrama de flujo

```mermaid
flowchart TD
    A([Inicio]) --> M[/Mostrar menú y leer opción/]
    M --> D{¿Qué opción?}
    D -->|1| C[Crear partido]
    D -->|2, 4, 5, 6| V[Ver partidos, resultados,<br>tabla o goleadores]
    D -->|7| T[Comprar entradas]
    D -->|8| B[Buscar por equipo]
    D -->|9| X[Eliminar partido]
    D -->|Otra| I[Opción no válida]
    D -->|0| F([Fin])
    C & V & T & B & X & I --> R([Volver al menú])
    D -->|3| E[Elegir partido]
    E --> Q{¿Eligió un<br>partido válido?}
    Q -->|No| R
    Q -->|Sí| G{¿Está en juego?}
    G -->|No| H{¿Iniciar o<br>reabrir?}
    H -->|No| R
    H -->|Sí| P[/Leer acción/]
    G -->|Sí| P
    P --> K{¿Qué acción?}
    K -->|1 a 6| L[Minutos, goles, tarjetas,<br>borrar o ver detalle]
    L --> P
    K -->|Otra| P
    K -->|7| N{¿Confirma<br>el final?}
    N -->|No| P
    N -->|Sí| O[Finalizar partido]
    O --> R
    K -->|0| R
    R --> M
```
