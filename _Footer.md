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
# SQL model
![](https://sun9-78.userapi.com/impg/rXfTCXI_JU86TBlIXtMmvHQEID_xjQtUAv5RKg/BwFuE3qtHQQ.jpg?size=390x129&quality=96&sign=c4b1d1d3d5429211674b6dce5fb28b88&type=album)
## Entities
### Building
* id          (int 4b)         - id узла
* street      (string 25 * 2b) - название улицы
* housenumber (string 10 * 2b) - номер дома
* lat         (float 8b)       - широта
* lon         (float 8b)       - долгота  

Sum = 90b
### Relation
* id   (int 4b)          - id отношения
* name (string 25 * 2b)  - название улицы
* ways (arr of int (4b)) - id коллекций Way, которые образуют отношение улицы  

Sum = 4b * arr_length + 54b
### Way
* id    (int 4b)          - id дороги
* nodes (arr of int (4b)) - id коллекций Node, которые входят в данный участок дороги  

Sum = 4b * arr_length + 4b
### Node
* id   (int 4b)          - id узла
* ways (arr of int (4b)) - id коллекций Way, в которые входит данный узел
* lat  (float 8b)        - широта
* lon  (float 8b)        - долгота  

Sum = 4b * arr_length + 20b
# Запросы
## Поиск здания по адресу
* Neo4j
> MATCH (b:Building)  
> WHERE b.street=STREET_NAME and b.housenumber=HOUSENUMBER  
> RETURN b  
* SQL
> SELECT * FROM Buildings  
> WHERE Buildings.street = STREET_NAME AND Buildings.housenumber = HOUSENUMBER  
## Поиск ближайшего узла дороги к заданным координатам
* Neo4j
> match (n:WayNode)  
> where lat-0.002 <= n.lat and n.lat <= lat+0.002 and  
>       lon-0.002 <= n.lon and n.lon <= lon+0.002  
> WITH n, distance(point({latitude:n.lat, longitude:n.lon}), point({latitude: lat, longitude: lon})) as dist  
> ORDER BY dist ASC  
> RETURN n limit 1  
* SQL
> SELECT *, sqrt(power(Nodes.lat - lat, 2)+power(Nodes.lon - lon, 2)) AS dist FROM Nodes  
> WHERE (Nodes.lon > lon-0.002) AND (Nodes.lon < lon+0.002) AND  
>       (Nodes.lat > lat-0.002) AND (Nodes.lat < lat+0.002)  
> ORDER BY dist  
> LIMIT 1  
# Вывод
* Схема модели Neo4j оказалась оптимальной для данного типа задач
* БД Neo4j предоставляет богатый API для работы с графами, в частности - с OST