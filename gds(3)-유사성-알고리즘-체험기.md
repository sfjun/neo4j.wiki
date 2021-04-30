유사성 알고리즘
====================================================================
-생산 품질
노드 유사성

-베타
K- 최근 접 이웃

-알파
근사치 인접 이웃
코사인 유사성
유클리드 유사성
Jaccard 유사성
중복 유사성
피어슨 유사성

노드 유사성
=====================================================================
알고리즘은 Jaccard 유사성 점수를 기반

노드 유사성 알고리즘은 연결된 노드를 기반으로 노드 집합을 비교합니다. 
두 노드가 동일한 이웃을 많이 공유하는 경우 유사한 것으로 간주됩니다. 
노드 유사성은 Jaccard 유사성 점수라고도하는 Jaccard 지표를 기반으로 쌍별 유사성을 계산합니다.


예)
>
CREATE
  (alice:Person {name: 'Alice'}),
  (bob:Person {name: 'Bob'}),
  (carol:Person {name: 'Carol'}),
  (dave:Person {name: 'Dave'}),
  (eve:Person {name: 'Eve'}),
  (guitar:Instrument {name: 'Guitar'}),
  (synth:Instrument {name: 'Synthesizer'}),
  (bongos:Instrument {name: 'Bongos'}),
  (trumpet:Instrument {name: 'Trumpet'}),

  (alice)-[:LIKES]->(guitar),
  (alice)-[:LIKES]->(synth),
  (alice)-[:LIKES {strength: 0.5}]->(bongos),
  (bob)-[:LIKES]->(guitar),
  (bob)-[:LIKES]->(synth),
  (carol)-[:LIKES]->(bongos),
  (dave)-[:LIKES]->(guitar),
  (dave)-[:LIKES]->(synth),
  (dave)-[:LIKES]->(bongos);

>>
Added 9 labels, created 9 nodes, set 10 properties, created 9 relationships, completed after 25 ms.


>
CALL gds.graph.create(
    'myGraph',
    ['Person', 'Instrument'],
    {
        LIKES: {
            type: 'LIKES',
            properties: {
                strength: {
                    property: 'strength',
                    defaultValue: 1.0
                }
            }
        }
    }
);

>>
>>nodeProjection	relationshipProjection	graphName	nodeCount	relationshipCount	createMillis
{
  "Instrument": {
"properties": {

    },
"label": "Instrument"
  },
  "Person": {
"properties": {

    },
"label": "Person"
  }
}
{
  "LIKES": {
"orientation": "NATURAL",
"aggregation": "DEFAULT",
"type": "LIKES",
"properties": {
"strength": {
"property": "strength",
"aggregation": "DEFAULT",
"defaultValue": 1.0
      }
    }
  }
}
"myGraph"	9	9	14



3.1. 메모리 추정
>
CALL gds.nodeSimilarity.write.estimate('myGraph', {
  writeRelationshipType: 'SIMILAR',
  writeProperty: 'score'
})
YIELD nodeCount, relationshipCount, bytesMin, bytesMax, requiredMemory


>>
	nodeCount	relationshipCount	bytesMin	bytesMax	requiredMemory
9	9	2592	2808	"[2592 Bytes ... 2808 Bytes]"



3.2. 흐름
>
CALL gds.nodeSimilarity.stream('myGraph')
YIELD node1, node2, similarity
RETURN gds.util.asNode(node1).name AS Person1, gds.util.asNode(node2).name AS Person2, similarity
ORDER BY similarity DESCENDING, Person1, Person2

>>
Person1	Person2	similarity
"Alice"	"Dave"	1.0
"Dave"	"Alice"	1.0
"Alice"	"Bob"	0.6666666666666666
"Bob"	"Alice"	0.6666666666666666
"Bob"	"Dave"	0.6666666666666666
"Dave"	"Bob"	0.6666666666666666
"Alice"	"Carol"	0.3333333333333333
"Carol"	"Alice"	0.3333333333333333
"Carol"	"Dave"	0.3333333333333333
"Dave"	"Carol"	0.3333333333333333

