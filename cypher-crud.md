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




