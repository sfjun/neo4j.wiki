Cypher 매뉴얼 v4.2 체험기
Neo4j Cypher 매뉴얼

MATCH
=====
1.예제 생성
CREATE (a:Person {name: 'Oliver Stone'}), (b:Person {name: 'Michael Douglas'}), (c:Person {name: 'Charlie Sheen'}),(d:Person {name: 'Martin Sheen'}), (e:Person {name: 'Rob Reiner'}), (f:Movie {title: 'Wall Street'}), (g:Movie {title: 'The American President'})
CREATE (a) -[:DIRECTED]-> (f), (b) -[:ACTED_IN {role: 'Gordon Gekko'}]-> (f), (b) -[:ACTED_IN {role: 'President Andrew Shepherd'}]-> (g), (c) -[:ACTED_IN {role: 'Bud Fox'}]-> (f), (d) -[:ACTED_IN {role: 'Carl Fox'}]-> (f), (d) -[:ACTED_IN {role: 'A.J. Maclnerney'}]-> (g), (e) -[:DIRECTED]-> (g)

3.4. 여러 관계 유형에서 일치
-----
여러관계 유형에서 match or 연결
MATCH (wallstreet { title: 'Wall Street' })<-[:ACTED_IN|:DIRECTED]-(person)
RETURN person.name

4.3. 가변 길이 관계,
이해하는데 시간이 오래걸리네
-----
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
-----
MATCH (charlie { name: 'Charlie Sheen' })-[:ACTED_IN|DIRECTED*2]-(person:Person)
RETURN person.name
->acted_in 또는 directed 관계중 2홉으로 떨어진 노드추출
   (acted_in, acted_in) or ( acted_in, directed) or (directed, directed) 조합시

4.5. 가변 길이 관계의 관계 변수
-----
MATCH p =(actor { name: 'Charlie Sheen' })-[:ACTED_IN*2]-(co_actor)
RETURN relationships(p)
-> relationships 사용으로 타입 추출 가능

4.9. 바인딩 된 관계에서 일치
-----
MATCH (a)-[r]-(b)
WHERE id(r)= 0
RETURN a,b
-> id 사용 지정으로 컨트롤 가능

5.1. 단일 최단 경로
-----
shortestPath
MATCH P=shortestPath((A:Person{name:'AA'}) -[*]-> (B:Person{name:'BB'})) RETURN P

6.1. ID 별 노드
-----
MATCH (n)
WHERE id(n)= 0
RETURN n
->id로 지정하여

6.3. ID 별 다중 노드
-----
MATCH (n)
WHERE id(n) IN [0, 3, 5]
RETURN n

-----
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
=====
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

-----

RETURN 
=======
반환 예제 생성
CREATE (a { happy: 'Yes!', name: 'A', age: 55 }) -[:BLOCKS]-> (b { name: 'B' }), (a) -[:KNOWS]->(b)

-----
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

WITH
=====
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

-----
2. 집계 함수 결과 필터링

MATCH (david { name: 'David' })--(otherPerson)-->()
WITH otherPerson, count(*) AS foaf
WHERE foaf > 1
RETURN otherPerson.name

-----
3. 수집을 사용하기 전에 결과 정렬

MATCH (n)
WITH n
ORDER BY n.name DESC LIMIT 3
RETURN collect(n.name)
-> collect 목록으로 반환
-----

MATCH (n)
WITH n
ORDER BY n.name DESC LIMIT 3
RETURN collect(id(n))
-> id 목록으로 반환
-> collect --> 리스트로 , 반대개념 : unwind

-----
MATCH (n { name: 'Anders' })--(m)
WITH m
ORDER BY m.name DESC LIMIT 1
MATCH (m)--(o)
RETURN o.name
-->
o.name
"Bossman"
"Anders"

UNWIND
=====
UNWIND 목록을 일련의 행으로 확장합니다.
UNWIND 를 사용하면 모든 목록을 개별 행으로 다시 변환 할 수 있습니다. 
이 목록은 전달된 매개 변수, 이전에 collect작성된 결과 또는 기타 목록 표현식 일 수 있습니다.

