Cypher 매뉴얼 v4.2 체험기
Neo4j Cypher 매뉴얼

match
===================================================================
1.예제 생성
CREATE (a:Person {name: 'Oliver Stone'}), (b:Person {name: 'Michael Douglas'}), (c:Person {name: 'Charlie Sheen'}),(d:Person {name: 'Martin Sheen'}), (e:Person {name: 'Rob Reiner'}), (f:Movie {title: 'Wall Street'}), (g:Movie {title: 'The American President'})
CREATE (a) -[:DIRECTED]-> (f), (b) -[:ACTED_IN {role: 'Gordon Gekko'}]-> (f), (b) -[:ACTED_IN {role: 'President Andrew Shepherd'}]-> (g), (c) -[:ACTED_IN {role: 'Bud Fox'}]-> (f), (d) -[:ACTED_IN {role: 'Carl Fox'}]-> (f), (d) -[:ACTED_IN {role: 'A.J. Maclnerney'}]-> (g), (e) -[:DIRECTED]-> (g)

3.4. 여러 관계 유형에서 일치
-------------------------------------------------------------------
여러관계 유형에서 match or 연결
MATCH (wallstreet { title: 'Wall Street' })<-[:ACTED_IN|:DIRECTED]-(person)
RETURN person.name

4.3. 가변 길이 관계,
이해하는데 시간이 오래걸리네
-------------------------------------------------------------------
MATCH (charlie { name: 'Charlie Sheen' })-[:ACTED_IN*1..3]-(movie:Movie)
RETURN movie.title
->
MATCH P=(charlie { name: 'Charlie Sheen' })-[:ACTED_IN*1..3]-(movie:Movie)
RETURN movie.title, length(P)
 length를 넣어면 이해가 됨
---
MATCH P=(charlie { name: 'Charlie Sheen' })-[r:ACTED_IN*]-(person:Person)
RETURN charlie.name, length(P),person.name
---
4.4. 여러 관계 유형이있는 가변 길이 관계
-------------------------------------------------------------------
MATCH (charlie { name: 'Charlie Sheen' })-[:ACTED_IN|DIRECTED*2]-(person:Person)
RETURN person.name
->acted_in 또는 directed 관계중 2홉으로 떨어진 노드추출
   (acted_in, acted_in) or ( acted_in, directed) or (directed, directed) 조합시

4.5. 가변 길이 관계의 관계 변수
-------------------------------------------------------------------
MATCH p =(actor { name: 'Charlie Sheen' })-[:ACTED_IN*2]-(co_actor)
RETURN relationships(p)
-> relationships 사용으로 타입 추출 가능

4.9. 바인딩 된 관계에서 일치
-------------------------------------------------------------------
MATCH (a)-[r]-(b)
WHERE id(r)= 0
RETURN a,b
-> id 사용 지정으로 컨트롤 가능

5.1. 단일 최단 경로
-------------------------------------------------------------------
shortestPath
MATCH P=shortestPath((A:Person{name:'AA'}) -[*]-> (B:Person{name:'BB'})) RETURN P

6.1. ID 별 노드
-------------------------------------------------------------------
MATCH (n)
WHERE id(n)= 0
RETURN n
->id로 지정하여

