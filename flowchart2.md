```mermaid
flowchart TD
    A([Start]) --> B[/Input Score1/]
    B --> C[/Input Score2/]
    C --> D[/Input Score3/]
    D --> E["Average ← (Score1 + Score2 + Score3) / 3"]
    E --> F[/Display Average/]
    F --> G([End])
```