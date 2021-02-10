
Py2neo 핸드북
https://py2neo.readthedocs.io/en/latest/index.html
=====
neo 드라이버 용인듯
---
name매개 변수 인 경우 중괄호로 묶어야합니다. 쿼리는 다음과 같아야합니다.
MATCH (person) WHERE person.name = {name} RETURN person
Python 코드는 다음 줄을 따라 보일 수 있습니다.

graph_db = neo4j.GraphDatabaseService()
qs = 'MATCH (person) WHERE person.name = {name} RETURN person'
query = neo4j.CypherQuery(graph_db, qs)
results = query.execute(name='Rahul')
print results

---
트랜잭션에서 쿼리를 래핑하려면 cypher모듈을 사용하여 
세션을 만든 다음 트랜잭션 개체를 만들 수 있습니다. 
이를 수행하는 구문은 stephenmussneo4j.CypherQuery 의 답변에 언급된 구문과 약간 다릅니다 .
->좀 다르네...
from py2neo import neo4j, cypher
graph_db = neo4j.GraphDatabaseService('http://localhost:7474/db/data/')

# Create a Session
session = cypher.Session('http://localhost:7474')
# Create a transaction
tx = session.create_transaction()

# Write your query, and then include it in the transaction with a dictionary
# of parameters.
qs = 'MATCH (person) WHERE person.name = {name} RETURN person'
tx.append(qs, parameters={'name': 'Rahul'})
results = tx.commit()

---
index로 value 접근
-> enumerate() #함수로 index와 value동시 접근

---
query_string = "MATCH (a) - [:%s]-> (b) WHERE b.name = {y} RETURN b.name " % (x)

---

Cypher는 쿼리 매개 변수로 관계 유형을 허용하지 않습니다.
여기서 x를 매개 변수로 전달할 수 없습니다 . 파이썬에서 x 를 매개 변수로 사용하여
 쿼리 문자열 을 생성 한 다음 run ()에서 y를 매개 변수로 전달 하는 것이 좋습니다 .

다음과 같은 것 :
query_string = "MATCH (a) - [:%s]-> (b) WHERE b.name = {y} RETURN b.name " % (x)
그리고 y를 매개 변수로 run () 메소드에 전달합니다.

graph.run(query_string, {"y":y}).to_table()

---

query = "MATCH (user:User{id:$user_id, name: $name}) MATCH (user)-[rout]->() WITH user, collect(DISTINCT {relationship: type(rout), node: endNode(rout)}) AS extended_info RETURN { user: user, extended_info: extended_info } AS result"

graph.run(query, parameters= {"user_id": 1, "name": "Vivek"}).data()

import
====
pip install --upgrade pip
pip install py2neo
pip install konlpy

from py2neo import Graph
from konlpy.tag import *
from konlpy.tag import Okt

graph = Graph("bolt://localhost:7687", auth=("neo4j", "gd00!"))
okt = Okt()


data 준비
===
sent_set = ["아버지가 가방에 들어가신다", "엄마는 가방에서 나오신다", "큰 삼촌은 가방을 사가지고 오셨다", "ㅋㅋㅋ, 매우 큰 가방을 왜 사왔어?","이모는 브랜드 가방을 열심히 사모은다."]

okt_pos_set = []

for sent in sent_set: 
    okt_pos_set.append(okt.pos(sent))

print(okt_pos_set)

조사를 관계로 처리하고 neo4j로 실행 
===
for sent_pos in okt_pos_set:
    print (sent_pos) 
    okt_pos = [x for i, x in enumerate (sent_pos) if x [1] not in [ 'Punctuation']]
    for i in range (0, len (okt_pos) -1) : # 마지막 전까지만 

        if okt_pos[i][1] in ['Josa']:
            print(f"조사스킵, {okt_pos[i][1]}, ok")
        else :
            if okt_pos[i+1][1] not in ['Josa']:
                query = f"""
                MERGE (a:{okt_pos[i][1]} {{name: '{okt_pos[i][0]}'}}) 
                ON CREATE SET a.count =1 
                ON MATCH SET a.count = a.count + 1
                MERGE (b:{okt_pos[i+1][1]} {{name: '{okt_pos[i+1][0]}'}})         
                ON CREATE SET b.count =1 
                ON MATCH SET b.count = b.count + 1
                MERGE (a)-[r:NEXT]->(b) 
                ON CREATE SET r.count =1 
                ON MATCH SET r.count = r.count + 1 
                """
                graph.run(query)
                # print(query)
                print(f"관계결과, {okt_pos[i][1]}-{okt_pos[i+1][1]}, ok")
            else : # Josa 인 경우
                query = f"""
                MERGE (a:{okt_pos[i][1]} {{name: '{okt_pos[i][0]}'}})
                ON CREATE SET a.count =1 
                ON MATCH SET a.count = a.count + 1 
                MERGE (b:{okt_pos[i+2][1]} {{name: '{okt_pos[i+2][0]}'}})
                ON CREATE SET b.count =1 
                ON MATCH SET b.count = b.count + 1         
                MERGE (a)-[r:{okt_pos[i+1][0]} {{name: '{okt_pos[i+1][0]}'}}]->(b) 
                ON CREATE SET r.count =1 
                ON MATCH SET r.count = r.count + 1 
                """
                graph.run(query)
                # print(query)
                print(f"관계결과, {okt_pos[i][1]}-{okt_pos[i+2][1]}, ok")  