3.3. 통계
>
CALL gds.nodeSimilarity.stats('myGraph')
YIELD nodesCompared, similarityPairs

>>
nodesCompared	similarityPairs
4	10


3.4. 돌연변이
>
CALL gds.nodeSimilarity.mutate('myGraph', {
    mutateRelationshipType: 'SIMILAR',
    mutateProperty: 'score'
})
YIELD nodesCompared, relationshipsWritten

>>
nodesCompared	relationshipsWritten
4	10

3.5. 쓰다
>
CALL gds.nodeSimilarity.write('myGraph', {
    writeRelationshipType: 'SIMILAR',
    writeProperty: 'score'
})
YIELD nodesCompared, relationshipsWritten

>>
nodesCompared	relationshipsWritten
4	12


3.6. 결과 제한

3.6.1. topK 및 bottomK

TopK 및 bottomK는 노드 당 계산되는 점수 수에 대한 제한입니다. 
topK의 경우 노드 당 K 개의 가장 큰 유사성 점수가 반환됩니다. 
bottomK의 경우 노드 당 K 개의 최소 유사성 점수가 반환됩니다. 
TopK 및 bottomK는 0이 될 수 없으며 함께 사용할 수 있으며 기본값은 10입니다. 
둘 다 지정하지 않으면 topK가 사용됩니다.

>
CALL gds.nodeSimilarity.stream('myGraph', { topK: 1 })
YIELD node1, node2, similarity
RETURN gds.util.asNode(node1).name AS Person1, gds.util.asNode(node2).name AS Person2, similarity
ORDER BY Person1

>>
Person1	Person2	similarity
"Alice"	"Bob"	0.42857142857142855
"Bob"	"Alice"	0.42857142857142855
"Carol"	"Bob"	0.4
"Dave"	"Alice"	0.2

>
CALL gds.nodeSimilarity.stream('myGraph', { bottomK: 1 })
YIELD node1, node2, similarity
RETURN gds.util.asNode(node1).name AS Person1, gds.util.asNode(node2).name AS Person2, similarity
ORDER BY Person1

>>
Person1	Person2	similarity
"Alice"	"Dave"	0.2
"Bob"	"Dave"	0.1111111111111111
"Carol"	"Dave"	0.125
"Dave"	"Bob"	0.1111111111111111


3.6.2. topN 및 bottomN
TopN 및 bottomN은 모든 노드에서 유사성 점수의 수를 제한합니다. 
이는 노드 당 결과에 대한 topK 또는 bottomK 한계와 더불어 총 결과 세트에 대한 한계입니다. 
topN의 경우 N 개의 가장 큰 유사성 점수가 반환됩니다. 
bottomN의 경우 N 개의 최소 유사성 점수가 반환됩니다. 
값 0은 전역 제한이 적용되지 않고 topK 또는 bottomK의 모든 결과가 반환됨을 의미합니다.

>
CALL gds.nodeSimilarity.stream('myGraph', { topK: 1, topN: 3 })
YIELD node1, node2, similarity
RETURN gds.util.asNode(node1).name AS Person1, gds.util.asNode(node2).name AS Person2, similarity
ORDER BY similarity DESC, Person1, Person2

>>
	Person1	Person2	similarity
"Alice"	"Bob"	0.42857142857142855
"Bob"	"Alice"	0.42857142857142855
"Carol"	"Bob"	0.4

3.7. 정도 컷오프 및 유사성 컷오프
차수 컷오프는 노드가 비교에서 고려되는 노드 차수의 하한입니다. 이 값은 1보다 작을 수 없습니다.

>
CALL gds.nodeSimilarity.stream('myGraph', { degreeCutoff: 3 })
YIELD node1, node2, similarity
RETURN gds.util.asNode(node1).name AS Person1, gds.util.asNode(node2).name AS Person2, similarity
ORDER BY Person1

>>
Person1	Person2	similarity
"Alice"	"Bob"	0.42857142857142855
"Alice"	"Carol"	0.2857142857142857
"Alice"	"Dave"	0.2
"Bob"	"Alice"	0.42857142857142855
"Bob"	"Carol"	0.4
"Bob"	"Dave"	0.1111111111111111
"Carol"	"Bob"	0.4

