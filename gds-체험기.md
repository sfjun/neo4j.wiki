
#neo4j설치
neo4j desktop 1.3.4 설치
(최신버전 설치 후 db 생성시 cant change password 에러, 화면이 제대로 디스플레이 안됨)


#gds 설치#수동설치
Neo4j 다운로드 센터, neo4j-graph-data-science-[version].jar 파일, $NEO4J_HOME/plugins디렉토리.

#neo4j.conf 셋업
dbms.security.procedures.whitelist = gds.*
dbms.security.procedures.unrestricted = gds.*

#설치확인
>RETURN gds.version()

>>
gds.version()
"1.4.1"

#설치된 알고리즘 전체 리스트업
>CALL gds.list()
>>
Started streaming 202 records after 2 ms and completed after 895 ms.


###################################################

#페이지링크
예)
>CREATE
  (home:Page {name:'Home'}),
  (about:Page {name:'About'}),
  (product:Page {name:'Product'}),
  (links:Page {name:'Links'}),
  (a:Page {name:'Site A'}),
  (b:Page {name:'Site B'}),
  (c:Page {name:'Site C'}),
  (d:Page {name:'Site D'}),

  (home)-[:LINKS {weight: 0.2}]->(about),
  (home)-[:LINKS {weight: 0.2}]->(links),
  (home)-[:LINKS {weight: 0.6}]->(product),
  (about)-[:LINKS {weight: 1.0}]->(home),
  (product)-[:LINKS {weight: 1.0}]->(home),
  (a)-[:LINKS {weight: 1.0}]->(home),
  (b)-[:LINKS {weight: 1.0}]->(home),
  (c)-[:LINKS {weight: 1.0}]->(home),
  (d)-[:LINKS {weight: 1.0}]->(home),
  (links)-[:LINKS {weight: 0.8}]->(home),
  (links)-[:LINKS {weight: 0.05}]->(a),
  (links)-[:LINKS {weight: 0.05}]->(b),
  (links)-[:LINKS {weight: 0.05}]->(c),
  (links)-[:LINKS {weight: 0.05}]->(d);
>>
Added 8 labels, created 8 nodes, set 22 properties, created 14 relationships, completed after 390 ms.

---

>CALL gds.graph.create(
  'myGraph',
  'Page',
  'LINKS',
  {
    relationshipProperties: 'weight'
  }
)

>>
nodeProjection	relationshipProjection	graphName	nodeCount	relationshipCount	createMillis
{
  "Page": {
"properties": {

    },
"label": "Page"
  }
}
{
  "LINKS": {
"orientation": "NATURAL",
"aggregation": "DEFAULT",
"type": "LINKS",
"properties": {
"weight": {
"property": "weight",
"aggregation": "DEFAULT",
"defaultValue": null
      }
    }
  }
}
"myGraph"	8	14	209


---

