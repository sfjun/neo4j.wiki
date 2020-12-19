CREATE (john:Person {name: 'John'})
CREATE (joe:Person {name: 'Joe'})
CREATE (steve:Person {name: 'Steve'})
CREATE (sara:Person {name: 'Sara'})
CREATE (maria:Person {name: 'Maria'})
CREATE (john)-[:FRIEND]->(joe)-[:FRIEND]->(steve)
CREATE (john)-[:FRIEND]->(sara)-[:FRIEND]->(maria)

(variable:Label {property})

전체 조회
MATCH (a) RETURN a LIMIT 25
----------------------------------------------------------------
MATCH (john {name: 'John'})-[:FRIEND]->()-[:FRIEND]->(fof)
RETURN john.name, fof.name

(variable:Label {property})
-----------------------------------------------------------------
MATCH (user)-[:FRIEND]->(follower)
RETURN user.name, follower.name

user.name	follower.name
"John"	"Joe"
"Joe"	"Steve"
"John"	"Sara"
"Sara"	"Maria"

MATCH (user)-[:FRIEND]->(follower)
WHERE user.name IN ['Joe', 'John', 'Sara', 'Maria', 'Steve'] AND follower.name =~ 'S.*'
RETURN user.name, follower.name

user.name	follower.name
"Joe"	"Steve"
"John"	"Sara"
------------------------------------------------
CREATE(및 DELETE) : 노드 및 관계를 생성 (및 삭제)합니다.
SET(및 REMOVE) : 속성에 값을 설정하고을 사용하여 노드에 레이블을 추가하고을 SET사용 REMOVE하여 제거합니다.
MERGE: 기존과 일치하거나 새 노드 및 패턴을 만듭니다. 이것은 고유 한 제약 조건과 함께 특히 유용합니다.

-------------------------------------------------------
MATCH (n {name: 'John'})-[:FRIEND]-(friend)
WITH n, count(friend) AS friendsCount
WHERE friendsCount > 3
RETURN n, friendsCount

---------------------------
MATCH (n {name: 'John'})-[:FRIEND]-(friend)
WITH n, count(friend) AS friendsCount
SET n.friendsCount = friendsCount
RETURN n.friendsCount

--------------------------------------------------
쿼리의 모든 부분이 끝나면 마지막 RETURN절이 나옵니다 . 
RETURN쿼리 부분의 일부가 아닙니다. 
쿼리 끝에 마침표 기호입니다. 
이 RETURN절에는 함께 제공되는 세 개의 하위 절이 있습니다. 
SKIP/ LIMIT및 ORDER BY.

---------------------------------------------------------
동형, 노드동형, 관계동형

MATCH p=()-[*5]-()
RETURN nodes(p)

-----------------------------------------------------------
친구의 친구 찾기
MATCH (user:User { name: 'Adam' })-[r1:FRIEND]-()-[r2:FRIEND]-(friend_of_a_friend)
RETURN friend_of_a_friend.name AS fofName

------------------------------------------------------------
같은식
MATCH (user:User { name: 'Adam' })-[r1:FRIEND]-(friend),(friend)-[r2:FRIEND]-(friend_of_a_friend)
RETURN friend_of_a_friend.name AS fofName
------------------------------------------------------------
CREATE (a:A {name: 'Alice', eyes: 'brown', age: 38})
CREATE (b:B {name: 'Bob', eyes: 'blue', age: 25})
CREATE (c:C {name: 'Charlie', eyes: 'green', age: 53})
CREATE (d:D {name: 'Daniel', eyes: 'brown'})
CREATE (e:E {array: ['one', 'two', 'three'], name: 'Eskil', eyes: 'blue', age: 41})
CREATE (a)-[:KNOWS]->(c)-[:KNOWS]->(d)
CREATE (a)-[:KNOWS]->(b)
CREATE (b)-[:KNOWS]->(d)
CREATE (b)-[:MARRIED]->(e)

