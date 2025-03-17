+---------------------+
|       Game          |     <<Main Entry Point>>
+---------------------+          
| - gameState: String |          +---------------------+
| - players: Player[] |<>--------|      Player         |  
+---------------------+          +---------------------+
| + main(args: String[]): void   | | - name: String     |
| + start(): void                | | - score: int       |
+---------------------+          | + play(): void      |
                                 +---------------------+

                                 +---------------------+
                                 |      Board          |
                                 +---------------------+
                                 | - size: int         |
                                 | - cells: Cell[][]   |
                                 +---------------------+
                                 | + initialize(): void|
                                 | + draw(): void      |
                                 +---------------------+
