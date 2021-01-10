Neo4j Cypher 매뉴얼 v4.2-syntax
참조사이트)https://neo4j.com/docs/cypher-manual/current/syntax/
=====
예제생성
CREATE (a:A {name: 'Alice', eyes: 'brown', age: 38})-[:KNOWS]-> (c:C {name: 'Charlie', eyes: 'green', age: 53})-[:KNOWS]->(d:D {name: 'Daniel', eyes: 'brown' }), (a)-[:KNOWS]->(b:B {name: 'Bob', eyes: 'blue', age: 25})-[:KNOWS]->(d),(b)-[:MARRIED]->(e:E {array: ['one', 'two', 'three'], name: 'Eskil', eyes: 'blue', age: 41})

-----
1. 일반적인 표현
3.1. 간단한 CASE형식 : 표현식을 여러 값과 비교
MATCH (n)
RETURN
CASE n.eyes
WHEN 'blue'
THEN 1
WHEN 'brown'
THEN 2
ELSE 3 END AS result
->
result
2
3
2
1
1

-----
3.2. 일반 CASE형식 : 여러 조건을 표현할 수 있음
MATCH (n)
RETURN
CASE
WHEN n.eyes = 'blue'
THEN 1
WHEN n.age < 40
THEN 2
ELSE 3 END AS result
->
result
2
3
3
1
1
-----
3.3. 단순 CASE양식 과 일반 양식 을 사용할시기 구별
MATCH (n)
RETURN n.name,
CASE n.age
WHEN n.age IS NULL THEN -1
ELSE n.age - 10 END AS age_10_years_ago
->n.age(integer)와 n.age IS NULL(boolean) 간 비교로 else 처리  
n.name	age_10_years_ago
"Alice"	28
"Charlie"	43
"Daniel"	null
"Bob"	15
"Eskil"	31

-----
MATCH (n)
RETURN n.name,
CASE
WHEN n.age IS NULL THEN -1
ELSE n.age - 10 END AS age_10_years_ago
-> -1처리
n.name	age_10_years_ago
"Alice"	28
"Charlie"	43
"Daniel"	-1
"Bob"	15
"Eskil"	31

VARIABLES
=====


cli shell 접속
=====
powershell 관리자로 접속
PS C:\neo\neo4jDatabases\database-16496f68-8979-4526-b858-1562a6fcd3e4\installation-4.1.0> bin/cypher-shell
username: neo4j
password: *****(gd00!)
Connected to Neo4j 4.1.0 at neo4j://localhost:7687 as user neo4j.
Type :help for a list of available commands or :exit to exit the shell.
Note that Cypher queries must end with a semicolon.

---
neo4j> MATCH (n) RETURN n;
->
neo4j@neo4j> MATCH (n) RETURN n;
+-----------------------------------------------------------------------------+
| n                                                                           |
+-----------------------------------------------------------------------------+
| (:A {name: "Alice", eyes: "brown", age: 38})                                |
| (:C {name: "Charlie", eyes: "green", age: 53})                              |
| ()                                                                          |
| (:D {name: "Daniel", eyes: "brown"})                                        |
| (:B {name: "Bob", eyes: "blue", age: 25})                                   |
| (:E {name: "Eskil", array: ["one", "two", "three"], eyes: "blue", age: 41}) |

PARAMETER 
=====
지정하는법(shell 에서 말구 browser에서 직접)
:param name => 'Alice'
->
{
  "name": "Alice"
}
---
조회
:params
->
{
  "name": "Alice"
}
삭제: 명령어를 못찾아 browser 종료하면 사라짐

------
2. 문자열 리터럴
매개변수 설정
:param name => "Bob"
->
{
  "name": "Bob"
}
매개변수 확인
:params
->
{
  "name": "Bob"
}

---
Label을 빼고 해야됨

MATCH (n)
WHERE n.name = $name
RETURN n
---
MATCH (n { name: $name })
RETURN n
->사용불가 3가지
속성키; MATCH (n) WHERE n.$param = 'something' , 관계유형, 라벨

-----
3. 정규식
매개변수 설정
:param regex => ".*h.*"
->
{
  "regex": ".*h.*"
}
---
MATCH (n)
WHERE n.name =~ $regex
RETURN n.name
->
n.name
"Charlie"