유사성 컷오프는 결과에 표시되는 유사성 점수의 하한입니다. 
1E-42유사성 점수가 0 인 결과를 제외하기 위한 기본값은 매우 작습니다 ( ).

>
CALL gds.nodeSimilarity.stream('myGraph', { similarityCutoff: 0.5 })
YIELD node1, node2, similarity
RETURN gds.util.asNode(node1).name AS Person1, gds.util.asNode(node2).name AS Person2, similarity
ORDER BY Person1

>>
(no changes, no records)


3.8. 가중 Jaccard 유사성
관계 속성을 사용하여 특정 관계로 인한 유사성을 수정할 수 있습니다. 
예를 들어 관계 값 2는 jaccard 유사성을 계산하는 동안 해당 관계를 두 번 계산하는 것과 같습니다.

>
CALL gds.nodeSimilarity.stream('myGraph', { relationshipWeightProperty: 'strength', similarityCutoff: 0.5 })
YIELD node1, node2, similarity
RETURN gds.util.asNode(node1).name AS Person1, gds.util.asNode(node2).name AS Person2, similarity
ORDER BY Person1

>>
Failed to invoke procedure `gds.nodeSimilarity.stream`: Caused by: java.lang.UnsupportedOperationException


K- 최근접 이웃, KNN (K-Nearest Neighbors) 
=======================================================================
모든 노드 쌍에 대한 거리 값을 계산하고 각 노드와 k 개의 가장 가까운 이웃 사이에 새로운 관계를 생성
실제로 노드 간의 기존 관계는 무시됩니다. 각 노드와 k 개의 최근 접 이웃간에 새로운 관계가 생성됩니다.


예)
>
CREATE (alice:Person {name: 'Alice', age: 24})
CREATE (bob:Person {name: 'Bob', age: 73})
CREATE (carol:Person {name: 'Carol', age: 24})
CREATE (dave:Person {name: 'Dave', age: 48})
CREATE (eve:Person {name: 'Eve', age: 67});

>>
Added 5 labels, created 5 nodes, set 10 properties, completed after 14 ms.

>
CALL gds.graph.create(
    'myGraph',
    {
        Person: {
            label: 'Person',
            properties: 'age'
        }
    },
    '*'
);
>>
	nodeProjection	relationshipProjection	graphName	nodeCount	relationshipCount	createMillis
{
  "Person": {
"properties": {
"age": {
"property": "age",
"defaultValue": null
      }
    },
"label": "Person"
  }
}
{
  "__ALL__": {
"orientation": "NATURAL",
"aggregation": "DEFAULT",
"type": "*",
"properties": {
    }
  }
}
"myGraph"	5	0	11



3.1. 메모리 추정
>
CALL gds.beta.knn.write.estimate('myGraph', {
  nodeWeightProperty: 'age',
  writeRelationshipType: 'SIMILAR',
  writeProperty: 'score',
  topK: 1
})
YIELD nodeCount, bytesMin, bytesMax, requiredMemory

>>
nodeCount	bytesMin	bytesMax	requiredMemory
5	1224	2184	"[1224 Bytes ... 2184 Bytes]"


3.2. 흐름
>
CALL gds.beta.knn.stream('myGraph', {
    topK: 1,
    nodeWeightProperty: 'age',
    // The following parameters are set to produce a deterministic result
    randomSeed: 42,
    concurrency: 1,
    sampleRate: 1.0,
    deltaThreshold: 0.0
})
YIELD node1, node2, similarity
RETURN gds.util.asNode(node1).name AS Person1, gds.util.asNode(node2).name AS Person2, similarity
ORDER BY similarity DESCENDING, Person1, Person2

>>
Person1	Person2	similarity
"Alice"	"Carol"	1.0
"Carol"	"Alice"	1.0
"Bob"	"Eve"	0.14285714285714285
"Eve"	"Bob"	0.14285714285714285
"Dave"	"Eve"	0.05


