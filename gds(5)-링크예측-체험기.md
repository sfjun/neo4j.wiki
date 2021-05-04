링크 예측 알고리즘
======================================================================
링크 예측 알고리즘은 노드 쌍의 근접성을 결정하는데 도움이됩니다. 
그런 다음 계산된 점수를 사용하여 이들 간의 새로운 관계를 예측할 수 있습니다. 
Neo4j GDS 라이브러리에는 품질 계층별로 그룹화된 다음 링크 예측 알고리즘이 포함되어 있습니다.


-알파
Adamic Adar
공통 이웃
우대 첨부
자원 할당
같은 커뮤니티
총 이웃




Adamic Adar
=====================================================================
공유 이웃을 기반으로 노드의 근접성을 계산하는 데 사용되는 측정 값입니다.

예)
>
CREATE
 (zhen:Person {name: 'Zhen'}),
 (praveena:Person {name: 'Praveena'}),
 (michael:Person {name: 'Michael'}),
 (arya:Person {name: 'Arya'}),
 (karin:Person {name: 'Karin'}),

 (zhen)-[:FRIENDS]->(arya),
 (zhen)-[:FRIENDS]->(praveena),
 (praveena)-[:WORKS_WITH]->(karin),
 (praveena)-[:FRIENDS]->(michael),
 (michael)-[:WORKS_WITH]->(karin),
 (arya)-[:FRIENDS]->(karin)

>>
Added 5 labels, created 5 nodes, set 5 properties, created 6 relationships, completed after 16 ms.


다음은 Michael과 Karin에 대한 Adamic Adar 점수를 반환합니다.
>
MATCH (p1:Person {name: 'Michael'})
MATCH (p2:Person {name: 'Karin'})
RETURN gds.alpha.linkprediction.adamicAdar(p1, p2) AS score

>>
score
0.9102392266268373

특정 관계 유형에 따라 노드 쌍의 점수를 계산할 수도 있습니다.
>
MATCH (p1:Person {name: 'Michael'})
MATCH (p2:Person {name: 'Karin'})
RETURN gds.alpha.linkprediction.adamicAdar(p1, p2, {relationshipQuery: 'FRIENDS'}) AS score

>>
score
0.0

공통 이웃
======================================================================
공통 이웃은 공통 친구가없는 두 명의 낯선 사람이 공통 친구가없는 사람보다 
소개 될 가능성이 더 높다는 생각을 포착합니다.

예)
>
CREATE
 (zhen:Person {name: 'Zhen'}),
 (praveena:Person {name: 'Praveena'}),
 (michael:Person {name: 'Michael'}),
 (arya:Person {name: 'Arya'}),
 (karin:Person {name: 'Karin'}),

 (zhen)-[:FRIENDS]->(arya),
 (zhen)-[:FRIENDS]->(praveena),
 (praveena)-[:WORKS_WITH]->(karin),
 (praveena)-[:FRIENDS]->(michael),
 (michael)-[:WORKS_WITH]->(karin),
 (arya)-[:FRIENDS]->(karin)


>>
똑같아서 통과


다음은 Michael과 Karin의 공통 이웃 수를 반환합니다.
>
MATCH (p1:Person {name: 'Michael'})
MATCH (p2:Person {name: 'Karin'})
RETURN gds.alpha.linkprediction.commonNeighbors(p1, p2) AS score

>>
score
1.0


특정 관계 유형에 따라 노드 쌍의 점수를 계산할 수도 있습니다.

>
MATCH (p1:Person {name: 'Michael'})
MATCH (p2:Person {name: 'Karin'})
RETURN gds.alpha.linkprediction.commonNeighbors(p1, p2, {relationshipQuery: "FRIENDS"}) AS score

>>
score
0.0


우대 첨부
======================================================================

>
MATCH (p1:Person {name: 'Michael'})
MATCH (p2:Person {name: 'Karin'})
RETURN gds.alpha.linkprediction.preferentialAttachment(p1, p2) AS score

>>
score
6.0

>
MATCH (p1:Person {name: 'Michael'})
MATCH (p2:Person {name: 'Karin'})
RETURN gds.alpha.linkprediction.preferentialAttachment(p1, p2, {relationshipQuery: "FRIENDS"}) AS score

