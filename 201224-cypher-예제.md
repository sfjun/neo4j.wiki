
파일 생성
--> file:/// C:\neo\neo4jDatabases\database-xxx\installation-4.1.0\import
people.csv :
id,name
1,Charlie Sheen
2,Michael Douglas
3,Martin Sheen
4,Morgan Freeman

movies.csv , 영화 목록 :
id,title,country,year
1,Wall Street,USA,1987
2,The American President,USA,1995
3,The Shawshank Redemption,USA,1994

roles.csv , 각 영화에서 이러한 인물 중 일부가 맡은 역할 목록 :
personId,movieId,role
1,1,Bud Fox
3,1,Carl Fox
2,1,Gordon Gekko
3,2,A.J. MacInerney
2,2,President Andrew Shepherd
4,3,Ellis Boyd 'Red' Redding

------------------------------------------------

파일 로딩
LOAD CSV WITH HEADERS FROM "file:///persons.csv" AS csvLine
CREATE (p:Person {id: toInteger(csvLine.id), name: csvLine.name})

LOAD CSV WITH HEADERS FROM "file:///movies.csv" AS csvLine
MERGE (country:Country {name: csvLine.country})
CREATE (movie:Movie {id: toInteger(csvLine.id), title: csvLine.title, year:toInteger(csvLine.year)})
CREATE (movie)-[:MADE_IN]->(country)

USING PERIODIC COMMIT 500
LOAD CSV WITH HEADERS FROM "file:///roles.csv" AS csvLine
MATCH (person:Person {id: toInteger(csvLine.personId)}),(movie:Movie {id: toInteger(csvLine.movieId)})
CREATE (person)-[:PLAYED {role: csvLine.role}]->(movie)
-->id를 match로 찾고 관계를 형성


------------------------------------------------------------------------------------------------
CREATE (a:Person {name: 'Oliver Stone'})
CREATE (b:Person {name: 'Michael Douglas'})
CREATE (c:Person {name: 'Charlie Sheen'})
CREATE (d:Person {name: 'Martin Sheen'})
CREATE (e:Person {name: 'Rob Reiner'})
CREATE (f:Movie {title: 'Wall Street'})
CREATE (g:Movie {title: 'The American President'})
CREATE (a) -[:DIRECTED]-> (f)
CREATE (b) -[:ACTED_IN {role: 'Gordon Gekko'}]-> (f)
CREATE (b) -[:ACTED_IN {role: 'President Andrew Shepherd'}]-> (g)
CREATE (c) -[:ACTED_IN {role: 'Bud Fox'}]-> (f)
CREATE (d) -[:ACTED_IN {role: 'Carl Fox'}]-> (f)
CREATE (d) -[:ACTED_IN {role: 'A.J. Maclnerney'}]-> (g)
CREATE (e) -[:DIRECTED]-> (g)