3.3. 통계
>
CALL gds.beta.knn.stats('myGraph', {topK: 1, randomSeed: 42, nodeWeightProperty: 'age'})
YIELD nodesCompared, similarityPairs

>>
nodesCompared	similarityPairs
5	5

3.4. 돌연변이
>
CALL gds.beta.knn.mutate('myGraph', {
    mutateRelationshipType: 'SIMILAR',
    mutateProperty: 'score',
    topK: 1,
    randomSeed: 42,
    nodeWeightProperty: 'age'
})
YIELD nodesCompared, relationshipsWritten

>>
nodesCompared	relationshipsWritten
5	5

3.5. 쓰다
>
CALL gds.beta.knn.write('myGraph', {
    writeRelationshipType: 'SIMILAR',
    writeProperty: 'score',
    topK: 1,
    randomSeed: 42,
    nodeWeightProperty: 'age'
})
YIELD nodesCompared, relationshipsWritten

>>
nodesCompared	relationshipsWritten
5	5

>>>
MATCH p = (a)-[r]-(b)
RETURN a.name, type(r),r, b.name

???????????????????????????????????????????????????????????
│"a.name"│"type(r)"│"r"                          │"b.name"│
???????????????????????????????????????????????????????????
│"Alice" │"SIMILAR"│{"score":1.0}                │"Carol" │
├────────┼─────────┼─────────────────────────────┼────────┤
│"Alice" │"SIMILAR"│{"score":1.0}                │"Carol" │
├────────┼─────────┼─────────────────────────────┼────────┤
│"Bob"   │"SIMILAR"│{"score":0.14285714285714285}│"Eve"   │
├────────┼─────────┼─────────────────────────────┼────────┤
│"Bob"   │"SIMILAR"│{"score":0.14285714285714285}│"Eve"   │
├────────┼─────────┼─────────────────────────────┼────────┤
│"Carol" │"SIMILAR"│{"score":1.0}                │"Alice" │
├────────┼─────────┼─────────────────────────────┼────────┤
│"Carol" │"SIMILAR"│{"score":1.0}                │"Alice" │
├────────┼─────────┼─────────────────────────────┼────────┤
│"Dave"  │"SIMILAR"│{"score":0.05}               │"Eve"   │
├────────┼─────────┼─────────────────────────────┼────────┤
│"Eve"   │"SIMILAR"│{"score":0.05}               │"Dave"  │
├────────┼─────────┼─────────────────────────────┼────────┤
│"Eve"   │"SIMILAR"│{"score":0.14285714285714285}│"Bob"   │
├────────┼─────────┼─────────────────────────────┼────────┤
│"Eve"   │"SIMILAR"│{"score":0.14285714285714285}│"Bob"   │
└────────┴─────────┴─────────────────────────────┴────────┘

-->SIMILAR 관계생성, score 속성 생성



Jaccard 유사성
====================================================================
세트 간의 유사성을 측정합니다. 
두 세트의 합집합 크기로 나눈 교차점 크기로 정의

>
RETURN gds.alpha.similarity.jaccard([1,2,3], [1,2,4,5]) AS similarity

>>
similarity
0.4

#배열의 길이가 달라도 가능...consine과 jaccard의 차이???

>
CREATE
  (french:Cuisine {name:'French'}),
  (italian:Cuisine {name:'Italian'}),
  (indian:Cuisine {name:'Indian'}),
  (lebanese:Cuisine {name:'Lebanese'}),
  (portuguese:Cuisine {name:'Portuguese'}),

  (zhen:Person {name: 'Zhen'}),
  (praveena:Person {name: 'Praveena'}),
  (michael:Person {name: 'Michael'}),
  (arya:Person {name: 'Arya'}),
  (karin:Person {name: 'Karin'}),

  (praveena)-[:LIKES]->(indian),
  (praveena)-[:LIKES]->(portuguese),

  (zhen)-[:LIKES]->(french),
  (zhen)-[:LIKES]->(indian),

  (michael)-[:LIKES]->(french),
  (michael)-[:LIKES]->(italian),
  (michael)-[:LIKES]->(indian),

  (arya)-[:LIKES]->(lebanese),
  (arya)-[:LIKES]->(italian),
  (arya)-[:LIKES]->(portuguese),

  (karin)-[:LIKES]->(lebanese),
  (karin)-[:LIKES]->(italian)

