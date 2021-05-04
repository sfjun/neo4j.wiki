경로 찾기 알고리즘

경로 찾기 알고리즘은 두 개 이상의 노드 사이의 최단 경로를 찾거나 경로의 가용성과 품질을 평가합니다

베타

Dijkstra 소스-타겟
Dijkstra 단일 소스
A*
엔의 알고리즘


알파

최소 중량 스패닝 트리
단일 소스 최단 경로
모든 쌍 최단 경로
무작위 걷기
폭 우선 검색
깊이 우선 검색



Dijkstra 소스-타겟
==================================================================
Dijkstra Shortest Path 알고리즘은 노드 간의 최단 경로를 계산합니다. 
이 알고리즘은 양의 관계 가중치가있는 가중치 그래프를 지원합니다. 
Dijkstra Source-Target 알고리즘은 소스와 대상 노드 사이의 최단 경로를 계산합니다. 

소스 노드에서 도달 가능한 모든 노드로의 모든 경로를 계산하기 위해 
Dijkstra Single-Source를 사용할 수 있습니다.


예)
>
CREATE (a:Location {name: 'A'}),
       (b:Location {name: 'B'}),
       (c:Location {name: 'C'}),
       (d:Location {name: 'D'}),
       (e:Location {name: 'E'}),
       (f:Location {name: 'F'}),
       (a)-[:ROAD {cost: 50}]->(b),
       (a)-[:ROAD {cost: 50}]->(c),
       (a)-[:ROAD {cost: 100}]->(d),
       (b)-[:ROAD {cost: 40}]->(d),
       (c)-[:ROAD {cost: 40}]->(d),
       (c)-[:ROAD {cost: 80}]->(e),
       (d)-[:ROAD {cost: 30}]->(e),
       (d)-[:ROAD {cost: 80}]->(f),
       (e)-[:ROAD {cost: 40}]->(f);

>>
Added 6 labels, created 6 nodes, set 15 properties, created 9 relationships, completed after 23 ms.

->도로는 길이가 다릅니다. 이러한 길이는 cost관계 속성으로 표시

>
CALL gds.graph.create(
    'myGraph',
    'Location',
    'ROAD',
    {
        relationshipProperties: 'cost'
    }
)

>>
	nodeProjection	relationshipProjection	graphName	nodeCount	relationshipCount	createMillis
{
  "Location": {
"properties": {

    },
"label": "Location"
  }
}
{
  "ROAD": {
"orientation": "NATURAL",
"aggregation": "DEFAULT",
"type": "ROAD",
"properties": {
"cost": {
"property": "cost",
"aggregation": "DEFAULT",
"defaultValue": null
      }
    }
  }
}
"myGraph"	6	9	160


3.1. 메모리 추정
>
MATCH (source:Location {name: 'A'}), (target:Location {name: 'F'})
CALL gds.beta.shortestPath.dijkstra.write.estimate('myGraph', {
    sourceNode: id(source),
    targetNode: id(target),
    relationshipWeightProperty: 'cost',
    writeRelationshipType: 'PATH'
})
YIELD nodeCount, relationshipCount, bytesMin, bytesMax, requiredMemory
RETURN nodeCount, relationshipCount, bytesMin, bytesMax, requiredMemory

>>
nodeCount	relationshipCount	bytesMin	bytesMax	requiredMemory
6	9	696	696	"696 Bytes"


3.2. 흐름
>
MATCH (source:Location {name: 'A'}), (target:Location {name: 'F'})
CALL gds.beta.shortestPath.dijkstra.stream('myGraph', {
    sourceNode: id(source),
    targetNode: id(target),
    relationshipWeightProperty: 'cost'
})
YIELD index, sourceNode, targetNode, totalCost, nodeIds, costs
RETURN
    index,
    gds.util.asNode(sourceNode).name AS sourceNodeName,
    gds.util.asNode(targetNode).name AS targetNodeName,
    totalCost,
    [nodeId IN nodeIds | gds.util.asNode(nodeId).name] AS nodeNames,
    costs
ORDER BY index

>>
index	sourceNodeName	targetNodeName	totalCost	nodeNames	costs
0	"A"	"F"	160.0	["A", "B", "D", "E", "F"]	[0.0, 50.0, 90.0, 120.0, 160.0]

3.3. 돌연변이
>
MATCH (source:Location {name: 'A'}), (target:Location {name: 'F'})
CALL gds.beta.shortestPath.dijkstra.mutate('myGraph', {
    sourceNode: id(source),
    targetNode: id(target),
    relationshipWeightProperty: 'cost',
    mutateRelationshipType: 'PATH'
})
YIELD relationshipsWritten
RETURN relationshipsWritten

>>
relationshipsWritten
1

3.4. 쓰다
>
MATCH (source:Location {name: 'A'}), (target:Location {name: 'F'})
CALL gds.beta.shortestPath.dijkstra.write('myGraph', {
    sourceNode: id(source),
    targetNode: id(target),
    relationshipWeightProperty: 'cost',
    writeRelationshipType: 'PATH',
    writeNodeIds: true,
    writeCosts: true
})
YIELD relationshipsWritten
RETURN relationshipsWritten

