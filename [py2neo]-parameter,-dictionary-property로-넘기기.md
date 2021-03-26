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
MATCH (n)
WHERE n.name = 'jun'
SET n.name = n.name + ['kun'] # ['jun','kun'] , +[]와 ''는 다른 이야기
n.name = n.name +'kun' # 'junkun' 헉
----
라벨 추가 건