-----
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
-----
5. UNWIND목록 목록과 함께 사용

WITH [[1, 2],[3, 4], 5] AS nested
UNWIND nested AS x
UNWIND x AS y
RETURN y
-----
6. UNWIND빈 목록으로 사용

UNWIND와 함께 빈 목록을 사용하면 행이 미리 존재했는지 여부 또는
다른 값이 프로젝션되는지 여부에 관계없이 행이 생성되지 않습니다

UNWIND [] AS empty
RETURN empty, 'literal_that_is_not_returned'
->
(no changes, no records)
-----
UNWIND빈 목록에서 실수로 사용 하는 것을 방지하기 위해 빈 목록 CASE을 다음으로 대체하는 데 사용할 수 있습니다 
WITH [] AS list
UNWIND
   CASE
      WHEN list = []
         THEN [null]
      ELSE list
   END AS emptylist
RETURN emptylist

-----
7. UNWIND목록이 아닌 표현식과 함께 사용

UNWIND NULL AS x
RETURN x, 'some_literal'

UNWIND [] AS x
RETURN x, 'some_literal'
-> 위 두개 같은 의미

-----
MATCH (n { name: 'Anders' })--(m)
WITH m
ORDER BY m.name DESC LIMIT 1
MATCH (m)--(o)
WITH collect(o.name) AS BB
UNWIND BB AS CC
RETURN CC
-> 목록으로 갔다가 개별행으로 갔다가 
-> RETURN을 대신에 WITH로 받아서 재활용??

WHERE
=====
예제생성
CREATE (a:Swedish:Person { belt: 'white', name: 'Andy', age: 36 })-[:HAS_DOG { since: 2016 }]->(b:Dog { name: 'Andy' }), (a)-[:KNOWS { since: 1999 }]->(c:Person { email: 'peter_n@example.com', name: 'Peter', age: 35 })-[d:HAS_DOG { since: 2010 }]->(e:Dog { name: 'Fido' })-[:HAS_TOY]->(f:Toy { name: 'Banana' }), (c)-[g:HAS_DOG { since: 2018 }]->(h:Dog { name: 'Ozzy' }),(a)-[:KNOWS { since: 2012 }]->(i:Person { address: 'Sweden/Malmo', name: 'Timothy', age: 25 }) 
->이중라벨은 붙여서 표기해야 한참 찾았네
-----
2.1. 부울 연산
MATCH (n:Person)
WHERE n.name = 'Peter' XOR (n.age < 30 AND n.name = 'Timothy') OR NOT (n.name = 'Timothy' OR n.name = 'Peter')
RETURN n.name, n.age
-> XOR, OR NOT 헤갈리지만

-----
2.2. 노드 레이블에서 필터링
MATCH (n)
WHERE n:Swedish
RETURN n.name, n.age
-> where 절에 n:Swedish =을 사용하는게 아니고...특이하네
n.name	n.age
"Andy"	36
-----
2.4. 관계 속성에 대한 필터링
MATCH (n:Person)-[k:KNOWS]->(f)
WHERE k.since < 2000
RETURN f.name, f.age, f.email
->
f.name	f.age	f.email
"Peter"	35	"peter_n@example.com"

-----
2.5. 동적으로 계산 된 노드 속성에 대한 필터링
WITH 'AGE' AS propname
MATCH (n:Person)
WHERE n[toLower(propname)]< 30
RETURN n.name, n.age
->
n.name	n.age
"Timothy"	25
->변수($~~)와는 다른 with로 동적 노드 속성 지정

-----
2.6. 속성 유무 확인
MATCH (n:Person)
WHERE EXISTS (n.belt)
RETURN n.name, n.belt
->
n.name	n.belt
"Andy"	"white"
exists 없으면 (no changes, no records)