>>
Failed to invoke procedure `gds.beta.shortestPath.dijkstra.write`: Caused by: java.lang.UnsupportedOperationException


Dijkstra 단일 소스
==================================================================
Dijkstra 단일 소스 알고리즘은 소스 노드와 해당 노드에서 도달 할 수있는 모든 노드 사이의 최단 경로를 계산합니다.

예)
>
CREATE (a:Location {name: 'A'}),
       (b:Location {name: 'B'}),
       (c:Location {name: 'C'}),
       (d:Location {name: 'D'}),
       (e:Location {name: 'E'}),
       (f:Location {name: 'F'}),
       (a)-[:ROAD {cost: 50}]->(b),
       (a)-[:ROAD {cost: 50}]->(c),
       (a)-[:ROAD {cost: 100}]->(d),
       (b)-[:ROAD {cost: 40}]->(d),
       (c)-[:ROAD {cost: 40}]->(d),
       (c)-[:ROAD {cost: 80}]->(e),
       (d)-[:ROAD {cost: 30}]->(e),
       (d)-[:ROAD {cost: 80}]->(f),
       (e)-[:ROAD {cost: 40}]->(f);

>>
Added 6 labels, created 6 nodes, set 15 properties, created 9 relationships, completed after 52 ms.


>
CALL gds.graph.create(
    'myGraph',
    'Location',
    'ROAD',
    {
        relationshipProperties: 'cost'
    }
)

>>
nodeProjection	relationshipProjection	graphName	nodeCount	relationshipCount	createMillis
{
  "Location": {
"properties": {

    },
"label": "Location"
  }
}
{
  "ROAD": {
"orientation": "NATURAL",
"aggregation": "DEFAULT",
"type": "ROAD",
"properties": {
"cost": {
"property": "cost",
"aggregation": "DEFAULT",
"defaultValue": null
      }
    }
  }
}
"myGraph"	6	9	13


3.1. 메모리 추정
>
MATCH (source:Location {name: 'A'})
CALL gds.beta.allShortestPaths.dijkstra.write.estimate('myGraph', {
    sourceNode: id(source),
    relationshipWeightProperty: 'cost',
    writeRelationshipType: 'PATH'
})
YIELD nodeCount, relationshipCount, bytesMin, bytesMax, requiredMemory
RETURN nodeCount, relationshipCount, bytesMin, bytesMax, requiredMemory

>>
nodeCount	relationshipCount	bytesMin	bytesMax	requiredMemory
6	9	696	696	"696 Bytes"


3.2. 흐름
>
MATCH (source:Location {name: 'A'})
CALL gds.beta.allShortestPaths.dijkstra.stream('myGraph', {
    sourceNode: id(source),
    relationshipWeightProperty: 'cost'
})
YIELD index, sourceNode, targetNode, totalCost, nodeIds, costs
RETURN
    index,
    gds.util.asNode(sourceNode).name AS sourceNodeName,
    gds.util.asNode(targetNode).name AS targetNodeName,
    totalCost,
    [nodeId IN nodeIds | gds.util.asNode(nodeId).name] AS nodeNames,
    costs
ORDER BY index


>>
index	sourceNodeName	targetNodeName	totalCost	nodeNames	costs
0	"A"	"A"	0.0	["A"]	[0.0]
1	"A"	"B"	50.0	["A", "B"]	[0.0, 50.0]
2	"A"	"C"	50.0	["A", "C"]	[0.0, 50.0]
3	"A"	"D"	90.0	["A", "B", "D"]	[0.0, 50.0, 90.0]
4	"A"	"E"	120.0	["A", "B", "D", "E"]	[0.0, 50.0, 90.0, 120.0]
5	"A"	"F"	160.0	["A", "B", "D", "E", "F"]	[0.0, 50.0, 90.0, 120.0, 160.0]


3.3. 돌연변이
>
MATCH (source:Location {name: 'A'})
CALL gds.beta.allShortestPaths.dijkstra.mutate('myGraph', {
    sourceNode: id(source),
    relationshipWeightProperty: 'cost',
    mutateRelationshipType: 'PATH'
})
YIELD relationshipsWritten
RETURN relationshipsWritten


>>
relationshipsWritten
6


3.4. 쓰다
>
MATCH (source:Location {name: 'A'})
CALL gds.beta.allShortestPaths.dijkstra.write('myGraph', {
    sourceNode: id(source),
    relationshipWeightProperty: 'cost',
    writeRelationshipType: 'PATH',
    writeNodeIds: true,
    writeCosts: true
})
YIELD relationshipsWritten
RETURN relationshipsWritten

>>
Failed to invoke procedure `gds.beta.allShortestPaths.dijkstra.write`: Caused by: java.lang.UnsupportedOperationException


A*
===================================================================
두 노드 사이의 최단 경로를 계산합니다. 
A *는 휴리스틱 기능을 사용하여 그래프 순회를 안내하는 정보에 입각 한 검색 알고리즘입니다. 이 알고리즘은 양의 관계 가중치가있는 가중치 그래프를 지원합니다.