-----
4. 대소 문자 구분 문자열 패턴 매칭
:param name => "Es"
->오버라이팅 된다.
{
  "name": "Es"
}

---
MATCH (n)
WHERE n.name STARTS WITH $name
RETURN n.name
->
n.name
"Eskil"

-----
5. 속성을 사용하여 노드 만들기

->리스트로 매개변수
:param  stringList => ["Alice", "Charlie", "Daniel"]

->사전을 매개변수 "=>"가 없고 param이 아니고 params로
:params {nodes: [{name: "John", age: 18}, {name: "Phill", age: 23}]}

UNWIND {nodes} as node
MERGE (A:User {name: node.name, age: node.age})
RETURN A
->good
https://stackoverflow.com/questions/42397773/neo4j-what-is-the-syntax-to-set-cypher-query-parameters-in-the-browser-interfac

-----
:params { props: { name: "Andy", position: "Developer" }}

CREATE ($props)

-----
6. 속성을 사용하여 여러 노드 만들기
매개변수 생성
:params { props: [ { awesome: true, name: "Andy", position: "Developer" }, { children: 3, name: "Michael", position: "Developer" } ] }

UNWIND $props AS properties
CREATE (n:Person)
SET n = properties
RETURN n

-----
7. 노드의 모든 속성 설정
:params { props: { name: "Andy", position: "Developer" } }

MATCH (n:Person)
WHERE n.name='Michaela'
SET n = $props
->WHERE n.name='Michaela' 의미가 없음, n.name='Michael' 변경해서 실행하면
Andy로 다변경됨

-----
8. SKIP그리고LIMIT
매개변수 생성
:params { s: 1, l: 1 }

MATCH (n:Person)
RETURN n.name
SKIP toInteger($s)
LIMIT toInteger($l)

->
n.name
"Andy"

-----
9. 노드 ID
:params { "id" : 15 }

MATCH (n)
WHERE id(n)= toInteger($id)
RETURN n.name
->
n.name
"Eskil"

-----
10. 다중 노드 ID
:params { "ids" : [ 12, 13, 14 ] }

MATCH (n)
WHERE id(n) IN $ids
RETURN n.name

->
n.name
"Andy"
"Daniel"
"Bob"

-----
11. 호출 절차
:param { "indexname" : "My index" }
{
  "indexname": "My index"
}
->s를 빼도 되네

OPERATORS
=====
2.1. DISTINCT연산자 사용
CREATE (a:Person { name: 'Anne', eyeColor: 'blue' }),(b:Person { name: 'Bill', eyeColor: 'brown' }),(c:Person { name: 'Carol', eyeColor: 'blue' })
WITH [a, b, c] AS ps
UNWIND ps AS p
RETURN DISTINCT p.eyeColor
->
p.eyeColor
"blue"
"brown"

-----
3.2. []연산자를 사용하여 동적으로 계산 된 속성 키 필터링
CREATE (a:Restaurant { name: 'Hungry Jo', rating_hygiene: 10, rating_food: 7 }),(b:Restaurant { name: 'Buttercup Tea Rooms', rating_hygiene: 5, rating_food: 6 }),(c1:Category { name: 'hygiene' }),(c2:Category { name: 'food' })
WITH a, b, c1, c2
MATCH (restaurant:Restaurant),(category:Category)
WHERE restaurant["rating_" + category.name]> 6
RETURN DISTINCT restaurant.name
->
restaurant.name
"Hungry Jo"

-----
3.3. =연산자를 사용하여 노드 또는 관계의 모든 속성 바꾸기
CREATE (a:Person { name: 'Jane', age: 20 })
WITH a
MATCH (p:Person { name: 'Jane' })
SET p = { name: 'Ellen', livesIn: 'London' }
RETURN p.name, p.age, p.livesIn
->완전교체
p.name	p.age	p.livesIn
"Ellen"	null	"London"

-----
3.4. +=연산자를 사용하여 노드 또는 관계의 특정 속성 변경
CREATE (a:Person { name: 'Jane', age: 20 })
WITH a
MATCH (p:Person { name: 'Jane' })
SET p += { name: 'Ellen', livesIn: 'London' }
RETURN p.name, p.age, p.livesIn