-----
3.1. 다음을 사용하여 접두사 문자열 검색STARTS WITH
MATCH (n:Person)
WHERE n.name STARTS WITH 'Pet'
RETURN n.name, n.age
---
3.2. 다음을 사용하여 접미사 문자열 검색ENDS WITH
MATCH (n:Person)
WHERE n.name ENDS WITH 'ter'
RETURN n.name, n.age
---
3.3. 다음을 사용하여 하위 문자열 검색CONTAINS
MATCH (n:Person)
WHERE n.name CONTAINS 'ete'
RETURN n.name, n.age

-----

4.1. 정규식을 사용한 일치
MATCH (n:Person)
WHERE n.name =~ 'Tim.*'
RETURN n.name, n.age
->.이 중요
n.name	n.age
"Timothy"	25
---
MATCH (n:Person)
WHERE n.email =~ '.*\\.com'
RETURN n.name, n.age, n.email
->왜 2개 이스케이프를 사용하는지?? .을 위한 한개만 있으면 되는거 아닌가?

-----
4.3. 대소 문자를 구분하지 않는 정규식
MATCH (n:Person)
WHERE n.name =~ '(?i)AND.*'
RETURN n.name, n.age
정규식 앞에를 추가 (?i)하면 전체식이 대소 문자를 구분하지 않습니다.

-----
5.1. 패턴 필터링
MATCH (timothy:Person { name: 'Timothy' }),(other:Person)
WHERE other.name IN ['Andy', 'Peter'] AND (timothy)<--(other)
RETURN other.name, other.age
->match에 한해서
other.name	other.age
"Andy"	36

-----
5.2. 다음을 사용하여 패턴 필터링NOT
MATCH (person:Person),(peter:Person { name: 'Peter' })
WHERE NOT (person)-->(peter)
RETURN person.name, person.age
-> match 에서 대상 지정됨
person.name	person.age
"Peter"	35
"Timothy"	25

-----
5.3. 속성이있는 패턴 필터링
MATCH (n:Person)
WHERE (n)-[:KNOWS]-({ name: 'Timothy' })
RETURN n.name, n.age
->
n.name	n.age
"Andy"	36

-----
5.4. 관계 유형 필터링
MATCH (n:Person)-[r]->()
WHERE n.name='Andy' AND type(r)=~ 'K.*'
RETURN type(r), r.since
-> 관계레이블을 찾는 함수는 type
type(r)	r.since
"KNOWS"	1999
"KNOWS"	2012

-----
6.1. 단순 존재 하위 쿼리
MATCH (person:Person)
WHERE EXISTS {
  MATCH (person)-[:HAS_DOG]->(:Dog)
}
RETURN person.name as name
->
name
"Andy"
"Peter"

-----
6.3. 존재하는 하위 쿼리 중첩
MATCH (person:Person)
WHERE EXISTS {
  MATCH (person)-[:HAS_DOG]->(dog:Dog)
  WHERE EXISTS {
    MATCH (dog)-[:HAS_TOY]->(toy:Toy)
    WHERE toy.name = 'Banana'
  }
}
RETURN person.name as name
->그림처럼 그냥 쭉 써면 쿼리가 되네

-----
7.1. IN운영자
MATCH (a:Person)
WHERE a.name IN ['Peter', 'Timothy']
RETURN a.name, a.age

-----
8.2. true속성이 누락 된 경우 기본값
MATCH (n:Person)
WHERE n.belt = 'white' OR n.belt IS NULL RETURN n.name, n.age, n.belt
ORDER BY n.name
->belt 속성이 없는경우 NULL 사용, 

-----
8.3. 필터링null
MATCH (person:Person)
WHERE person.name = 'Peter' AND person.belt IS NULL RETURN person.name, person.age, person.belt
->
person.name	person.age	person.belt
"Peter"	35	null

-----
9.1. 간단한 범위
MATCH (a:Person)
WHERE a.name >= 'Peter'
RETURN a.name, a.age
->알파벳으로 비교
a.name	a.age
"Peter"	35
"Timothy"	25
-> 부등호를 바꾸면(<) Andy만 나옴

-----
9.2. 복합 범위
MATCH (a:Person)
WHERE a.name > 'Andy' AND a.name < 'Timothy'
RETURN a.name, a.age
->
a.name	a.age
"Peter"	35