휴리스틱 함수는 구에있는 두 점 사이의 거리를 정의하는 haversine 거리입니다. 
여기서 구는 지구이고 점은 그래프의 노드에 저장된 지리 좌표입니다.

예)
>
CREATE (a:Station {name: 'Kings Cross',         latitude: 51.5308, longitude: -0.1238}),
       (b:Station {name: 'Euston',              latitude: 51.5282, longitude: -0.1337}),
       (c:Station {name: 'Camden Town',         latitude: 51.5392, longitude: -0.1426}),
       (d:Station {name: 'Mornington Crescent', latitude: 51.5342, longitude: -0.1387}),
       (e:Station {name: 'Kentish Town',        latitude: 51.5507, longitude: -0.1402}),
       (a)-[:CONNECTION {distance: 0.7}]->(b),
       (b)-[:CONNECTION {distance: 1.3}]->(c),
       (b)-[:CONNECTION {distance: 0.7}]->(d),
       (d)-[:CONNECTION {distance: 0.6}]->(c),
       (c)-[:CONNECTION {distance: 1.3}]->(e)

>>
Added 5 labels, created 5 nodes, set 20 properties, created 5 relationships, completed after 56 ms.


>
CALL gds.graph.create(
    'myGraph',
    'Station',
    'CONNECTION',
    {
        nodeProperties: ['latitude', 'longitude'],
        relationshipProperties: 'distance'
    }
)
>>
	nodeProjection	relationshipProjection	graphName	nodeCount	relationshipCount	createMillis
{
  "Station": {
"properties": {
"latitude": {
"property": "latitude",
"defaultValue": null
      },
"longitude": {
"property": "longitude",
"defaultValue": null
      }
    },
"label": "Station"
  }
}
{
  "CONNECTION": {
"orientation": "NATURAL",
"aggregation": "DEFAULT",
"type": "CONNECTION",
"properties": {
"distance": {
"property": "distance",
"aggregation": "DEFAULT",
"defaultValue": null
      }
    }
  }
}
"myGraph"	5	5	41



4.1. 메모리 추정
>
MATCH (source:Station {name: 'Kings Cross'}), (target:Station {name: 'Kentish Town'})
CALL gds.beta.shortestPath.astar.write.estimate('myGraph', {
    sourceNode: id(source),
    targetNode: id(target),
    latitudeProperty: 'latitude',
    longitudeProperty: 'longitude',
    writeRelationshipType: 'PATH'
})
YIELD nodeCount, relationshipCount, bytesMin, bytesMax, requiredMemory
RETURN nodeCount, relationshipCount, bytesMin, bytesMax, requiredMemory

>>
nodeCount	relationshipCount	bytesMin	bytesMax	requiredMemory
5	5	984	984	"984 Bytes"


4.2. 흐름
>
MATCH (source:Station {name: 'Kings Cross'}), (target:Station {name: 'Kentish Town'})
CALL gds.beta.shortestPath.astar.stream('myGraph', {
    sourceNode: id(source),
    targetNode: id(target),
    latitudeProperty: 'latitude',
    longitudeProperty: 'longitude',
    relationshipWeightProperty: 'distance'
})
YIELD index, sourceNode, targetNode, totalCost, nodeIds, costs
RETURN
    index,
    gds.util.asNode(sourceNode).name AS sourceNodeName,
    gds.util.asNode(targetNode).name AS targetNodeName,
    totalCost,
    [nodeId IN nodeIds | gds.util.asNode(nodeId).name] AS nodeNames,
    costs
ORDER BY index

>>
index	sourceNodeName	targetNodeName	totalCost	nodeNames	costs
0	"Kings Cross"	"Kentish Town"	3.3	["Kings Cross", "Euston", "Camden Town", "Kentish Town"]	[0.0, 0.7, 2.0, 3.3]



4.3. 돌연변이
>
MATCH (source:Station {name: 'Kings Cross'}), (target:Station {name: 'Kentish Town'})
CALL gds.beta.shortestPath.astar.mutate('myGraph', {
    sourceNode: id(source),
    targetNode: id(target),
    latitudeProperty: 'latitude',
    longitudeProperty: 'longitude',
    relationshipWeightProperty: 'distance',
    mutateRelationshipType: 'PATH'
})
YIELD relationshipsWritten
RETURN relationshipsWritten

>>
relationshipsWritten
1


4.4. 쓰다
>
MATCH (source:Station {name: 'Kings Cross'}), (target:Station {name: 'Kentish Town'})
CALL gds.beta.shortestPath.astar.write('myGraph', {
    sourceNode: id(source),
    targetNode: id(target),
    latitudeProperty: 'latitude',
    longitudeProperty: 'longitude',
    relationshipWeightProperty: 'distance',
    writeRelationshipType: 'PATH',
    writeNodeIds: true,
    writeCosts: true
})
YIELD relationshipsWritten
RETURN relationshipsWritten

>>
Failed to invoke procedure `gds.beta.shortestPath.astar.write`: Caused by: java.lang.UnsupportedOperationException




