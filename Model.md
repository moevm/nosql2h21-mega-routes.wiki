# Neo4j model
![](https://sun9-82.userapi.com/impg/6DmA4exTVgxaTxoonGcA8a3-NqLjFFzdxRjMFw/eK2iBz8RC_c.jpg?size=376x129&quality=96&sign=cbeefbaebf92b4257c96cd72926fbc29&type=album)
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
# Оценка
## Для Neo4j:
Пусть N - число узлов WayNode, B - число узлов Building и W - число отношений Way. l1 - длина Relation.ways, l2 - длина Way.nodes, l3 - длина Node.ways  
Тогда чистый объем базы данных будет иметь вид: 20 N + 90 B + 37 W  
Пусть в грооде L улиц и все они с двусторонним движением. На каждой улице расположено по 30 зданий, и на кадой улице на карте нанесено по 40 точек. Тогда имеем N = 40 L, B = 30 L, W = 78 L, и конечная формула объема базы данных будет иметь вид: 800 L + 2700 L + 2886 L = 6386 L  
Избыточность в данной бд отсутствует в виду использования графовой бд и картографических данных, которые и являются графом.
## Для SQL:
Пусть B - число записей Buildings, R - число записей Relation, W - число записей Way и N - число записей Nodes  
Тогда чистый объем базы данных будет иметь вид: 90 B + 54 R + 4 W + 20 N  
А фактический объем будет иметь вид: 90 B + (4l1+54) R + (4l2+4) W + (4l3+20) N  
Избыточность в этом случае равна (90 B + (4l1+54) R + (4l2+4) W + (4l3+20) N)/(90 B + 54 R + 4 W + 20 N)  
Основной составляющей избыточности является длина массива ways  
Пусть в горооде также L улиц и все они с двусторонним движением, и на каждой улице по 40 зданий. Каждая улица состоит из 10 участков, на каждый из которых приходится по 5 узлов. Тогда получим:  
3600 L + 54 L + 40 L + 820 L = 4514 L  
3600 L + 94 L + 250 L + 1164 L = 5108 L  
5108 L / 4514 L = 1.13  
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