>>
score
1.0


자원 할당
======================================================================
공유 이웃을 기반으로 노드의 근접성을 계산하는 데 사용되는 측정

다음은 Michael 및 Karin에 대한 리소스 할당 점수를 반환합니다.
>
MATCH (p1:Person {name: 'Michael'})
MATCH (p2:Person {name: 'Karin'})
RETURN gds.alpha.linkprediction.resourceAllocation(p1, p2) AS score

>>
score
0.3333333333333333

>
MATCH (p1:Person {name: 'Michael'})
MATCH (p2:Person {name: 'Karin'})
RETURN gds.alpha.linkprediction.resourceAllocation(p1, p2, {relationshipQuery: "FRIENDS"}) AS score

>>
score
0.0


같은 커뮤니티
=====================================================================
동일한 커뮤니티는 두 노드가 동일한 커뮤니티에 속하는지 여부를 판별하는 방법입니다. 이러한 커뮤니티는 커뮤니티 감지 알고리즘 중 하나를 사용하여 계산할 수 있습니다 .


예)
>
CREATE (zhen:Person {name: 'Zhen', community: 1}),
       (praveena:Person {name: 'Praveena', community: 2}),
       (michael:Person {name: 'Michael', community: 1}),
       (arya:Person {name: 'Arya', partition: 5}),
       (karin:Person {name: 'Karin', partition: 5}),
       (jennifer:Person {name: 'Jennifer'})

>>
Added 6 labels, created 6 nodes, set 11 properties, completed after 13 ms.

다음은 Michael과 Praveena가 동일한 커뮤니티에 속하지 않음을 나타냅니다.
>
MATCH (p1:Person {name: 'Michael'})
MATCH (p2:Person {name: 'Praveena'})
RETURN gds.alpha.linkprediction.sameCommunity(p1, p2) AS score


>>
score
0.0


노드 중 하나에 커뮤니티가 없으면 다른 노드와 동일한 커뮤니티에 속하지 않음을 의미합니다.

>
MATCH (p1:Person {name: 'Michael'})
MATCH (p2:Person {name: 'Jennifer'})
RETURN gds.alpha.linkprediction.sameCommunity(p1, p2) AS score

>>
score
0.0

다음은 partition속성 에 따라 Arya와 Karin이 동일한 커뮤니티에 속해 있음을 나타냅니다 .

>
MATCH (p1:Person {name: 'Arya'})
MATCH (p2:Person {name: 'Karin'})
RETURN gds.alpha.linkprediction.sameCommunity(p1, p2, 'partition') AS score

>>
score
1.0

총 이웃
======================================================================
노드가 보유한 고유한 이웃 수를 기반으로 노드의 근접성을 계산합니다. 
노드가 더 많이 연결 될수록 새 링크를받을 가능성이 더 높다는 생각에 기반합니다.

예)
>
CREATE (zhen:Person {name: 'Zhen'}),
       (praveena:Person {name: 'Praveena'}),
       (michael:Person {name: 'Michael'}),
       (arya:Person {name: 'Arya'}),
       (karin:Person {name: 'Karin'}),

       (zhen)-[:FRIENDS]->(arya),
       (zhen)-[:FRIENDS]->(praveena),
       (praveena)-[:WORKS_WITH]->(karin),
       (praveena)-[:FRIENDS]->(michael),
       (michael)-[:WORKS_WITH]->(karin),
       (arya)-[:FRIENDS]->(karin)

>>
Added 5 labels, created 5 nodes, set 5 properties, created 6 relationships, completed after 11 ms.


다음은 Michael 및 Karin에 대한 Total Neighbors 점수를 반환합니다.
>
MATCH (p1:Person {name: 'Michael'})
MATCH (p2:Person {name: 'Karin'})
RETURN gds.alpha.linkprediction.totalNeighbors(p1, p2) AS score

>>
score
4.0

다음은 FRIENDS관계 만을 기준으로 Michael과 Karin의 Total Neighbors 점수를 반환합니다 .
>
MATCH (p1:Person {name: 'Michael'})
MATCH (p2:Person {name: 'Karin'})
RETURN gds.alpha.linkprediction.totalNeighbors(p1, p2, {relationshipQuery: "FRIENDS"}) AS score


>>
score
2.0