엔의 알고리즘
===================================================================
두 노드 사이의 최단 경로 수를 계산합니다. 
Yen의 k-Shortest Path 알고리즘이라고하며, 여기서 k는 계산할 최단 경로 수입니다. 
이 알고리즘은 양의 관계 가중치가있는 가중치 그래프를 지원합니다. 
또한 여러 최단 경로를 계산할 때 동일한 두 노드 간의 병렬 관계를 고려합니다.

k = 1알고리즘은 Dijkstra의 최단 경로 알고리즘 과 똑같이 작동하며 최단 경로 를 반환합니다. 
k = 2 의 경우 알고리즘은 동일한 소스와 대상 노드 사이의 최단 경로와 두 번째 최단 경로를 반환합니다. 
일반적으로의 k = n경우 알고리즘은 n총 비용 순서대로 발견되는 경로를 대부분 계산합니다 .

예)
>
CREATE (a:Location {name: 'A'}),
       (b:Location {name: 'B'}),
       (c:Location {name: 'C'}),
       (d:Location {name: 'D'}),
       (e:Location {name: 'E'}),
       (f:Location {name: 'F'}),
       (a)-[:ROAD {cost: 50}]->(b),
       (a)-[:ROAD {cost: 50}]->(c),
       (a)-[:ROAD {cost: 100}]->(d),
       (b)-[:ROAD {cost: 40}]->(d),
       (c)-[:ROAD {cost: 40}]->(d),
       (c)-[:ROAD {cost: 80}]->(e),
       (d)-[:ROAD {cost: 30}]->(e),
       (d)-[:ROAD {cost: 80}]->(f),
       (e)-[:ROAD {cost: 40}]->(f);


>>
Added 6 labels, created 6 nodes, set 15 properties, created 9 relationships, completed after 3 ms.


카테고리
>
CALL gds.graph.create(
    'myGraph',
    'Location',
    'ROAD',
    {
        relationshipProperties: 'cost'
    }
)

>>
	nodeProjection	relationshipProjection	graphName	nodeCount	relationshipCount	createMillis
{
  "Location": {
"properties": {

    },
"label": "Location"
  }
}
{
  "ROAD": {
"orientation": "NATURAL",
"aggregation": "DEFAULT",
"type": "ROAD",
"properties": {
"cost": {
"property": "cost",
"aggregation": "DEFAULT",
"defaultValue": null
      }
    }
  }
}
"myGraph"	6	9	12



3.1. 메모리 추정
>
MATCH (source:Location {name: 'A'}), (target:Location {name: 'F'})
CALL gds.beta.shortestPath.yens.write.estimate('myGraph', {
    sourceNode: id(source),
    targetNode: id(target),
    k: 3,
    relationshipWeightProperty: 'cost',
    writeRelationshipType: 'PATH'
})
YIELD nodeCount, relationshipCount, bytesMin, bytesMax, requiredMemory
RETURN nodeCount, relationshipCount, bytesMin, bytesMax, requiredMemory


>>
nodeCount	relationshipCount	bytesMin	bytesMax	requiredMemory
6	9	1008	1008	"1008 Bytes"


3.2. 흐름
>
MATCH (source:Location {name: 'A'}), (target:Location {name: 'F'})
CALL gds.beta.shortestPath.yens.stream('myGraph', {
    sourceNode: id(source),
    targetNode: id(target),
    k: 3,
    relationshipWeightProperty: 'cost'
})
YIELD index, sourceNode, targetNode, totalCost, nodeIds, costs
RETURN
    index,
    gds.util.asNode(sourceNode).name AS sourceNodeName,
    gds.util.asNode(targetNode).name AS targetNodeName,
    totalCost,
    [nodeId IN nodeIds | gds.util.asNode(nodeId).name] AS nodeNames,
    costs
ORDER BY index

>>
index	sourceNodeName	targetNodeName	totalCost	nodeNames	costs
0	"A"	"F"	160.0	["A", "B", "D", "E", "F"]	[0.0, 50.0, 90.0, 120.0, 160.0]
1	"A"	"F"	160.0	["A", "C", "D", "E", "F"]	[0.0, 50.0, 90.0, 120.0, 160.0]
2	"A"	"F"	170.0	["A", "B", "D", "F"]	[0.0, 50.0, 90.0, 170.0]


3.3. 돌연변이
>
MATCH (source:Location {name: 'A'}), (target:Location {name: 'F'})
CALL gds.beta.shortestPath.yens.mutate('myGraph', {
    sourceNode: id(source),
    targetNode: id(target),
    k: 3,
    relationshipWeightProperty: 'cost',
    mutateRelationshipType: 'PATH'
})
YIELD relationshipsWritten
RETURN relationshipsWritten

>>
relationshipsWritten
3


3.4. 쓰다
>
MATCH (source:Location {name: 'A'}), (target:Location {name: 'F'})
CALL gds.beta.shortestPath.yens.write('myGraph', {
    sourceNode: id(source),
    targetNode: id(target),
    k: 3,
    relationshipWeightProperty: 'cost',
    writeRelationshipType: 'PATH',
    writeNodeIds: true,
    writeCosts: true
})
YIELD relationshipsWritten
RETURN relationshipsWritten