-----
6.1. 부울 연산자를 사용하여 숫자 필터링
WITH [2, 4, 7, 9, 12] AS numberlist
UNWIND numberlist AS number
WITH number
WHERE number = 4 OR (number > 6 AND number < 10)
RETURN number
->
number
4
7
9

-----
7.1. 정규식을 사용하여 =~단어 필터링
WITH ['mouse', 'chair', 'door', 'house'] AS wordlist
UNWIND wordlist AS word
WITH word
WHERE word =~ '.*ous.*'
RETURN word
->
word
"mouse"
"house"

-----
9.1. .연산자를 사용하여 키로 중첩 된 맵의 값에 정적으로 액세스
WITH { person: { name: 'Anne', age: 25 }} AS p
RETURN p.person.name
->
p.person.name
"Anne"

-----
9.2. []연산자와 매개 변수를 사용하여 키로 맵 값에 동적으로 액세스
매개변수 설정
:param { "myKey" : "name" }

WITH { name: 'Anne', age: 25 } AS a
RETURN a[$myKey] AS result
->
result
"Anne"

-----
10. 목록 연산자
RETURN [1,2,3,4,5]+[6,7] AS myList
->
myList
[1, 2, 3, 4, 5, 6, 7]

-----
10.2. IN번호가 목록에 있는지 확인하는데 사용
WITH [2, 3, 4, 5] AS numberlist
UNWIND numberlist AS number
WITH number
WHERE number IN [2, 3, 8]
RETURN number
->
number
2
3

---
확인사살
WITH [2, 3, 4, 5] AS numberlist
UNWIND numberlist AS number
WITH number
RETURN number, number IN [2, 3, 8] AS bl
->
number	bl
2	true
3	true
4	false
5	false

-----
10.3. 사용하여 IN더 복잡한 그룹 구성원의 작업
MATCH (n)
WHERE size([label IN labels(n) WHERE label IN ['Person', 'Employee'] | 1]) > 0
RETURN count(n)
->
count(n)
4

-----
10.4. []연산자를 사용하여 목록의 요소에 액세스
WITH ['Anne', 'John', 'Bill', 'Diane', 'Eve'] AS names
RETURN names[1..3] AS result
-> 0부터 시작하고 3번은 제외되니 당근
result
["John", "Bill"]

-----
10.5. []연산자와 매개 변수를 사용하여 목록의 요소에 동적으로 액세스
:param { "myIndex" : 1 }

WITH ['Anne', 'John', 'Bill', 'Diane', 'Eve'] AS names
RETURN names[toInteger($myIndex)] AS result
->
result
"John"

COMMENTS
=====
//
쿼리에 주석을 추가하려면 이중 슬래시를 사용하십시오

PATTERNS
===== 
4. 라벨 패턴
여러 레이블이있는 노드를 설명 할 수도 있습니다.
(a:User:Admin)-->(b)

-----
7. 가변 길이 패턴 매칭

예제생성
CREATE (a { name: 'Anders' } )-[:KNOWS]->(b { name: 'Dilshad' } )-[:KNOWS]->( { name: 'Filipa' } ), (a)-[:KNOWS]->(c { name: 'Cesar' } )-[:KNOWS]->(d { name: 'George' } ), (a)-[:KNOWS]->(e { name: 'Becky' } )-[:KNOWS]->(d)

MATCH (me)-[:KNOWS*1..2]-(remote_friend)
WHERE me.name = 'Filipa'
RETURN remote_friend.name
->
remote_friend.name
"Dilshad"
"Anders"

---
MATCH (me)-[r:KNOWS*1..2]-(remote_friend)
WHERE me.name = 'Filipa'
RETURN remote_friend.name, size(r)
->
remote_friend.name		size(r)
"Dilshad"	1
"Anders"	2

LISTS
=====
2. 목록 이해
RETURN [x IN range(0,10) WHERE x % 2 = 0 | x^3] AS result
->
result
[0.0, 8.0, 64.0, 216.0, 512.0, 1000.0]

---
RETURN [x IN range(0,10) WHERE x % 2 = 0] AS result
->
result
[0, 2, 4, 6, 8, 10]

---
RETURN [x IN range(0,10)| x^3] AS result
->
result
[0.0, 1.0, 8.0, 27.0, 64.0, 125.0, 216.0, 343.0, 512.0, 729.0, 1000.0]

