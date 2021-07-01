CALL apoc.do.when

https://community.neo4j.com/t/create-a-graph-with-call-apoc-do-when/9641


안녕하세요! 다음 규칙에 따라 그래프를 생성 할 쿼리를 작성해야합니다.

세 가지 유형의 노드를 만듭니다.
goodParent = true이면 ChildGood으로 노드를 만듭니다.
goodParent = false이면 ChildBad로 노드를 만듭니다.
모든 동물에 대해 노드를 만듭니다.

다음 노드 사이의 관계를 생성합니다.
if animals : bigP-동물 인 경우 "BIG_P"관계
생성 : smallA- "SMALL_A"관계 생성

>
CALL apoc.load.json("fileName")  
YIELD value as v UNWIND v.animals.bigP as p 
 
MERGE (animalP:AnimalP {name:p}) WITH v, animalP

CALL apoc.do.when(v.goodParent=false,  
	'MERGE (childB:ChildBad{name:name}) MERGE (childB)-[:BIG_P]->(animalP)',   
	'MERGE (childG:ChildGood{name:name}) MERGE (childG)-[:BIG_P]->(animalP)',   
	{v: v}) YIELD value  
WITH v, animalP

UNWIND v.animals.smallA as a  
MERGE (animalA:AnimalA {name:a})

WITH v, animalA 

CALL apoc.do.when(v.goodParent=false,  
	'MATCH (childB:ChildBad) 
	MERGE (childB)-[:SMALL_A]->(animalA)',   
	'MATCH (childG:ChildGood) 
	MERGE (childG)-[:SMALL_A]->(animalA)',   
	{v: v}) YIELD value 
RETURN value

>>
처음 apoc.do.when사용할 때는 ChildBad / Good 노드를 병합 할 때 v.name대신 사용해야 합니다 name. 내부 cypher 문에는 외부 네임 스페이스에 대한 액세스 권한이 없으므로 params 맵을 통해 필요한 모든 것을 전달해야합니다.

의 두 번째 사용법은 apoc.do.when매개 변수를 모두 사용하지 않습니다. MATCH (child:ChildBad[name:v.name})대신 해야한다고 생각 합니다.


>
CALL apoc.load.json("fileName")  
YIELD value as v UNWIND v.animals.bigP as p 
 
MERGE (animalP:AnimalP {name:p}) WITH v, animalP

CALL apoc.do.when(v.goodParent=false,  
	'MERGE (childB:ChildBad{name:v.child.name}) MERGE (childB)-[:BIG_P]->(animalP) return childB as child',   
	'MERGE (childG:ChildGood{name:v.child.name}) MERGE (childG)-[:BIG_P]->(animalP) return childG as child',   
	{v: v}) YIELD value  
WITH v, animalP, value.child as child

UNWIND v.animals.smallA as a  
MERGE (animalA:AnimalA {name:a})

WITH v, animalA 
MERGE (child)-[:SMALL_A]->(animalA)
RETURN child, animalA





--------------------------------------------
MATCH (n:A {foo: 'bar'})
WITH collect(n) AS nodes
  CALL apoc.refactor.mergeNodes(nodes, {properties:"override", mergeRels:true}) yield node
  RETURN node



----------------
MATCH (n)
WHERE n.name ='Clint Eastwood'
WITH labels(n) AS lab
MATCH (b {name : 'aa'})
SET b:lab


------
CREATE (:Movie {title: 'A Few Good Men', genre: 'Drama'});
MATCH (n:Movie)
CALL apoc.create.addLabels( id(n), [ n.genre ] ) YIELD node
REMOVE node.genre
RETURN node;


>
create (a {name:'a'}), (b {name:'b'}), (a)-[:aabb]->(b)

>>
[SUCCESS] 'CREATE' affected

--------------------------------------------------------------------
이 쿼리는 경로를 따라 모든 노드 에서 속성 marked을로 설정합니다 true.
MATCH p=(start)-[*]->(finish)
WHERE start.name = 'A' AND finish.name = 'D'
FOREACH (n IN nodes(p) | SET n.marked = true)

----------------------------------------------------------------------
집계 된 결과는 WITH필터링 할 수 있는 절 을 통과해야합니다 .

MATCH (david {name: 'David'})--(otherPerson)-->()
WITH otherPerson, count(*) AS foaf
WHERE foaf > 1
RETURN otherPerson.name

----------------------------------------------------------------------

9. LOAD CSV와 함께 linenumber () 사용
csv 파일의 문제를 디버깅하는 것과 같은 특정 시나리오의 경우 LOAD CSV작동중인 현재 행 번호를 가져 오는 것이 유용 할 수 있습니다 . 이 linenumber()함수는 정확히 또는 컨텍스트 null없이 호출되는 경우이를 제공합니다 LOAD CSV.

LOAD CSV FROM 'file:///artists.csv' AS line
RETURN linenumber() AS number, line

----------------------------------------------------------------------

특정 시나리오의 경우, csv 파일에 문제가 디버깅처럼, 파일의 절대 경로를 얻을하는 것이 유용 할 수 있습니다 LOAD CSV에서 작동합니다. file()기능 또는 것을 정확하게 제공 null하는 경우없이 호출 LOAD CSV컨텍스트.

LOAD CSV FROM 'file:///artists.csv' AS line
RETURN DISTINCT file() AS path

----------------------------------------------------------------------