>>
Failed to invoke procedure `gds.beta.shortestPath.yens.write`: Caused by: java.lang.UnsupportedOperationException



최소 중량 스패닝 트리
=====================================================================
MST (Minimum Weight Spanning Tree)는 주어진 노드에서 시작하여 
도달 할 수있는 모든 노드와 가능한 최소 가중치와 함께 노드를 연결하는 관계 집합을 찾습니다. 
Prim의 알고리즘은 가장 간단하고 가장 잘 알려진 최소 스패닝 트리 알고리즘 중 하나입니다. 
이 알고리즘의 K- 평균 변형은 그래프에서 클러스터를 감지하는 데 사용할 수 있습니다.




예)
>
CREATE (a:Place {id: 'A'}),
       (b:Place {id: 'B'}),
       (c:Place {id: 'C'}),
       (d:Place {id: 'D'}),
       (e:Place {id: 'E'}),
       (f:Place {id: 'F'}),
       (g:Place {id: 'G'}),
       (d)-[:LINK {cost:4}]->(b),
       (d)-[:LINK {cost:6}]->(e),
       (b)-[:LINK {cost:1}]->(a),
       (b)-[:LINK {cost:3}]->(c),
       (a)-[:LINK {cost:2}]->(c),
       (c)-[:LINK {cost:5}]->(e),
       (f)-[:LINK {cost:1}]->(g);

>>
Added 7 labels, created 7 nodes, set 14 properties, created 7 relationships, completed after 20 ms.



>
MATCH (n:Place {id: 'D'})
CALL gds.alpha.spanningTree.minimum.write({
  nodeProjection: 'Place',
  relationshipProjection: {
    LINK: {
      type: 'LINK',
      properties: 'cost',
      orientation: 'UNDIRECTED'
    }
  },
  startNodeId: id(n),
  relationshipWeightProperty: 'cost',
  writeProperty: 'MINST',
  weightWriteProperty: 'writeCost'
})
YIELD createMillis, computeMillis, writeMillis, effectiveNodeCount
RETURN createMillis, computeMillis, writeMillis, effectiveNodeCount;

>>
createMillis	computeMillis	writeMillis	effectiveNodeCount
10	3	71	5


>
MATCH path = (n:Place {id: 'D'})-[:MINST*]-()
WITH relationships(path) AS rels
UNWIND rels AS rel
WITH DISTINCT rel AS rel
RETURN startNode(rel).id AS source, endNode(rel).id AS destination, rel.writeCost AS cost


>>
source	destination	cost
"D"	"B"	4.0
"B"	"A"	1.0
"A"	"C"	2.0
"C"	"E"	5.0

>
MATCH (n:Place{id: 'D'})
CALL gds.alpha.spanningTree.maximum.write({
  nodeProjection: 'Place',
  relationshipProjection: {
    LINK: {
      type: 'LINK',
      properties: 'cost'
    }
  },
  startNodeId: id(n),
  relationshipWeightProperty: 'cost',
  writeProperty: 'MAXST',
  weightWriteProperty: 'writeCost'
})
YIELD createMillis, computeMillis, writeMillis, effectiveNodeCount
RETURN createMillis,computeMillis, writeMillis, effectiveNodeCount;

>>
Completed after 44 ms.
Completed after 41 ms.


5.1. K- 스패닝 트리
때때로 우리는 모든 노드에 걸쳐 있지 않은 그래프 내에서 더 작은 트리를 찾는 데 관심이 있기 때문에 스패닝 트리 결과의 크기를 제한하려고합니다. K-Spanning 트리 알고리즘은 k노드와 k − 1관계 가있는 트리를 반환합니다 .

샘플 그래프에는 5 개의 노드가 있습니다. 위의 MST를 실행했을 때 5 개 노드 모두를 포함하는 5 개 최소 스패닝 트리가 반환되었습니다. 를 설정하여 k=33 개의 노드를 포함하고 2 개의 관계가있는 3 개 최소 스패닝 트리를 반환하도록 정의합니다.

>
MATCH (n:Place{id: 'D'})
CALL gds.alpha.spanningTree.kmin.write({
  nodeProjection: 'Place',
  relationshipProjection: {
    LINK: {
      type: 'LINK',
      properties: 'cost'
    }
  },
  k: 3,
  startNodeId: id(n),
  relationshipWeightProperty: 'cost',
  writeProperty:'kminst'
})
YIELD createMillis, computeMillis, writeMillis, effectiveNodeCount
RETURN createMillis,computeMillis,writeMillis, effectiveNodeCount;

>>
╒══════════════╤═══════════════╤═════════════╤════════════════════╕
│"createMillis"│"computeMillis"│"writeMillis"│"effectiveNodeCount"│
╞══════════════╪═══════════════╪═════════════╪════════════════════╡
│13            │1              │17           │5                   │
└──────────────┴───────────────┴─────────────┴────────────────────┘


>
MATCH (n:Place)
WITH n.id AS Place, n.kminst AS Partition, count(*) AS count
WHERE count = 3
RETURN Place, Partition

>>
(no changes, no records)