6.3. ID 별 다중 노드
-------------------------------------------------------------------
MATCH (n)
WHERE id(n) IN [0, 3, 5]
RETURN n
-------------------------------------------------------------------
함수명	기능설명	사용예시
collect()	특정 조건으로 노드를 그룹화하고 그 한 그룹에 속하는 노드의 목록을 보여줌.	MATCH (n:person) RETURN collect(n.sex), n.name
count()	노드의 갯수, (SQL의 count)	MATCH (n:person) return n.sex ,count(n)
exist()	()안의 특정 값이 있는 경우 (SQL의 where is not null)	MATCH (p:Person) WHERE exists(p.firstname) RETURN p
none()	()안의 특정 값이 없는 경우 (SQL의 where is null)	MATCH (p:Person) WHERE none(p.firstname) RETURN p
min(), max(), sum()	()안의 값의 최소값, 최대값, 합계	
length()	노드와 노드 사이의 거리
(관계를 정의할때 *를 적어주어야 함. 그렇지 않으면 length의 값이 모두 1로 나옴(관계정의의 기본 단계값이 1이기 때문에 여러 단계의 관계를 보고 싶을때는 *를 써줌).	MATCH P=(A:Person) -[:Knows*]-> (B:Person) RETURN length(P)
shortestPath()	노드와 노드 사이의 가장 빠른 길	MATCH P=shortestPath((A:Person{name:'AA'}) -[*]-> (B:Person{name:'BB'})) RETURN P


OPTIONAL MATCH
===================================================================
2. 선택적 관계

MATCH (a:Movie { title: 'Wall Street' })
OPTIONAL MATCH (a)-->(x)
RETURN x, x.name
-> 관계가 있으면 반환됩니다. 그렇지 않은 경우 null 그 자리에 반환됩니다.
한줄이 생기는야 아니냐의 차이(vs. match로 하면 no changes, no records)
x	x.name
null	null
---
MATCH (a:Movie { title: 'Wall Street' })
OPTIONAL MATCH (a)-[r:ACTS_IN]->()
RETURN a.title, r
->
a.title	r
"Wall Street"	null

-------------------------------------------------------------------

return
===================================================================
반환 예제 생성
CREATE (a { happy: 'Yes!', name: 'A', age: 55 }) -[:BLOCKS]-> (b { name: 'B' }), (a) -[:KNOWS]->(b)

-------------------------------------------------------------------
노드 반환
MATCH (n { name: 'B' })
RETURN n

3. 반환 관계
MATCH (n { name: 'A' })-[r:KNOWS]->(c)
RETURN r

5. 모든 요소 반환
MATCH p =(a { name: 'A' })-[r]->(b)
RETURN *

7. 열 별칭
MATCH (a { name: 'A' })
RETURN a.age AS SomethingTotallyDifferent

9. 기타 표현
MATCH (a { name: 'A' })
RETURN a.age > 30, "I'm a literal",(a)-->()

10. 독특한 결과
MATCH (a { name: 'A' })-->(b)
RETURN DISTINCT b

with
===================================================================
MATCH (n)
DETACH DELETE n
-> 기존자료 삭제

WITH, 예제생성
CREATE (a:Person {name: 'Anders'}, (b:Person {name: 'Ceaser'}, (c:Person {name: 'Bossman'}, (d:Person {name: 'Georage'}, (e:Person {name: 'David'}
CREATE (a)-[:BLOCKS]->(b), (c)-[:BLOCKS]->(e), (a)-[:KNOWS]->(c), (c)-[:KNOWS]->(d), (b)-[:KNOWS]->(d), (e)-[:KNOWS]->(a)
RETURN *

WITH절을 사용하면 쿼리 부분을 함께 연결하여 하나의 결과를 다음 시작점 또는 기준으로 사용할 수 있습니다.
WITH범위의 변수에 영향을 미친다 는 점에 유의하는 것이 중요합니다 . 
WITH절에 포함되지 않은 변수는 나머지 쿼리로 전달되지 않습니다.

-------------------------------------------------------------------
2. 집계 함수 결과 필터링

MATCH (david { name: 'David' })--(otherPerson)-->()
WITH otherPerson, count(*) AS foaf
WHERE foaf > 1
RETURN otherPerson.name

-------------------------------------------------------------------
3. 수집을 사용하기 전에 결과 정렬

MATCH (n)
WITH n
ORDER BY n.name DESC LIMIT 3
RETURN collect(n.name)
--> collect 목록으로 반환
-------------------------------------------------------------------

MATCH (n)
WITH n
ORDER BY n.name DESC LIMIT 3
RETURN collect(id(n))
-> id 목록으로 반환
-> collect --> 리스트로 , 반대개념 : unwind

-------------------------------------------------------------------
MATCH (n { name: 'Anders' })--(m)
WITH m
ORDER BY m.name DESC LIMIT 1
MATCH (m)--(o)
RETURN o.name
-->
o.name
"Bossman"
"Anders"

unwind
-------------------------------------------------------------------
===================================================================
UNWIND 목록을 일련의 행으로 확장합니다.
UNWIND 를 사용하면 모든 목록을 개별 행으로 다시 변환 할 수 있습니다. 
이 목록은 전달된 매개 변수, 이전에 collect작성된 결과 또는 기타 목록 표현식 일 수 있습니다.

-------------------------------------------------------------------
4. UNWIND목록을 반환하는 표현식과 함께 사용

WITH [1, 2] AS a,[3, 4] AS b
UNWIND (a + b) AS x
RETURN x
-->
x
1
2
3
4
-------------------------------------------------------------------
5. UNWIND목록 목록과 함께 사용

WITH [[1, 2],[3, 4], 5] AS nested
UNWIND nested AS x
UNWIND x AS y
RETURN y
-------------------------------------------------------------------
6. UNWIND빈 목록으로 사용

UNWIND와 함께 빈 목록을 사용하면 행이 미리 존재했는지 여부 또는
다른 값이 프로젝션되는지 여부에 관계없이 행이 생성되지 않습니다

UNWIND [] AS empty
RETURN empty, 'literal_that_is_not_returned'
->
(no changes, no records)
-------------------------------------------------------------------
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
7. UNWIND목록이 아닌 표현식과 함께 사용

UNWIND NULL AS x
RETURN x, 'some_literal'

UNWIND [] AS x
RETURN x, 'some_literal'
-> 위 두개 같은 의미

-------------------------------------------------------------------
MATCH (n { name: 'Anders' })--(m)
WITH m
ORDER BY m.name DESC LIMIT 1
MATCH (m)--(o)
WITH collect(o.name) AS BB
UNWIND BB AS CC
RETURN CC
-> 목록으로 갔다가 개별행으로 갔다가 
-> RETURN을 대신에 WITH로 받아서 재활용??