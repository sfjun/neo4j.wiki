
Py2neo 핸드북 참조사이트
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
0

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

---
노드와 관계를 생성
+노드 카운트까지 
---
for okt_pos in okt_pos_set:
    #노드 생성
    for i,a in enumerate(okt_pos):
        # print(i,a)  
        if a[1] not in ['Josa']:
            query = f"""
            MERGE (w{str(i)}:{a[1]} {{name: '{a[0]}' }}) 
            ON CREATE SET w{str(i)}.count =1 
            ON MATCH SET w{str(i)}.count = w{str(i)}.count + 1 
            RETURN "Node OK"
            """
            # print(query)
            result= graph.run(query)
            print(result)

    #관계생성        
    for i,a in enumerate(okt_pos):
        # print(i,a)  
        if a[1] in ['Josa']:
            query = f"""
            MATCH (a), (b) 
            WHERE a.name = '{okt_pos[i-1][0]}' AND b.name= '{okt_pos[i+1][0]}' 
            MERGE (a)-[r:{a[1]} {{name:'{a[0]}'}}]->(b) 
            ON CREATE SET r.count =1 
            ON MATCH SET r.count = r.count + 1 
            RETURN 'R-OK'
            """
            print(query)
            result= graph.run(query)
            print(result)


조사만 관계로 나머진 Next로 연결
---
for okt_pos in okt_pos_set:
    print(okt_pos)
    #노드 생성
    for i,a in enumerate(okt_pos):
        # print(i,a)  
        if a[1] not in ['Josa']:
            print(i, a)
            query = f"""
            MERGE (w{str(i)}:{a[1]} {{name: '{a[0]}' }}) 
            ON CREATE SET w{str(i)}.count =1 
            ON MATCH SET w{str(i)}.count = w{str(i)}.count + 1 
            RETURN "Node OK"
            """
            graph.run(query)
            print(i, a, "ok")

    #관계생성        
    for i,a in enumerate(okt_pos):
        # print(i,a)  
        if i > 0 and a[1] in ['Josa']:
            print("관계", i, a)
            query = f"""
            MATCH (a), (b) 
            WHERE a.name = '{okt_pos[i-1][0]}' AND b.name= '{okt_pos[i+1][0]}' 
            MERGE (a)-[r:{a[1]} {{name:'{a[0]}'}}]->(b) 
            ON CREATE SET r.count =1 
            ON MATCH SET r.count = r.count + 1 
            RETURN 'R-OK'
            """
            graph.run(query)
            print("관계", i, a, "ok")            

        elif i > 0  and i < len(okt_pos) - 2 :
            print("관계2", i, a)
            
            query = f"""
            MATCH (a), (b) 
            WHERE a.name = '{okt_pos[i-1][0]}' AND b.name= '{okt_pos[i][0]}' 
            MERGE (a)-[r:Next {{name:'NEXT'}}]->(b) 
            ON CREATE SET r.count =1 
            ON MATCH SET r.count = r.count + 1 
            RETURN 'R-OK'
            """
            graph.run(query)
            print("관계2", i, a,"ok")
            
        elif i < len(okt_pos) - 1 :
            print("관계3", i, a)
            query = f"""
            MATCH (a), (b) 
            WHERE a.name = '{okt_pos[i][0]}' AND b.name= '{okt_pos[i+1][0]}' 
            MERGE (a)-[r:Next {{name:'NEXT'}}]->(b) 
            ON CREATE SET r.count =1 
            ON MATCH SET r.count = r.count + 1 
            RETURN 'R-OK'
            """
            graph.run(query)
            print("관계3", i, a)
            