단일 소스 최단 경로, SSSP (Single Source Shortest Path) 알고리즘
=====================================================================
알고리즘은 노드에서 그래프의 다른 모든 노드까지의 최단 (가중) 경로를 계산합니다.

예)
>
CREATE (a:Loc {name: "A"}),
       (b:Loc {name: "B"}),
       (c:Loc {name: "C"}),
       (d:Loc {name: "D"}),
       (e:Loc {name: "E"}),
       (f:Loc {name: "F"}),
       (a)-[:ROAD {cost: 50}]->(b),
       (a)-[:ROAD {cost: 50}]->(c),
       (a)-[:ROAD {cost: 100}]->(d),
       (b)-[:ROAD {cost: 40}]->(d),
       (c)-[:ROAD {cost: 40}]->(d),
       (c)-[:ROAD {cost: 80}]->(e),
       (d)-[:ROAD {cost: 30}]->(e),
       (d)-[:ROAD {cost: 80}]->(f),
       (e)-[:ROAD {cost: 40}]->(f);

>>
Added 6 labels, created 6 nodes, set 15 properties, created 9 relationships, completed after 28 ms.


5.1. 델타 스테핑 알고리즘
>
MATCH (n:Loc {name: 'A'})
CALL gds.alpha.shortestPath.deltaStepping.stream({
  nodeProjection: 'Loc',
  relationshipProjection: {
    ROAD: {
      type: 'ROAD',
      properties: 'cost'
    }
  },
  startNode: n,
  relationshipWeightProperty: 'cost',
  delta: 3.0
})
YIELD nodeId, distance
RETURN gds.util.asNode(nodeId).name AS Name, distance AS Cost

>>
Name	Cost
"C"	50.0
"D"	90.0
"E"	120.0
"A"	0.0
"B"	50.0
"F"	160.0

>
MATCH (n:Loc {name: 'A'})
CALL gds.alpha.shortestPath.deltaStepping.write({
  nodeProjection: 'Loc',
  relationshipProjection: {
    ROAD: {
      type: 'ROAD',
      properties: 'cost'
    }
  },
  startNode: n,
  relationshipWeightProperty: 'cost',
  delta: 3.0,
  writeProperty: 'sssp'
})
YIELD nodeCount
RETURN nodeCount

>>
nodeCount
6


5.1.1. 사이퍼 투영
>
MATCH (start:Loc {name: 'A'})
CALL gds.alpha.shortestPath.deltaStepping.write({
  nodeQuery:'MATCH(n:Loc) WHERE not n.name = "C" RETURN id(n) AS id',
  relationshipQuery:'MATCH(n:Loc)-[r:ROAD]->(m:Loc) WHERE not (n.name = "C" OR m.name = "C")  RETURN id(n) AS source, id(m) AS target, r.cost AS weight',
  startNode: start,
  relationshipWeightProperty: 'weight',
  delta: 3.0,
  writeProperty: 'sssp'
})
YIELD nodeCount
RETURN nodeCount

>>
nodeCount
5


모든 쌍 최단 경로, APSP (All Pairs Shortest Path)
=======================================================================
모든 노드 쌍 사이의 최단 (가중) 경로를 계산합니다. 
이 알고리즘에는 그래프의 모든 노드 쌍에 대해 단일 소스 최단 경로 알고리즘을 호출하는 것보다
더 빠른 최적화 기능이 있습니다.

예)
>
CREATE (a:Loc {name: 'A'}),
       (b:Loc {name: 'B'}),
       (c:Loc {name: 'C'}),
       (d:Loc {name: 'D'}),
       (e:Loc {name: 'E'}),
       (f:Loc {name: 'F'}),
       (a)-[:ROAD {cost: 50}]->(b),
       (a)-[:ROAD {cost: 50}]->(c),
       (a)-[:ROAD {cost: 100}]->(d),
       (b)-[:ROAD {cost: 40}]->(d),
       (c)-[:ROAD {cost: 40}]->(d),
       (c)-[:ROAD {cost: 80}]->(e),
       (d)-[:ROAD {cost: 30}]->(e),
       (d)-[:ROAD {cost: 80}]->(f),
       (e)-[:ROAD {cost: 40}]->(f);

>>
Added 6 labels, created 6 nodes, set 15 properties, created 9 relationships, completed after 18 ms.


>
CALL gds.alpha.allShortestPaths.stream({
  nodeProjection: 'Loc',
  relationshipProjection: {
    ROAD: {
      type: 'ROAD',
      properties: 'cost'
    }
  },
  relationshipWeightProperty: 'cost'
})
YIELD sourceNodeId, targetNodeId, distance
WITH sourceNodeId, targetNodeId, distance
WHERE gds.util.isFinite(distance) = true

MATCH (source:Loc) WHERE id(source) = sourceNodeId
MATCH (target:Loc) WHERE id(target) = targetNodeId
WITH source, target, distance WHERE source <> target

RETURN source.name AS source, target.name AS target, distance
ORDER BY distance DESC, source ASC, target ASC
LIMIT 10