>>
Added 10 labels, created 10 nodes, set 10 properties, created 12 relationships, completed after 21 ms


>
MATCH (p1:Person {name: 'Karin'})-[:LIKES]->(cuisine1)
WITH p1, collect(id(cuisine1)) AS p1Cuisine
MATCH (p2:Person {name: "Arya"})-[:LIKES]->(cuisine2)
WITH p1, p1Cuisine, p2, collect(id(cuisine2)) AS p2Cuisine
RETURN p1.name AS from,
       p2.name AS to,
       gds.alpha.similarity.jaccard(p1Cuisine, p2Cuisine) AS similarity

>>
from	to	similarity
"Karin"	"Arya"	0.6666666666666666



>
MATCH (p1:Person {name: 'Karin'})-[:LIKES]->(cuisine1)
WITH p1, collect(id(cuisine1)) AS p1Cuisine
MATCH (p2:Person)-[:LIKES]->(cuisine2) WHERE p1 <> p2
WITH p1, p1Cuisine, p2, collect(id(cuisine2)) AS p2Cuisine
RETURN p1.name AS from,
       p2.name AS to,
       gds.alpha.similarity.jaccard(p1Cuisine, p2Cuisine) AS similarity
ORDER BY to, similarity DESC

>>
from	to	similarity
"Karin"	"Arya"	0.6666666666666666
"Karin"	"Michael"	0.25
"Karin"	"Praveena"	0.0
"Karin"	"Zhen"	0.0


코사인 유사성
=================================================
n 차원 공간에서 두 개의 n 차원 벡터 사이 각도의 코사인입니다 . 
두 벡터의 내적을 두 벡터의 길이 (또는 크기)의 곱으로 나눈 값입니다.

라이브러리에는 데이터 세트 간의 유사성을 계산하는 프로시저와 함수가 모두 포함되어 있습니다. 
이 함수는 적은 수의 집합 간의 유사성을 계산할 때 가장 잘 사용됩니다. 
프로시저는 계산을 병렬화하므로 더 큰 데이터 세트의 유사성을 계산하는 데 더 적합합니다.

>
RETURN gds.alpha.similarity.cosine([3,8,7,5,2,9], [10,8,6,6,4,5]) AS similarity

>>
similarity
0.863893562679159

->배열의 길이가 같을때만 사용, 다르면 짧은길에 맞춰서 진행

>
CREATE (french:Cuisine {name:'French'})
CREATE (italian:Cuisine {name:'Italian'})
CREATE (indian:Cuisine {name:'Indian'})
CREATE (lebanese:Cuisine {name:'Lebanese'})
CREATE (portuguese:Cuisine {name:'Portuguese'})
CREATE (british:Cuisine {name:'British'})
CREATE (mauritian:Cuisine {name:'Mauritian'})

CREATE (zhen:Person {name: "Zhen"})
CREATE (praveena:Person {name: "Praveena"})
CREATE (michael:Person {name: "Michael"})
CREATE (arya:Person {name: "Arya"})
CREATE (karin:Person {name: "Karin"})

CREATE (praveena)-[:LIKES {score: 9}]->(indian)
CREATE (praveena)-[:LIKES {score: 7}]->(portuguese)
CREATE (praveena)-[:LIKES {score: 8}]->(british)
CREATE (praveena)-[:LIKES {score: 1}]->(mauritian)

CREATE (zhen)-[:LIKES {score: 10}]->(french)
CREATE (zhen)-[:LIKES {score: 6}]->(indian)
CREATE (zhen)-[:LIKES {score: 2}]->(british)

