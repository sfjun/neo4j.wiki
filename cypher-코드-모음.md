
이 쿼리는 경로를 따라 모든 노드 에서 속성 marked을로 설정합니다 true.
MATCH p=(start)-[*]->(finish)
WHERE start.name = 'A' AND finish.name = 'D'
FOREACH (n IN nodes(p) | SET n.marked = true)


---