>>
source	target	distance
"A"	"F"	160.0
"A"	"E"	120.0
"B"	"F"	110.0
"C"	"F"	110.0
"A"	"D"	90.0
"B"	"E"	70.0
"C"	"E"	70.0
"D"	"F"	70.0
"A"	"B"	50.0
"A"	"C"	50.0

->현재로서는 단일 소스 최단 경로 만 관계로드를 무 방향으로 지원하지만 
Cypher로드를 사용하여이 문제를 해결할 수 있습니다. 
무 방향 그래프는 모든 관계의 역이 관계인 방향성 그래프 인 
양방향 그래프 로 나타낼 수 있습니다 .

>
CALL gds.alpha.allShortestPaths.stream({
  nodeQuery: 'MATCH (n:Loc) RETURN id(n) AS id',
  relationshipQuery: 'MATCH (n:Loc)-[r:ROAD]-(p:Loc) RETURN id(n) AS source, id(p) AS target, r.cost AS cost',
  relationshipWeightProperty: 'cost'
})
YIELD sourceNodeId, targetNodeId, distance
WITH sourceNodeId, targetNodeId, distance
WHERE gds.util.isFinite(distance) = true

MATCH (source:Loc) WHERE id(source) = sourceNodeId
MATCH (target:Loc) WHERE id(target) = targetNodeId
WITH source, target, distance WHERE source <> target

RETURN source.name AS source, target.name AS target, distance
ORDER BY distance DESC, source ASC, target ASC
LIMIT 10

>>
source	target	distance
"A"	"F"	160.0
"F"	"A"	160.0
"A"	"E"	120.0
"E"	"A"	120.0
"B"	"F"	110.0
"C"	"F"	110.0
"F"	"B"	110.0
"F"	"C"	110.0
"A"	"D"	90.0
"D"	"A"	90.0


무작위 걷기
=====================================================================
Random Walk는 그래프에서 임의의 경로를 제공하는 알고리즘

무작위 걷기는 한 노드에서 시작하여 무작위로 또는 제공된 확률 분포를 기반으로 
탐색 할 이웃을 선택한 다음 해당 노드에서 동일한 작업을 수행하여 결과 경로를 목록에 
유지하는 것을 의미합니다. 
술 취한 사람이 도시를 횡단하는 것과 비슷합니다.



예)
>
CREATE (home:Page {name: 'Home'}),
       (about:Page {name: 'About'}),
       (product:Page {name: 'Product'}),
       (links:Page {name: 'Links'}),
       (a:Page {name: 'Site A'}),
       (b:Page {name: 'Site B'}),
       (c:Page {name: 'Site C'}),
       (d:Page {name: 'Site D'}),

       (home)-[:LINKS]->(about),
       (about)-[:LINKS]->(home),
       (product)-[:LINKS]->(home),
       (home)-[:LINKS]->(product),
       (links)-[:LINKS]->(home),
       (home)-[:LINKS]->(links),
       (links)-[:LINKS]->(a),
       (a)-[:LINKS]->(home),
       (links)-[:LINKS]->(b),
       (b)-[:LINKS]->(home),
       (links)-[:LINKS]->(c),
       (c)-[:LINKS]->(home),
       (links)-[:LINKS]->(d),
       (d)-[:LINKS]->(home)


>>
Added 8 labels, created 8 nodes, set 8 properties, created 14 relationships, completed after 28 ms.


>
MATCH (home:Page {name: 'Home'})
CALL gds.alpha.randomWalk.stream({
  nodeProjection: '*',
  relationshipProjection: {
    LINKS: {
      type: 'LINKS',
      orientation: 'UNDIRECTED'
    }
  },
  start: id(home),
  steps: 3,
  walks: 1
})
YIELD nodeIds
UNWIND nodeIds AS nodeId
RETURN gds.util.asNode(nodeId).name AS page

>>
page
"Home"
"Site D"
"Links"
"Site C"

6. 사이퍼 투영
>
MATCH (home:Page {name: 'Home'})
CALL gds.alpha.randomWalk.stream({
  nodeQuery: 'MATCH (p:Page) RETURN id(p) AS id',
  relationshipQuery: 'MATCH (p1:Page)-[:LINKS]->(p2:Page) RETURN id(p1) AS source, id(p2) AS target',
  start: id(home),
  steps: 5,
  walks: 1
})
YIELD nodeIds
UNWIND nodeIds AS nodeId
RETURN gds.util.asNode(nodeId).name AS page

>>
page
"Home"
"Product"
"Home"
"Product"
"Home"
"Links"
	


폭 우선 검색,  Breadth First Search 
====================================================================
시작 노드가 거리가 증가하는 순서로 노드를 방문하는 그래프 순회 알고리즘
이 알고리즘은 검색된 노드를 찾을 가능성이 거리에 따라 감소 할 때 검색에 유용합니다. 
여러 대상 노드 중 하나에 도달하거나, 최대 깊이에 도달하거나, 지정된 순회 관계 비용 예산을 소진하거나, 
전체 그래프를 순회하는 것에 따라 순회에 대해 여러 종료 조건이 지원됩니다.