-------------------------------------------------------------------
relation 구조
"start": {
"end": {
"segments": [ {
  "start": {
  "relationship": {
  "end": {
"length": 1.0

-----------------------------------------------------
여러관계 유형에서 match
MATCH (wallstreet { title: 'Wall Street' })<-[:ACTED_IN|:DIRECTED]-(person)
RETURN person.name
------------------------------------------------------
???
MATCH (charlie { name: 'Charlie Sheen' })-[:ACTED_IN*1..3]-(movie:Movie)
RETURN movie.title
-->
MATCH P=(charlie { name: 'Charlie Sheen' })-[:ACTED_IN*1..3]-(movie:Movie)
RETURN movie.title, length(P)
 length를 넣어면 이해가 됨

-----------------------------
length
MATCH P=(charlie { name: 'Charlie Sheen' })-[r:ACTED_IN*]-(person:Person)
RETURN charlie.name, length(P),person.name

shortestPath
MATCH P=shortestPath((A:Person{name:'AA'}) -[*]-> (B:Person{name:'BB'})) RETURN P

--------------------------------------
함수명	기능설명	사용예시
collect()	특정 조건으로 노드를 그룹화하고 그 한 그룹에 속하는 노드의 목록을 보여줌.	MATCH (n:person) RETURN collect(n.sex), n.name
count()	노드의 갯수, (SQL의 count)	MATCH (n:person) return n.sex ,count(n)
exist()	()안의 특정 값이 있는 경우 (SQL의 where is not null)	MATCH (p:Person) WHERE exists(p.firstname) RETURN p
none()	()안의 특정 값이 없는 경우 (SQL의 where is null)	MATCH (p:Person) WHERE none(p.firstname) RETURN p
min(), max(), sum()	()안의 값의 최소값, 최대값, 합계	
length()	노드와 노드 사이의 거리
(관계를 정의할때 *를 적어주어야 함. 그렇지 않으면 length의 값이 모두 1로 나옴(관계정의의 기본 단계값이 1이기 때문에 여러 단계의 관계를 보고 싶을때는 *를 써줌).	MATCH P=(A:Person) -[:Knows*]-> (B:Person) RETURN length(P)
shortestPath()	노드와 노드 사이의 가장 빠른 길	MATCH P=shortestPath((A:Person{name:'AA'}) -[*]-> (B:Person{name:'BB'})) RETURN P

---------------------------------------------------
ACTED_IN 또는 DIRECTED 인 관계가 2 hops인 것들
 
MATCH P=(charlie { name: 'Charlie Sheen' })-[:ACTED_IN|DIRECTED*2]-(person:Person)
RETURN person.name, length(P), relationships(P) AS r
--> 타입을 볼려면 relationships(P) AS r로
-------------------------------------------------------------------
MATCH (charlie:Person { name: 'Charlie Sheen' }),(martin:Person { name: 'Martin Sheen' })
CREATE (charlie)-[:X { blocked: FALSE }]->(:UNBLOCKED)<-[:X { blocked: FALSE }]-(martin)
CREATE (charlie)-[:X { blocked: TRUE }]->(:BLOCKED)<-[:X { blocked: FALSE }]-(martin)

-----------------------------------------------------------------------

MATCH p =(charlie:Person)-[* { blocked:false }]-(martin:Person)
WHERE charlie.name = 'Charlie Sheen' AND martin.name = 'Martin Sheen'
RETURN p

-------------------------------------
relationships의 id 지정하여 match
MATCH (a)-[r]-(b)
WHERE id(r)= 0
RETURN a,b

----------------------------------------------------
최단경로
MATCH (martin:Person { name: 'Martin Sheen' }),(oliver:Person { name: 'Oliver Stone' }), p = shortestPath((martin)-[*..15]-(oliver))
RETURN p

--------------------------
최단경로 모두매치
MATCH (martin:Person { name: 'Martin Sheen' }),(michael:Person { name: 'Michael Douglas' }), p = allShortestPaths((martin)-[*]-(michael))
RETURN p

---------------------------
id로 매치
MATCH ()-[r]->()
WHERE id(r)= 0
RETURN r

다중노느 id로 매치
MATCH (n)
WHERE id(n) IN [0, 3, 5]
RETURN n

=================================
MATCH (n)-[r]-()
WHERE id(n) IN [19,20]
DETACH DELETE n

------------------------------------------
MATCH (a:Movie { title: 'Wall Street' })
OPTIONAL MATCH (a)-->(x)
RETURN x
--> null return
-------------------------------------------------

MATCH (a:Movie { title: 'Wall Street' })
OPTIONAL MATCH (a)-->(x)
RETURN x, x.name
-->
x	x.name
null	null

-----------------------------------------------

MATCH (a:Movie { title: 'Wall Street' })
OPTIONAL MATCH (a)-[r:ACTS_IN]->()
RETURN a.title, r
-->
	a.title	r
"Wall Street"	null

-----------------------------------------------
노드 반환
MATCH (n { name: 'B' })
RETURN n

관계 반환
MATCH (n { name: 'A' })-[r:KNOWS]->(c)
RETURN r

전체반환
MATCH p =(a { name: 'A' })-[r]->(b)
RETURN *

별칭
MATCH (a { name: 'A' })
RETURN a.age AS SomethingTotallyDifferent

---------------------------------------------------------------
MATCH (n)
DETACH DELETE n
-----------------------------------

CREATE (a:Person {name: 'Anders'}, (b:Person {name: 'Ceaser'}, (c:Person {name: 'Bossman'}, (d:Person {name: 'Georage'}, (e:Person {name: 'David'}
CREATE (a)-[:BLOCKS]->(b), (c)-[:BLOCKS]->(e), (a)-[:KNOWS]->(c), (c)-[:KNOWS]->(d), (b)-[:KNOWS]->(d), (e)-[:KNOWS]->(a)
RETURN *
============================
WITH절을 사용하면 쿼리 부분을 함께 연결하여 하나의 결과를 다음 시작점 또는 기준으로 사용할 수 있습니다.
WITH범위의 변수에 영향을 미친다 는 점에 유의하는 것이 중요합니다 . 
WITH절에 포함되지 않은 변수는 나머지 쿼리로 전달되지 않습니다.

MATCH (david { name: 'David' })--(otherPerson)-->()
WITH otherPerson, count(*) AS foaf
WHERE foaf > 1
RETURN otherPerson.name

--------------------------------------

MATCH (n)
WITH n
ORDER BY n.name DESC LIMIT 3
RETURN collect(n.name)
--> collect 목록으로 반환
-------------------------------------------------

MATCH (n)
WITH n
ORDER BY n.name DESC LIMIT 3
RETURN collect(id(n))
--> id 목록으로 반환
-------------------------------------
MATCH (n { name: 'Anders' })--(m)
WITH m
ORDER BY m.name DESC LIMIT 1
MATCH (m)--(o)
RETURN o.name
-->
o.name
"Bossman"
"Anders"

====================================
UNWIND 목록을 일련의 행으로 확장합니다.
UNWIND 를 사용하면 모든 목록을 개별 행으로 다시 변환 할 수 있습니다. 
이 목록은 전달 된 매개 변수, 이전에 collect작성된 결과 또는 기타 목록 표현식 일 수 있습니다.


---------------------------------------------
MATCH (n { name: 'Anders' })--(m)
WITH m
ORDER BY m.name DESC LIMIT 1
MATCH (m)--(o)
WITH collect(o.name) AS BB
UNWIND BB AS CC
RETURN CC
--> 목록으로 갔다가 개별행으로 갔다가 
--> RETURND을 대신에 WITH로 받아서 재활용??
--------------------------------------------------------

WITH [1, 2] AS a,[3, 4] AS b
UNWIND (a + b) AS x
RETURN x
-->
x
1
2
3
4
----------------------------
WITH [[1, 2],[3, 4], 5] AS nested
UNWIND nested AS x
UNWIND x AS y
RETURN y
-------------------------------------
UNWIND와 함께 빈 목록을 사용하면 행이 미리 존재했는지 여부 또는
다른 값이 프로젝션되는지 여부에 관계없이 행이 생성되지 않습니다

UNWIND [] AS empty
RETURN empty, 'literal_that_is_not_returned'
-->
(no changes, no records)
---------------------------------------------
UNWIND빈 목록에서 실수로 사용 하는 것을 방지하기 위해 빈 목록 CASE을 다음으로 대체하는 데 사용할 수 있습니다 
WITH [] AS list
UNWIND
   CASE
      WHEN list = []
         THEN [null]
      ELSE list
   END AS emptylist
RETURN emptylist

-----------------------------------------------

UNWIND NULL AS x
RETURN x, 'some_literal'

UNWIND [] AS x
RETURN x, 'some_literal'
--> 위 두개 같은 의미
