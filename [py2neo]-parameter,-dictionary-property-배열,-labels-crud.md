python의 dict 상태로 넘길수는 없다.?

아래는 매개변수 자료를 활용하고 node의 property로 넘기는 작업이 가능하다.
================================================================================================
https://stackoverflow.com/questions/61791905/how-to-use-dictionary-parameters-in-python-neo4j

First try to create a query with properties.

query = "MATCH (u:User {{ {properties} }}) RETURN u.name"
{properties} will be replaced by string formating, while the {{ ... }} will be converted to single brackets {..} during string formating.

Define your paramters: warning remember that in python, dictionnary keys must be string (well, not only, but in this case yes)

parameters = {"id": 1, "name": "Toto"}
Create the properties list for py2neo:

properties = ', '.join('{0}: ${0}'.format(n) for n in parameters)
Format your query:

query2 = query.format(properties=properties)
print(query2)
query2 now look like this:

MATCH (u:User { id: $id, name: $name }) RETURN u.name
Finally, you can run query2 with parameters:

r = graph.run(query2, parameters=parameters)
print(r.data())
Note that we could have fully formatted the string to inject the parameters there, but I prefer to let py2neo perform the necessary checks there.

=====
https://neo4j.com/docs/cypher-manual/current/syntax/parameters/

6. 속성을 사용하여 여러 노드 만들기
{
  "props" : [ {
    "awesome" : true,
    "name" : "Andy",
    "position" : "Developer"
  }, {
    "children" : 3,
    "name" : "Michael",
    "position" : "Developer"
  } ]
}

UNWIND $props AS properties
CREATE (n:Person)
SET n = properties
RETURN n

=====

pa = {'prop' : {'std_code': 'KR7098120009', 'short_code': '098120', 'stock_nm': '(주)마이크로컨텍솔루션', 'stock_nm2': '마이크로컨텍솔', 'stock_en_nm': 'Micro Contact Solution Co.,Ltd.', 'start_dt': '2008/09/23', 'market_type': 'KOSDAQ', 'stock_type': '보통주', 'organ': '벤처기업부', 'stock_display_price': '500', 'stock_start_count': '8312766'}}

query = "CREATE (s:Stock) SET s = $prop RETURN u.std_code"

graph.run(query, pa)

=====

import sys
import csv
from py2neo import Graph, Node, Relationship  # pip install py2neo

graph = Graph("http://localhost:7474", username="neo4j", password='123')
with open('./전종목data_4911_20210314.csv', 'r',) as f:
    reader = csv.DictReader(f)
    for index, read in enumerate(reader):
        pa['prop'] = read
        s1 = 'CREATE (s:Stock) SET s= $prop'
        print(s1)
        p1 = graph.run(s1, pa)
        
=====
py2neo --> neo4j 
python) 데이터 가공  v_dict = { a_list: [{b:c, d:e}, {b:c, d:e}, {b:c, d:e}] } 구조화

query = "UNWIND $a_list AS lst Merge(a:Lable) SET lst  # 변수 접수할때 $ 사용
tx.run(query, v_dict) # v_dict map의 첫번째 a_list를 활용하여 사용 

---
query =f"""
   MERGE (a {{name: '{text[0]}'}}))  # 직접 적용시 '{변수}'로 처리, f-string format 활용
   ON CREATE SET a.count= 1 ON MERGE SET a.count += 1 # += 1 은 숫자 인경우만
   UNWIND $a_list AS lst Merge(a:Lable) SET lst # 넘길때 $사용
   MERGE (b {{name: lst['key']}})  # 배열안이 map이라 key값을 던져야
   ON CREATE SET b= lst, b.count= 1 ON MERGE SET b.count = b.count + 1  # SET 할때 먼저 처리 전체 property를 먼저 처리하고 이후 count를 처리해야 함 
   """
----
배열 추가 건
https://pythonq.com/so/arrays/251881 참조
MATCH (n)
WHERE n.name = 'jun'
SET n.name = n.name + ['kun'] # ['jun','kun'] , +[]와 ''는 다른 이야기
n.name = n.name +'kun' # 'junkun' 헉

----
properties는 {} 형식이라 map을 항목으로 추가 할 수 없음

# set  n += { } 하면 기존 {} 에 같은 key 값이 있으면 변경으로 없으면 추가로 정리됨
+가 빠지면 대체되어 버림

----
라벨 추가 건

MATCH (n)
WHERE n.name = 'jun
SET n:Person
RETURN n, labels(n)

여러라벨 설정,추가
기존 Person 라멜이 설정되어 있는 경우
SET n:Person:User # Person이 있는 경우는 User 라벨만 추가

제거시는 
REMOVE n:Person으로 제거

===================================
https://frhyme.github.io/others/neo4j_part6/ 참조

REMOVE의 경우 필요없는 label, property를 삭제해주기 위해 사용하고, 
DELETE는 노드나 relationship 자체를 삭제하기 위해서 사용할 수 있습니다.

여기서 유의해야 하는 것은 반드시 relationship을 node보다 먼저 삭제해줘야 한다는 것이죠

---
우선 CREATE의 경우 다음과 같습니다.
Node: 정확히 같은 property 값을 가지는 노드가 있을 경우, 중복되는 새로운 노드를 생성
Label: Node에 이미 Label이 존재하는 경우, 노드는 변경되지 않음.
Property: 이미 property가 존재하는 경우에는 덮어 씌움(update)
Relationship: 정확히 같은 property 값을 가지는 엣지가 있을 경우, 중복되는 새로운 엣지를 생성

따라서, Cypher에서 MERGE는 label과 property의 key를 기반으로 데이터의 중복성을 체크하고, 같다고 판단될 경우에는 데이터를 업데이트한다.

사실, 매우 복잡하게 보이지만, 그냥 SET, REMOVE를 써서 property든 label이든 모두 처리해주면 됩니다. 
심지어, 그냥 SET만 써서 제거할 대는 NULL값을 주입해주면 알아서 키 값이 날아가니까요.