예)
>
CREATE
       (nA:Node {tag: 'a'}),
       (nB:Node {tag: 'b'}),
       (nC:Node {tag: 'c'}),
       (nD:Node {tag: 'd'}),
       (nE:Node {tag: 'e'}),

       (nA)-[:REL {cost: 8.0}]->(nB),
       (nA)-[:REL {cost: 9.0}]->(nC),
       (nB)-[:REL {cost: 1.0}]->(nE),
       (nC)-[:REL {cost: 5.0}]->(nD)

>>
Added 5 labels, created 5 nodes, set 9 properties, created 4 relationships, completed after 22 ms.


카테고리 저장
>
CALL gds.graph.create('myGraph', 'Node', 'REL', { relationshipProperties: 'cost' })

>>
nodeProjection	relationshipProjection	graphName	nodeCount	relationshipCount	createMillis
{
  "Node": {
"properties": {

    },
"label": "Node"
  }
}
{
  "REL": {
"orientation": "NATURAL",
"aggregation": "DEFAULT",
"type": "REL",
"properties": {
"cost": {
"property": "cost",
"aggregation": "DEFAULT",
"defaultValue": null
      }
    }
  }
}
"myGraph"	5	4	10


>
MATCH (a:Node{tag:'a'})
WITH id(a) AS startNode
CALL gds.alpha.bfs.stream('myGraph', {startNode: startNode})
YIELD path
UNWIND [ n in nodes(path) | n.tag ] AS tags
RETURN tags
ORDER BY tags

>>
tags
"a"
"b"
"c"
"d"
"e"

->조기 종료 옵션이 지정되지 않았기 때문에 순회 중에 전체 그래프를 방문합니다.

>
MATCH (a:Node{tag:'a'}), (d:Node{tag:'d'}), (e:Node{tag:'e'})
WITH id(a) AS startNode, [id(d), id(e)] AS targetNodes
CALL gds.alpha.bfs.stream('myGraph', {startNode: startNode, targetNodes: targetNodes})
YIELD path
UNWIND [ n in nodes(path) | n.tag ] AS tags
RETURN tags
ORDER BY tags

>>
tags
"a"
"b"
"c"
"e"

->????

>
MATCH (a:Node{tag:'a'})
WITH id(a) AS startNode
CALL gds.alpha.bfs.stream('myGraph', {startNode: startNode, maxDepth: 1})
YIELD path
UNWIND [ n in nodes(path) | n.tag ] AS tags
RETURN tags
ORDER BY tags

>>
tags
"a"
"b"
"c"

깊이 우선 검색
====================================================================
주어진 노드에서 시작하여 역 추적 전에 각 분기를 따라 가능한 한 멀리 탐색하는 그래프 순회입니다 .
예를 들어 먼 거리에서 대상 노드를 찾고 임의 경로를 탐색하는 데 성공할 확률이 높은 경우 
Breath First Search보다 선호 될 수 있습니다

예)
>
CREATE
       (nA:Node {tag: 'a'}),
       (nB:Node {tag: 'b'}),
       (nC:Node {tag: 'c'}),
       (nD:Node {tag: 'd'}),
       (nE:Node {tag: 'e'}),

       (nA)-[:REL {cost: 8.0}]->(nB),
       (nA)-[:REL {cost: 9.0}]->(nC),
       (nB)-[:REL {cost: 1.0}]->(nE),
       (nC)-[:REL {cost: 5.0}]->(nD)

>>
Added 5 labels, created 5 nodes, set 9 properties, created 4 relationships, completed after 2 ms.

>
CALL gds.graph.create('myGraph', 'Node', 'REL', { relationshipProperties: 'cost' })

>>
nodeProjection	relationshipProjection	graphName	nodeCount	relationshipCount	createMillis
{
  "Node": {
"properties": {

    },
"label": "Node"
  }
}
{
  "REL": {
"orientation": "NATURAL",
"aggregation": "DEFAULT",
"type": "REL",
"properties": {
"cost": {
"property": "cost",
"aggregation": "DEFAULT",
"defaultValue": null
      }
    }
  }
}
"myGraph"	5	4	13


>
MATCH (a:Node{tag:'a'})
WITH id(a) AS startNode
CALL gds.alpha.dfs.stream('myGraph', {startNode: startNode})
YIELD path
UNWIND [ n in nodes(path) | n.tag ] AS tags
RETURN tags
ORDER BY tags

>>
tags
"a"
"b"
"c"
"d"
"e"


>
MATCH (a:Node{tag:'a'}), (d:Node{tag:'d'}), (e:Node{tag:'e'})
WITH id(a) AS startNode, [id(d), id(e)] AS targetNodes
CALL gds.alpha.dfs.stream('myGraph', {startNode: startNode, targetNodes: targetNodes})
YIELD path
UNWIND [ n in nodes(path) | n.tag ] AS tags
RETURN tags
ORDER BY tags

>>
tags
"a"
"b"
"e"


>
MATCH (a:Node{tag:'a'})
WITH id(a) AS startNode
CALL gds.alpha.dfs.stream('myGraph', {startNode: startNode, maxDepth: 1})
YIELD path
UNWIND [ n in nodes(path) | n.tag ] AS tags
RETURN tags
ORDER BY tags

>>
tags
"a"
"b"
"c"
