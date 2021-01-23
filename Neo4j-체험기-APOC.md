
개발자 가이드  개발자용
=====
그래프 모델링 리팩토링

------
-contratint 조회, 삭제
 CALL db.constraints
 DROP description(<-call db.constraints의)

CREATE CONSTRAINT ON (airport:Airport)
ASSERT airport.code IS UNIQUE

공항 데이터 샘플 분석
Year, Month, DayofMonth, DayOfWeek, DepTime, CRSDepTime, ArrTime, CRSArrTime, UniqueCarrier, FlightNum, TailNum, 
ActualElapsedTime, CRSElapsedTime, AirTime, ArrDelay, DepDelay, 
Origin, Dest, Distance, TaxiIn, Delay, Cancelled, Cancellation WeatherDelay, NASDelay, SecurityDelay, LateAircraftDelay
2008,1,3,4,2003, 1955,2211,2225, WN, 335, N712SW,
128,150,116, -14,8, 
IAD, TPA, 810,4,8,0,, 0, NA, NA, NA, NA, NA

2008,1,3,4,754,735,1002,1000, WN, 3231, N772SW, 
128,145,113,2,19, 
IAD, TPA, 810,5,10,0,, 0, NA, NA, NA, NA, NA

2008,1,3,4,628,620,804,750, WN, 448, N428WN, 
96,90,76,14,8, 
IND, BWI, 515,3,17,0,, 0, NA, NA, NA, NA, NA

---

공항 데이터 세트
LOAD CSV WITH HEADERS FROM "https://raw.githubusercontent.com/neo4j-contrib/training/master/modeling/data/flights_1k.csv" AS row
MERGE (origin:Airport {code: row.Origin})
MERGE (destination:Airport {code: row.Dest})
MERGE (origin)-[connection:CONNECTED_TO {
  airline: row.UniqueCarrier,
  flightNumber: row.FlightNum,
  date: date({year: toInteger(row.Year), month: toInteger(row.Month), day: toInteger(row.DayofMonth)}),
  cancelled: row.Cancelled,
  diverted: row.Diverted}]->(destination)
ON CREATE SET connection.departure = localtime(apoc.text.lpad(row.CRSDepTime, 4, "0")),
              connection.arrival = localtime(apoc.text.lpad(row.CRSArrTime, 4, "0"))

-> row.Diverted 항목이 csv 파일에 없는데...
-> 새로운 항목을 넣어면 에러가 나는데...

vs

LOAD CSV WITH HEADERS FROM "https://raw.githubusercontent.com/neo4j-contrib/training/master/modeling/data/flights_1k.csv" AS row
MERGE (origin:Airport {code: row.Origin})
MERGE (destination:Airport {code: row.Dest})
MERGE (origin)-[connection:CONNECTED_TO {
  airline: row.UniqueCarrier,
  flightNumber: row.FlightNum,
  date: date({year: toInteger(row.Year), month: toInteger(row.Month), day: toInteger(row.DayofMonth)}),
  cancelled: row.Cancelled,
  diverted: row.Diverted,
  departure: localtime(apoc.text.lpad(row.CRSDepTime, 4, "0")),
  arrival: localtime(apoc.text.lpad(row.CRSArrTime, 4, "0"))}]->(destination)

->ON CREATE SET을 사용하는 경우와 그냥 속성으로 사용하는 경우의 차이점이


-속성을 부울로 변환
-----
MATCH (:Airport)-[connectedTo:CONNECTED_TO]->(:Airport)
CALL apoc.refactor.normalizeAsBoolean(connectedTo, "diverted", ["1"], ["0"])
RETURN count(*)

-----
MATCH (origin:Airport)-[connectedTo:CONNECTED_TO]->(departure)
CALL apoc.refactor.normalizeAsBoolean(connectedTo, "cancelled", ["1"], ["0"])
RETURN count(*)

-----

UNWIND ["cancelled", "reverted"] AS propertyToDelete
CALL apoc.periodic.iterate(
  "MATCH (:Airport)-[connectedTo:CONNECTED_TO]->(:Airport) RETURN connectedTo",
  "CALL apoc.refactor.normalizeAsBoolean(connectedTo, $propertyToDelete, ['1'], ['0'])
   RETURN count(*)",
  {params: {propertyToDelete: propertyToDelete}, batchSize: 100})
YIELD batches
RETURN propertyToDelete, batches

->reverted 속성은 또 어디서 나온거?

-----

MATCH (origin:Airport)-[connectedTo:CONNECTED_TO]->(destination)
WHERE connectedTo.cancelled
RETURN origin.code AS origin,
       destination.code AS destination,
       connectedTo.date AS date,
       connectedTo.departure AS departure,
       connectedTo.arrival AS arrival

-----
-관계에서 노드 만들기, 관계 정리하기

CALL apoc.periodic.iterate(
  "MATCH (origin:Airport)-[connected:CONNECTED_TO]->(destination:Airport) RETURN origin, connected, destination",
  "CREATE (flight:Flight {
     date: connected.date,
     airline: connected.airline,
     number: connected.flightNumber,
     departure: connected.departure,
     arrival: connected.arrival,
     cancelled: connected.cancelled,
     diverted: connected.diverted
   })
   MERGE (origin)<-[:ORIGIN]-(flight)
   MERGE (flight)-[:DESTINATION]->(destination)
   DELETE connected",
  {batchSize: 100})

-----
CREATE CONSTRAINT ON (airline:Airline)
ASSERT airline.name IS UNIQUE

-----

CALL apoc.periodic.iterate(
   'MATCH (flight:Flight) RETURN flight',
   'MERGE (airline:Airline {name:flight.airline})
    MERGE (flight)-[:AIRLINE]->(airline)
    REMOVE flight.airline',
   {batchSize:10000, iterateList:true, parallel:false}
)