한 트랜젼션으로 처리 해야 

-----------------------------------------

-delete single node
MATCH (n:A) 
DELETE n

-delete all nodes and relationships
MATCH (n)
DETACH DELETE n

-delete a node with all its relationships
MATCH (n:A)
DETACH DELETE n

-delete relationships only
MATCH ()-[r1:KNOWS]->()
DELETE r1

ID로 노드제거
MATCH (n) WHERE ID(n) = 14 DELETE n
----------------------------------------------

MATCH (n)
RETURN
CASE n.eyes
WHEN 'blue'
THEN 1
WHEN 'brown'
THEN 2
ELSE 3 END AS result
---------------------------------------

MATCH (n)
RETURN
CASE
WHEN n.eyes = 'blue'
THEN 1
WHEN n.age < 40
THEN 2
ELSE 3 END AS result

----------------------------

MATCH (n)
RETURN n.name,
CASE n.age
WHEN n.age IS NULL THEN -1
ELSE n.age - 10 END AS age_10_years_ago

n.name	age_10_years_ago
"Alice"	28
"Charlie"	43
"Eskil"	31
"Bob"	15
"Daniel"	null
-->n.age(integer)와 n.age IS NULL(boolean) type 차이로 "null" 출력

MATCH (n)
RETURN n.name,
CASE
WHEN n.age IS NULL THEN -1
ELSE n.age - 10 END AS age_10_years_ago

n.name	age_10_years_ago
"Alice"	28
"Charlie"	43
"Eskil"	31
"Bob"	15 
"Daniel"	-1
-->n.age IS NULL(True)면 -1을 출력
-----------------------------------------------


==============================================================

MATCH (aa { name: 'Alice' })--(otherPerson)-->()
WITH otherPerson, count(*) AS foaf
WHERE foaf > 0
RETURN otherPerson.name
---------------------------------------------------------------
MATCH (n)
WITH n
ORDER BY n.name DESC LIMIT 3
RETURN collect(n.name)
---------------------------------------------------------
MATCH (n { name: 'Alice' })--(m)
WITH m
ORDER BY m.name DESC LIMIT 1
MATCH (m)--(o)
RETURN o.name
------------------------------------------------------------
MATCH (n { name: 'Alice' })--(m)
WITH m
ORDER BY m.name DESC LIMIT 1
MATCH (m)-->(o)
RETURN o.name
--------------------------------------------------------------
매개변수 설정

[java 스크립트]
{
  "name" : "Johan"
}

[Neo4j 브라우저에서 실행]
MATCH (n:Person)
WHERE n.name = $name
RETURN n

------------------------------------------------
연산자
DISTINCT  
CREATE (a:Person { name: 'Anne', eyeColor: 'blue' }),(b:Person { name: 'Bill', eyeColor: 'brown' }),(c:Person { name: 'Carol', eyeColor: 'blue' })
WITH [a, b, c] AS ps
UNWIND ps AS p
RETURN DISTINCT p.eyeColor

CREATE (a:Person { name: 'Jane', livesIn: 'London' }),(b:Person { name: 'Tom', livesIn: 'Copenhagen' })
WITH a, b
MATCH (p:Person)
RETURN p.name
-----------------------------------------------------------
동적생성 연산법

CREATE (a:Restaurant { name: 'Hungry Jo', rating_hygiene: 10, rating_food: 7 }),(b:Restaurant { name: 'Buttercup Tea Rooms', rating_hygiene: 5, rating_food: 6 }),(c1:Category { name: 'hygiene' }),(c2:Category { name: 'food' })
WITH a, b, c1, c2
MATCH (restaurant:Restaurant),(category:Category)
WHERE restaurant["rating_" + category.name]> 6
RETURN DISTINCT restaurant.name

--------------------------------------------------------------
dual node 생성
CREATE (a:Swedish, Persion { belt: 'white', name: 'Andy', age: 36 })
실패
------------------------------------------------------------------------