PATTERN
=====
3. 패턴 이해
예제생성
CREATE (a:Person { name: 'Keanu Reeves' })-[:ACTED_IN]->(b:Movie { title: 'The Devils Advocate', released: 1997 }),
(a)-[:ACTED_IN]->(:Movie { title: 'The Matrix Reloaded', released: 2003 }), (a)-[:ACTED_IN]->(:Movie { title: 'The Matrix Revolutions', released: 2003 }), (a)-[:ACTED_IN]->(:Movie { title: 'The Replacements', released: 2000 }), (a)-[:ACTED_IN]->(:Movie { title: 'The Matrix', released: 1999 }), (a)-[:ACTED_IN]->(:Movie { title: 'Somethings Gotta Give', released: 2003 }), (a)-[:ACTED_IN]->(:Movie { title: 'Johnny Mnemonic', released: 1995 })
---
관계 노드 추가
MATCH (a:Person { name: 'Keanu Reeves' })
MERGE (a)-[:ACTED_IN]->(:Video { title: 'Video World', released: 2020 })

---
MATCH (a:Person { name: 'Keanu Reeves' })
RETURN [(a)-->(b) WHERE b:Movie | b.released] AS years
->
years
[1995, 2003, 1999, 2000, 2003, 2003, 1997]

pipe(|)
====
Cypher에서 목록 작업에 파이프 (|) 연산자 사용에 대한 문서
->그것은 그 자체로 연산자가 아닙니다. 
그것은 기본적으로 당신이 말했듯이 "이것을 위해, 그렇게하세요"를 의미하는 분할기입니다. 
다음은 가장 빈번한 사용입니다.

FOREACH 에서 볼 수 있습니다. 
여기서 각 목록 요소에 대해 실행할 Cypher에서 목록 반복 부분을 나눕니다.

이 글은 다음 언어로도이다 
줄이거 () 함수 
여기서 누적 변수와 목록 반복 부분을 업데이트 표현식에서 분리합니다.

목록 내포에 사용될 때 또는 패턴 이해 프로젝션 표현식
(목록 요소 또는 일치 된 패턴에서 새 목록 요소로 투영 할 항목)에서 
목록 반복 부분 (또는 패턴 이해를위한 패턴)을 나눕니다.
https://community.neo4j.com/t/documentation-for-using-pipe-operator-for-list-operations-in-cypher/13646

통사론: reduce(accumulator = initial, variable IN list | expression)
expression:이 표현식은 목록의 값당 한 번씩 실행되고 결과 값을 생성합니다.

MAPS
=====
CREATE (a:Person { name: 'Martin Sheen' })-[:ACTED_IN]->(b:Movie { year: 1987, title: 'Wall Street' }), (a)-[:ACTED_IN]->(c:Movie { title: 'Apocalypse Now', year: 1979 }), (d:Person { name: 'Charlie Sheen' realName: 'Carlos Irwin Estevez' })-[:ACTED_IN]->(b), (d)-[:ACTED_IN]->(c), (d)-[:ACTED_IN]->(e:Movie { year: 1984, title: 'Red Dawn'})

-----
2.1. 지도 투영의 예
MATCH (actor:Person { name: 'Charlie Sheen' })-[:ACTED_IN]->(movie:Movie)
RETURN actor { .name, .realName, movies: collect(movie { .title, .year })}
->
{
  "name": "Charlie Sheen",
  "movies": [
    {
      "title": "Apocalypse Now",
      "year": 1979
    },
    {
      "title": "Wall Street",
      "year": 1987
    },
    {
      "title": "Red Dawn",
      "year": 1984
    }
  ],
  "realName": "Carlos Irwin Estevez"
}

---
MATCH (actor:Person)-[:ACTED_IN]->(movie:Movie)
WITH actor, count(movie) AS nrOfMovies
RETURN actor { .name, nrOfMovies }
->
{
  "name": "Charlie Sheen",
  "nrOfMovies": 3
}
{
  "name": "Martin Sheen",
  "nrOfMovies": 2
}

-----

MATCH (actor:Person { name: 'Charlie Sheen' })
RETURN actor { .*, .age }
->
{
  "age": null,
  "realName": "Carlos Irwin Estevez",
  "name": "Charlie Sheen"
}