CREATE (michael)-[:LIKES {score: 8}]->(french)
CREATE (michael)-[:LIKES {score: 7}]->(italian)
CREATE (michael)-[:LIKES {score: 9}]->(indian)
CREATE (michael)-[:LIKES {score: 3}]->(portuguese)

CREATE (arya)-[:LIKES {score: 10}]->(lebanese)
CREATE (arya)-[:LIKES {score: 10}]->(italian)
CREATE (arya)-[:LIKES {score: 7}]->(portuguese)
CREATE (arya)-[:LIKES {score: 9}]->(mauritian)

CREATE (karin)-[:LIKES {score: 9}]->(lebanese)
CREATE (karin)-[:LIKES {score: 7}]->(italian)
CREATE (karin)-[:LIKES {score: 10}]->(portuguese)

>>
Added 12 labels, created 12 nodes, set 30 properties, created 18 relationships, completed after 39 ms.


>
MATCH (p1:Person {name: 'Michael'})-[likes1:LIKES]->(cuisine)
MATCH (p2:Person {name: "Arya"})-[likes2:LIKES]->(cuisine)
RETURN p1.name AS from,
       p2.name AS to,
       gds.alpha.similarity.cosine(collect(likes1.score), collect(likes2.score)) AS similarity

>>
from	to	similarity
"Michael"	"Arya"	0.9788908326303921

>
MATCH (p1:Person {name: 'Michael'})-[likes1:LIKES]->(cuisine)
MATCH (p2:Person)-[likes2:LIKES]->(cuisine) WHERE p2 <> p1
RETURN p1.name AS from,
       p2.name AS to,
       gds.alpha.similarity.cosine(collect(likes1.score), collect(likes2.score)) AS similarity
ORDER BY similarity DESC

>>
from	to	similarity
"Michael"	"Arya"	0.9788908326303921
"Michael"	"Zhen"	0.9542262139256075
"Michael"	"Praveena"	0.9429903335828894
"Michael"	"Karin"	0.8498063272285821


5. 코사인 유사성 알고리즘 절차 예제
코사인 유사성 프로시저는 모든 항목 쌍 간의 유사성을 계산합니다. 
이것은 대칭 알고리즘입니다. 
즉, 항목 A와 항목 B의 유사성을 계산한 결과는 항목 B와 항목 A의 유사성을 계산 한 것과 같습니다. 
따라서 각 노드 쌍에 대한 점수를 한번 계산할 수 있습니다. 
우리는 항목의 유사성을 스스로 계산하지 않습니다.

코사인 유사성은 NULL이 아닌 차원에 대해서만 계산됩니다. 
절차는 모든 항목에 대해 동일한 길이 목록을받을 것으로 예상합니다. 
그렇지 않으면 긴 목록이 가장 짧은 목록의 길이로 잘립니다.

5.1. 흐름

>
MATCH (p:Person), (c:Cuisine)
OPTIONAL MATCH (p)-[likes:LIKES]->(c)
WITH {item:id(p), weights: collect(coalesce(likes.score, gds.util.NaN()))} AS userData
WITH collect(userData) AS data
CALL gds.alpha.similarity.cosine.stream({data: data})
YIELD item1, item2, count1, count2, similarity
RETURN gds.util.asNode(item1).name AS from, gds.util.asNode(item2).name AS to, similarity
ORDER BY similarity DESC

>>
from	to	similarity
"Praveena"	"Karin"	1.0
"Karin"	"Praveena"	1.0
"Michael"	"Arya"	0.9788908326303921
"Arya"	"Michael"	0.9788908326303921
"Arya"	"Karin"	0.9610904115204073
"Karin"	"Arya"	0.9610904115204073
"Zhen"	"Michael"	0.9542262139256075
"Michael"	"Zhen"	0.9542262139256075
"Praveena"	"Michael"	0.9429903335828895
"Michael"	"Praveena"	0.9429903335828895
"Zhen"	"Praveena"	0.9191450300180579
"Praveena"	"Zhen"	0.9191450300180579
"Karin"	"Michael"	0.8498063272285821
"Arya"	"Praveena"	0.7194014606174091
"Zhen"	"Arya"	0.0
