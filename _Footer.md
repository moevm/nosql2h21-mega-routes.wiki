# Neo4j model
![](https://sun1-96.userapi.com/impg/rSyHNgCENw7stAC1oR8FhTg_dPNU54oapsjqbg/Av-qsWaLV9w.jpg?size=436x68&quality=96&sign=de5bf7bdde97f67b85eaee3de914bc5e&type=album)
## Node labels
### Building
* id          (int 4b)         - id узла
* street      (string 25 * 2b) - название улицы
* housenumber (string 10 * 2b) - номер дома
* lat         (float 8b)       - широта
* lon         (float 8b)       - долгота  

Sum = 90b
### WayNode
* id  (int 4b)   - id узла
* lat (float 8b) - широта
* lon (float 8b) - долгота  

Sum = 20b