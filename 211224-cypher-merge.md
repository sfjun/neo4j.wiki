=사이퍼 병합
https://neo4j.com/developer/kb/understanding-how-merge-works/

== map 처리
----
with {수학:100, 영어:99, 국어:50} as grades
MATCH (student:Student{id:123})
MERGE (student)-[:EARNED]->(reportCard:ReportCard{term:'Spring2017'})
ON CREATE SET reportCard += grades
----


== on match set 에서 변수 추가하기, coalesce 활용
r.횟수가 생성되지 않았을때 중간부터 시작하기??

----
merge (student:Student{id:456})
merge (spring:Term{name:'Spring2017'})
merge (class:Class{name:'Cypher101'})
merge (class)-[r:FOR_TERM]->(spring)
on match set r.횟수 = coalesce(r.횟수,1) + 1, r.업데이트= '고고2'
MERGE (student)-[:ENROLLED_IN]->(class)
----
