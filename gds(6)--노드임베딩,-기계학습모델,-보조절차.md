노드 임베딩
======================================================================
노드 임베딩 알고리즘은 그래프에서 노드의 저 차원 벡터 표현을 계산합니다. 
임베딩이라고도하는 이러한 벡터는 기계 학습에 사용할 수 있습니다. 
Neo4j Graph Data Science 라이브러리에는 다음 노드 임베딩 알고리즘이 포함되어 있습니다.


-생산 품질
FastRP

-베타
GraphSAGE

-알파
Node2Vec


빠른 랜덤 프로젝션
=======================================================================2.1. 임베딩 차원

임베딩 차원은 생성 된 벡터의 길이입니다. 치수가 클수록 정밀도가 높아지지만 작업 비용이 더 많이 듭니다.

예)
>
CREATE
  (dan:Person {name: 'Dan'}),
  (annie:Person {name: 'Annie'}),
  (matt:Person {name: 'Matt'}),
  (jeff:Person {name: 'Jeff'}),
  (brie:Person {name: 'Brie'}),
  (elsa:Person {name: 'Elsa'}),
  (john:Person {name: 'John'}),

  (dan)-[:KNOWS {weight: 1.0}]->(annie),
  (dan)-[:KNOWS {weight: 1.0}]->(matt),
  (annie)-[:KNOWS {weight: 1.0}]->(matt),
  (annie)-[:KNOWS {weight: 1.0}]->(jeff),
  (annie)-[:KNOWS {weight: 1.0}]->(brie),
  (matt)-[:KNOWS {weight: 3.5}]->(brie),
  (brie)-[:KNOWS {weight: 1.0}]->(elsa),
  (brie)-[:KNOWS {weight: 2.0}]->(jeff),
  (john)-[:KNOWS {weight: 1.0}]->(jeff);

>>
Added 7 labels, created 7 nodes, set 16 properties, created 9 relationships, completed after 21 ms.

다음 문은 네이티브 프로젝션을 사용하여 그래프를 만들고 'persons'라는 이름으로 그래프 카탈로그에 저장합니다.
>
CALL gds.graph.create(
  'persons',
  'Person',
  {
    KNOWS: {
      orientation: 'UNDIRECTED',
      properties: 'weight'
    }
})

>>
nodeProjection	relationshipProjection	graphName	nodeCount	relationshipCount	createMillis
{
  "Person": {
"properties": {

    },
"label": "Person"
  }
}
{
  "KNOWS": {
"orientation": "UNDIRECTED",
"aggregation": "DEFAULT",
"type": "KNOWS",
"properties": {
"weight": {
"property": "weight",
"aggregation": "DEFAULT",
"defaultValue": null
      }
    }
  }
}
"persons"	7	18	16


4.1. 메모리 추정

>
CALL gds.fastRP.stream.estimate('persons', {embeddingDimension: 128})
YIELD nodeCount, relationshipCount, bytesMin, bytesMax, requiredMemory

>>
nodeCount	relationshipCount	bytesMin	bytesMax	requiredMemory
7	18	11400	11400	"11400 Bytes"



4.2. 흐름
>
CALL gds.fastRP.stream('persons', { embeddingDimension: 4 })
YIELD nodeId, embedding

>>
nodeId	embedding
0	[-1.2751983404159546, 0.21852071583271027, -0.2411034107208252, 0.6367679238319397]
1	[-0.665760338306427, 0.21852071583271027, -0.00634390115737915, 0.7071067690849304]
3	[-0.9231767058372498, 0.0, -0.08190721273422241, 0.3365567624568939]
8	[-1.7582261562347412, 0.0, -0.4128386974334717, 0.5504148006439209]
9	[-1.6634745597839355, 0.07503005117177963, -0.4769730567932129, 0.7230527400970459]
10	[-1.5084067583084106, 0.07609459012746811, -0.07366889715194702, 0.6517629027366638]
11	[-1.111989974975586, 0.07618014514446259, 0.05980318784713745, 0.4884902834892273]



4.3. 통계	
>
CALL gds.fastRP.stats('persons', { embeddingDimension: 8 })
YIELD nodeCount

>>
nodeCount
7

4.4. 돌연변이
>
CALL gds.fastRP.mutate(
  'persons',
  {
    embeddingDimension: 8,
    mutateProperty: 'fastrp-embedding'
  }
)
YIELD nodePropertiesWritten


>>
nodePropertiesWritten
7


4.5. 쓰다
>
CALL gds.fastRP.write(
  'persons',
  {
    embeddingDimension: 8,
    writeProperty: 'fastrp-embedding'
  }
)
YIELD nodePropertiesWritten

>>
nodePropertiesWritten
7

>>
╒══════════════════════════════════════════════════════════════════════╕
│"n"                                                                   │
╞══════════════════════════════════════════════════════════════════════╡
│{"name":"Brie","fastrp-embedding":[-0.03618144989013672,-0.49537897109│
│98535,0.7397667169570923,0.8372765779495239,0.5883393287658691,-0.3490│
│3156757354736,-0.6539403200149536,0.9732648134231567]}                │
├──────────────────────────────────────────────────────────────────────┤
│{"name":"Elsa","fastrp-embedding":[0.1158493310213089,-0.5953590869903│
│564,0.5326999425888062,0.8112176656723022,0.5804926753044128,-0.337160│
│22968292236,-0.6688680648803711,0.6851702928543091]}                  │
├──────────────────────────────────────────────────────────────────────┤
│{"name":"John","fastrp-embedding":[-0.16230690479278564,-0.32079881429│
│67224,0.6120930314064026,0.8207988142967224,0.3285389244556427,-0.4497│
│8606700897217,-0.5541390180587769,0.7241860032081604]}                │
├──────────────────────────────────────────────────────────────────────┤
│{"name":"Dan","fastrp-embedding":[-0.10528114438056946,-0.504973948001│
│8616,0.7608966827392578,0.8816446661949158,0.4998311400413513,-0.29560│
│866951942444,-0.6849774122238159,1.1451225280761719]}                 │
├──────────────────────────────────────────────────────────────────────┤
│{"name":"Annie","fastrp-embedding":[-0.13079816102981567,-0.5320883393│
│287659,0.7755688428878784,1.0008307695388794,0.42761868238449097,-0.32│
│325565814971924,-0.734551727771759,1.0370428562164307]}               │
├──────────────────────────────────────────────────────────────────────┤
│{"name":"Matt","fastrp-embedding":[-0.13877634704113007,-0.60134243965│
│14893,0.708446741104126,0.9672388434410095,0.5535420179367065,-0.31167│
│38498210907,-0.7020245790481567,0.994364857673645]}                   │
├──────────────────────────────────────────────────────────────────────┤
│{"name":"Jeff","fastrp-embedding":[0.049307167530059814,-0.44053632020│
│95032,0.6217215657234192,0.8106750249862671,0.46994835138320923,-0.505│
│5227279663086,-0.7276935577392578,0.8154323101043701]}                │
└──────────────────────────────────────────────────────────────────────┘

4.6. 가중
>
CALL gds.fastRP.stream(
  'persons',
  {
    embeddingDimension: 4,
    relationshipWeightProperty: 'weight'
  }
)
YIELD nodeId, embedding

>>
nodeId	embedding
0	[-1.537736415863037, -1.0653808116912842, 0.0, 0.5259328484535217]
1	[-1.525486946105957, -0.9544091820716858, 0.0, 0.6241838932037354]
3	[-1.4469246864318848, -1.2187318801879883, 0.0, 0.4254310131072998]
8	[-1.5744023323059082, -1.0259747505187988, 0.0, 0.573319673538208]
9	[-1.6248676776885986, -0.9893407821655273, 0.0, 0.5752562284469604]
10	[-1.576817512512207, -0.9347786903381348, 0.0, 0.6355302333831787]
11	[-1.4404208660125732, -1.220788598060608, 0.0, 0.5175965428352356]


5. 확장 알고리즘 : 노드 속성 사용
확장 알고리즘 : 노드 속성 사용

대부분의 실제 그래프에는 노드 및 노드가 나타내는 정보에 대한 정보를 저장하는 노드 속성이 포함되어 있습니다. 
따라서 노드 속성을 피쳐로 처리하고 임베딩에 통합 할 수있는 임베딩 알고리즘이 유리할 수 있습니다.

확장 된 FastRP 알고리즘 (FastRPExtended)에는 ​​추가 구성 매개 변수 featureProperties및 propertyDimension. 전자에 지정된 각 노드 속성은 임의로 생성 된 dimension 벡터와 연결됩니다 

propertyDimension. 각 노드는 embeddingDimension두 부분을 연결하여 형성된 크기의 벡터로 초기화됩니다 . 
첫 번째 부분은 원래 알고리즘에서와 같이 형성되고 
두 번째 부분은 노드의 속성 값을 가중치로 사용하여 속성 벡터의 선형 조합입니다. . 

그런 다음 알고리즘은 원래 논리와 동일한 논리로 진행됩니다. 따라서 알고리즘은 embeddingDimension원래 알고리즘과 같은 크기의 배열을 출력합니다 . propertyDimension임베딩 의 마지막 좌표는 근처 노드의 속성 값에 대한 정보와 나머지 좌표 (embeddingDimension- propertyDimension그들 중) 근처의 노드 존재에 대한 정보를 캡처합니다.

다른 구성 매개 변수로서 propertyDimension최적의 성능을 위해 조정해야합니다. FastRPExtended를 사용하기위한 시작점으로 이전에 선택한 값을 유지하고 해당 값의 절반으로 embeddingDimension설정 propertyDimension하는 것이 좋습니다 . 선택에 영향을 미칠 수있는 다른 요인 propertyDimension은 노드 속성에 포함 된 귀중한 정보의 양, 즉 속성의 수와 속성이 얼마나 독립적인지, 속성이 당면한 문제와 얼마나 관련이 있는지 등입니다.



GraphSAGE
======================================================================
예)
CREATE
  // Persons
  (  dan:Person {name: 'Dan',   age: 20, heightAndWeight: [185, 75]}),
  (annie:Person {name: 'Annie', age: 12, heightAndWeight: [124, 42]}),
  ( matt:Person {name: 'Matt',  age: 67, heightAndWeight: [170, 80]}),
  ( jeff:Person {name: 'Jeff',  age: 45, heightAndWeight: [192, 85]}),
  ( brie:Person {name: 'Brie',  age: 27, heightAndWeight: [176, 57]}),
  ( elsa:Person {name: 'Elsa',  age: 32, heightAndWeight: [158, 55]}),
  ( john:Person {name: 'John',  age: 35, heightAndWeight: [172, 76]}),

  (dan)-[:KNOWS {relWeight: 1.0}]->(annie),
  (dan)-[:KNOWS {relWeight: 1.6}]->(matt),
  (annie)-[:KNOWS {relWeight: 0.1}]->(matt),
  (annie)-[:KNOWS {relWeight: 3.0}]->(jeff),
  (annie)-[:KNOWS {relWeight: 1.2}]->(brie),
  (matt)-[:KNOWS {relWeight: 10.0}]->(brie),
  (brie)-[:KNOWS {relWeight: 1.0}]->(elsa),
  (brie)-[:KNOWS {relWeight: 2.2}]->(jeff),
  (john)-[:KNOWS {relWeight: 5.0}]->(jeff)

>>
Added 7 labels, created 7 nodes, set 30 properties, created 9 relationships, completed after 38 ms


카테고리
>
CALL gds.graph.create(
  'persons',
  {
    Person: {
      label: 'Person',
      properties: ['age', 'heightAndWeight']
    }
  }, {
    KNOWS: {
      type: 'KNOWS',
      orientation: 'UNDIRECTED',
      properties: ['relWeight']
    }
})

>>
	nodeProjection	relationshipProjection	graphName	nodeCount	relationshipCount	createMillis
{
  "Person": {
"properties": {
"heightAndWeight": {
"property": "heightAndWeight",
"defaultValue": null
      },
"age": {
"property": "age",
"defaultValue": null
      }
    },
"label": "Person"
  }
}
{
  "KNOWS": {
"orientation": "UNDIRECTED",
"aggregation": "DEFAULT",
"type": "KNOWS",
"properties": {
"relWeight": {
"property": "relWeight",
"aggregation": "DEFAULT",
"defaultValue": null
      }
    }
  }
}
"persons"	7	18	8


2.1. 기차
>
CALL gds.beta.graphSage.train(
  'persons',
  {
    modelName: 'exampleTrainModel',
    featureProperties: ['age', 'heightAndWeight'],
    aggregator: 'mean',
    activationFunction: 'sigmoid',
    sampleSizes: [25, 10],
    degreeAsProperty: true
  }
)

>>
Failed to invoke procedure `gds.beta.graphSage.train`: Caused by: java.lang.IllegalStateException: Unknown ValueType LONG_ARRAY


2.2. 여러 노드 레이블로 학습

여러 레이블이있는 그래프에서 학습하는 방법을 설명합니다. 
서로 다른 레이블은 서로 다른 속성 집합을 가질 수 있습니다. 
이러한 그래프에서 실행하기 위해 GraphSAGE는 기능 속성이 공통 기능 공간에 투영되는 
다중 레이블 모드 에서 실행됩니다 . 따라서 모든 노드에는 투영 후 동일한 차원의 특징 벡터가 있습니다.


예)
>
CREATE
  (guitar:Instrument {name: 'Guitar', cost: 1337.0}),
  (synth:Instrument {name: 'Synthesizer', cost: 1337.0}),
  (bongos:Instrument {name: 'Bongos', cost: 42.0}),
  (trumpet:Instrument {name: 'Trumpet', cost: 1337.0}),

  (dan)-[:LIKES]->(guitar),
  (dan)-[:LIKES]->(synth),
  (dan)-[:LIKES]->(bongos),
  (annie)-[:LIKES]->(guitar),
  (annie)-[:LIKES]->(synth),
  (matt)-[:LIKES]->(bongos),
  (brie)-[:LIKES]->(guitar),
  (brie)-[:LIKES]->(synth),
  (brie)-[:LIKES]->(bongos),
  (john)-[:LIKES]->(trumpet)

>>
Added 4 labels, created 9 nodes, set 8 properties, created 10 relationships, completed after 15 ms.


>
CALL gds.graph.create(
  'persons_with_instruments',
  {
    Person: {
      label: 'Person',
      properties: ['age', 'heightAndWeight']
    },
    Instrument: {
      label: 'Instrument',
      properties: ['cost']
    }
  }, {
    KNOWS: {
      type: 'KNOWS',
      orientation: 'UNDIRECTED'
    },
    LIKES: {
      type: 'LIKES',
      orientation: 'UNDIRECTED'
    }
})

>>
Failed to invoke procedure `gds.graph.create`: Caused by: java.lang.IllegalStateException: Cannot infer type of property

->예시가 이상허다

Node2Vec
=====================================================================
Node2Vec은 그래프의 임의 걷기를 기반으로 노드의 벡터 표현을 계산하는 노드 임베딩 알고리즘입니다. 
이웃은 무작위 산책을 통해 샘플링됩니다. 
여러 무작위 이웃 샘플을 사용하여 알고리즘은 단일 은닉층 신경망을 훈련시킵니다. 
신경망은 다른 노드의 발생을 기반으로 한 노드가 걷기에서 발생할 가능성을 예측하도록 훈련되었습니다.

예)
>
CREATE (alice:Person {name: 'Alice'})
CREATE (bob:Person {name: 'Bob'})
CREATE (carol:Person {name: 'Carol'})
CREATE (dave:Person {name: 'Dave'})
CREATE (eve:Person {name: 'Eve'})
CREATE (guitar:Instrument {name: 'Guitar'})
CREATE (synth:Instrument {name: 'Synthesizer'})
CREATE (bongos:Instrument {name: 'Bongos'})
CREATE (trumpet:Instrument {name: 'Trumpet'})

CREATE (alice)-[:LIKES]->(guitar)
CREATE (alice)-[:LIKES]->(synth)
CREATE (alice)-[:LIKES]->(bongos)
CREATE (bob)-[:LIKES]->(guitar)
CREATE (bob)-[:LIKES]->(synth)
CREATE (carol)-[:LIKES]->(bongos)
CREATE (dave)-[:LIKES]->(guitar)
CREATE (dave)-[:LIKES]->(synth)
CREATE (dave)-[:LIKES]->(bongos);

>>
Added 9 labels, created 9 nodes, set 9 properties, created 9 relationships, completed after 22 ms.


카테고리 등록
>
CALL gds.graph.create('myGraph', ['Person', 'Instrument'], 'LIKES');

>>
	nodeProjection	relationshipProjection	graphName	nodeCount	relationshipCount	createMillis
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

    }
  }
}
"myGraph"	9	9	9


>
CALL gds.alpha.node2vec.stream('myGraph', {embeddingDimension: 2})

>>
nodeId	embedding
0	[0.9091084003448486, 0.6331048011779785]
1	[0.9425937533378601, 0.7256803512573242]
2	[-0.9616530537605286, 0.9079157710075378]
4	[0.21407589316368103, 0.1935839205980301]
5	[0.8411672711372375, -0.13213257491588593]
6	[-0.27336975932121277, -0.2904041111469269]
7	[-0.0962221622467041, 0.9885230660438538]
12	[-0.5265628695487976, -0.06478375941514969]
13	[0.9739304184913635, 0.3099650740623474]


기계 학습 모델
======================================================================
-알파
노드 분류
링크 예측


노드 분류
======================================================================
노드 분류는 그래프에 적용되는 일반적인 기계 학습 작업입니다. 
모델을 학습하여 노드가 속한 클래스를 학습합니다. 
Neo4j GDS는 그래프의 노드 속성 (기능)을 기반으로 지도 머신 러닝 모델을 훈련하여 보이지 않거나 
미래의 노드가 속하는 클래스를 예측합니다.

예)
>
CREATE
  (:House {color: 'Gold', sizePerStory: [15.5, 23.6, 33.1], class: 0}),
  (:House {color: 'Red', sizePerStory: [15.5, 23.6, 100.0], class: 0}),
  (:House {color: 'Blue', sizePerStory: [11.3, 35.1, 22.0], class: 0}),
  (:House {color: 'Green', sizePerStory: [23.2, 55.1, 0.0], class: 1}),
  (:House {color: 'Gray', sizePerStory: [34.3, 24.0, 0.0],  class: 1}),
  (:House {color: 'Black', sizePerStory: [71.66, 55.0, 0.0], class: 1}),
  (:House {color: 'White', sizePerStory: [11.1, 111.0, 0.0], class: 1}),
  (:House {color: 'Teal', sizePerStory: [80.8, 0.0, 0.0], class: 2}),
  (:House {color: 'Beige', sizePerStory: [106.2, 0.0, 0.0], class: 2}),
  (:House {color: 'Magenta', sizePerStory: [99.9, 0.0, 0.0], class: 2}),
  (:House {color: 'Purple', sizePerStory: [56.5, 0.0, 0.0], class: 2}),
  (:UnknownHouse {color: 'Pink', sizePerStory: [23.2, 55.1, 56.1]}),
  (:UnknownHouse {color: 'Tan', sizePerStory: [22.32, 102.0, 0.0]}),
  (:UnknownHouse {color: 'Yellow', sizePerStory: [39.0, 0.0, 0.0]});

>>
Added 14 labels, created 14 nodes, set 39 properties, completed after 42 ms.



카테고리 등록
>
CALL gds.graph.create('myGraph', {
    House: { properties: ['sizePerStory', 'class'] },
    UnknownHouse: { properties: 'sizePerStory' }
  },
  '*'
)

>>
	nodeProjection	relationshipProjection	graphName	nodeCount	relationshipCount	createMillis
{
  "UnknownHouse": {
"properties": {
"sizePerStory": {
"property": "sizePerStory",
"defaultValue": null
      }
    },
"label": "UnknownHouse"
  },
  "House": {
"properties": {
"class": {
"property": "class",
"defaultValue": null
      },
"sizePerStory": {
"property": "sizePerStory",
"defaultValue": null
      }
    },
"label": "House"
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
"myGraph"	14	0	10


3.1. 기차
>
CALL gds.alpha.ml.nodeClassification.train('myGraph', {
  nodeLabels: ['House'],
  modelName: 'nc-model',
  featureProperties: ['sizePerStory'],
  targetProperty: 'class',
  randomSeed: 2,
  holdoutFraction: 0.2,
  validationFolds: 5,
  metrics: [ 'F1_WEIGHTED' ],
  params: [
    {penalty: 0.0625},
    {penalty: 0.5},
    {penalty: 1.0},
    {penalty: 4.0}
  ]
}) YIELD modelInfo
RETURN
  modelInfo.bestParameters AS winningModel,
  modelInfo.metrics.F1_WEIGHTED.outerTrain AS trainGraphScore,
  modelInfo.metrics.F1_WEIGHTED.test AS testGraphScore

>>
winningModel	trainGraphScore	testGraphScore
{
  "penalty": 0.0625
}
0.9999999912121211	0.9999999850000002

3.2. 돌연변이
>
CALL gds.alpha.ml.nodeClassification.predict.mutate('myGraph', {
  nodeLabels: ['House', 'UnknownHouse'],
  modelName: 'nc-model',
  mutateProperty: 'predicted_class',
  predictedProbabilityProperty: 'predicted_probability'
}) YIELD nodePropertiesWritten

>>
nodePropertiesWritten
28



>
CALL gds.graph.streamNodeProperties(
  'myGraph', ['predicted_probability', 'predicted_class'], ['UnknownHouse']
) YIELD nodeId, nodeProperty, propertyValue
RETURN gds.util.asNode(nodeId).color AS classifiedHouse, nodeProperty, propertyValue
  ORDER BY classifiedHouse, nodeProperty

>>
classifiedHouse	nodeProperty	propertyValue
"Pink"	"predicted_class"	0
"Pink"	"predicted_probability"	[0.986645568621778, 0.013116563787869878, 0.0002378675903521462]
"Tan"	"predicted_class"	1
"Tan"	"predicted_probability"	[0.01749164563726577, 0.9824922482993588, 0.000016106063375625875]
"Yellow"	"predicted_class"	2
"Yellow"	"predicted_probability"	[0.03856341136590063, 0.16350471177895193, 0.7979318768551473]


링크 예측
===========================================================================================
예)

>
CREATE
  (alice:Person {name: 'Alice', numberOfPosts: 38}),
  (michael:Person {name: 'Michael', numberOfPosts: 67}),
  (karin:Person {name: 'Karin', numberOfPosts: 30}),
  (chris:Person {name: 'Chris', numberOfPosts: 132}),
  (will:Person {name: 'Will', numberOfPosts: 6}),
  (mark:Person {name: 'Mark', numberOfPosts: 32}),
  (greg:Person {name: 'Greg', numberOfPosts: 29}),
  (veselin:Person {name: 'Veselin', numberOfPosts: 3}),

  (alice)-[:KNOWS]->(michael),
  (michael)-[:KNOWS]->(karin),
  (michael)-[:KNOWS]->(chris),
  (michael)-[:KNOWS]->(greg),
  (will)-[:KNOWS]->(michael),
  (will)-[:KNOWS]->(chris),
  (mark)-[:KNOWS]->(michael),
  (mark)-[:KNOWS]->(will),
  (greg)-[:KNOWS]->(chris),
  (veselin)-[:KNOWS]->(chris),
  (karin)-[:KNOWS]->(veselin),
  (chris)-[:KNOWS]->(karin);

>>
Added 8 labels, created 8 nodes, set 16 properties, created 12 relationships, completed after 22 ms.


카테고리 등록
>
CALL gds.graph.create(
  'myGraph',
  {
    Person: {
      properties: ['numberOfPosts']
    }
  },
  {
    KNOWS: {
      orientation: 'UNDIRECTED'
    }
  }
)

>>
nodeProjection	relationshipProjection	graphName	nodeCount	relationshipCount	createMillis
{
  "Person": {
"properties": {
"numberOfPosts": {
"property": "numberOfPosts",
"defaultValue": null
      }
    },
"label": "Person"
  }
}
{
  "KNOWS": {
"orientation": "UNDIRECTED",
"aggregation": "DEFAULT",
"type": "KNOWS",
"properties": {

    }
  }
}
"myGraph"	8	24	8


3.1. 기차
먼저 테스트 / 훈련 분할을 수행해야합니다. 
이를 위해 우리는 gds.alpha.ml.splitRelationships절차를 사용할 것입니다 . 
테스트 그래프를 생성하기 위해 하나의 분할을 수행합니다.

>
CALL gds.alpha.ml.splitRelationships.mutate('myGraph', {
  relationshipTypes: ['KNOWS'],
  remainingRelationshipType: 'KNOWS_REMAINING',
  holdoutRelationshipType: 'KNOWS_TESTGRAPH',
  holdoutFraction: 0.2
}) YIELD relationshipsWritten


>>
relationshipsWritten
22

다음으로 기차 그래프를 만들 것입니다.

>
CALL gds.alpha.ml.splitRelationships.mutate('myGraph', {
  relationshipTypes: ['KNOWS_REMAINING'],
  remainingRelationshipType: 'KNOWS_IGNORED_FOR_TRAINING',
  holdoutRelationshipType: 'KNOWS_TRAINGRAPH',
  holdoutFraction: 0.2
}) YIELD relationshipsWritten


>>
relationshipsWritten
19

링크 예측 모델 훈련
>
CALL gds.alpha.ml.linkPrediction.train('myGraph', {
  trainRelationshipType: 'KNOWS_TRAINGRAPH',
  testRelationshipType: 'KNOWS_TESTGRAPH',
  modelName: 'lp-numberOfPosts-model',
  featureProperties: ['numberOfPosts'],
  validationFolds: 5,
  classRatio: 1.33,
  randomSeed: 2,
  params: [
    {penalty: 0.5, maxIterations: 1000},
    {penalty: 1.0, maxIterations: 1000},
    {penalty: 0.0, maxIterations: 1000}
  ]
}) YIELD modelInfo
RETURN
  modelInfo.bestParameters AS winningModel,
  modelInfo.metrics.AUCPR.outerTrain AS trainGraphScore,
  modelInfo.metrics.AUCPR.test AS testGraphScore

>>
winningModel	trainGraphScore	testGraphScore
{
  "maxIterations": 1000,
  "penalty": 0.5
}
1.0	1.0


3.2. 돌연변이
>
CALL gds.alpha.ml.linkPrediction.predict.mutate('myGraph', {
  relationshipTypes: ['KNOWS'],
  modelName: 'lp-numberOfPosts-model',
  mutateRelationshipType: 'KNOWS_PREDICTED',
  topN: 5,
  threshold: 0.45
}) YIELD relationshipsWritten

>>
relationshipsWritten
10


예측 된 관계를 분석하기 위해 Neo4j에 다시 작성합니다.
>
CALL gds.graph.writeRelationship('myGraph', 'KNOWS_PREDICTED', 'probability')
YIELD relationshipsWritten, propertiesWritten

>>
relationshipsWritten	propertiesWritten
10	10


보조 절차
===========================================================================================

그래프생성
===========================================================================================
경로 축소

Collapse Path 알고리즘은 순회의 시작 노드와 끝 노드 사이의 관계를 생성 할 수있는 순회 알고리즘입니다


예)
>
CREATE
  (Dan:Person),
  (Annie:Person),
  (Matt:Person),
  (Jeff:Person),

  (Guitar:Instrument),
  (Flute:Instrument),

  (Dan)-[:PLAYS]->(Guitar),
  (Annie)-[:PLAYS]->(Guitar),

  (Matt)-[:PLAYS]->(Flute),
  (Jeff)-[:PLAYS]->(Flute)

>>
Added 6 labels, created 6 nodes, created 4 relationships, completed after 10 ms.

>
CALL gds.graph.create(
  'persons',
  ['Person', 'Instrument'],
  {
    PLAYS: {
      type: 'PLAYS',
      orientation: 'NATURAL'
    },
    PLAYED_BY: {
      type: 'PLAYS',
      orientation: 'REVERSE'
    }
})

>>
	nodeProjection	relationshipProjection	graphName	nodeCount	relationshipCount	createMillis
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
  "PLAYS": {
"orientation": "NATURAL",
"aggregation": "DEFAULT",
"type": "PLAYS",
"properties": {

    }
  },
  "PLAYED_BY": {
"orientation": "REVERSE",
"aggregation": "DEFAULT",
"type": "PLAYS",
"properties": {

    }
  }
}
"persons"	6	8	12


>
CALL gds.alpha.collapsePath.mutate(
  'persons',
  {
    relationshipTypes: ['PLAYS', 'PLAYED_BY'],
    allowSelfLoops: false,
    mutateRelationshipType: 'PLAYS_SAME_INSTRUMENT'
  }
) YIELD relationshipsWritten

>>
relationshipsWritten
4

>
CREATE
  (Dan:Person),
  (Annie:Person),
  (Matt:Person),
  (Jeff:Person),

  (Guitar:Instrument),
  (Flute:Instrument),

  (Dan)-[:PLAYS_SAME_INSTRUMENT]->(Annie),
  (Annie)-[:PLAYS_SAME_INSTRUMENT]->(Dan),

  (Matt)-[:PLAYS_SAME_INSTRUMENT]->(Jeff),
  (Jeff)-[:PLAYS_SAME_INSTRUMENT]->(Matt)

>>
Added 6 labels, created 6 nodes, created 4 relationships, completed after 11 ms.

->마지막 콤마 제거


하나의 핫 인코딩
===========================================================================================
>
RETURN gds.alpha.ml.oneHotEncoding(['Chinese', 'Indian', 'Italian'], ['Italian']) AS embedding

>>
embedding
[0, 0, 1]


예)
>
CREATE (french:Cuisine {name:'French'}),
       (italian:Cuisine {name:'Italian'}),
       (indian:Cuisine {name:'Indian'}),

       (zhen:Person {name: "Zhen"}),
       (praveena:Person {name: "Praveena"}),
       (michael:Person {name: "Michael"}),
       (arya:Person {name: "Arya"}),

       (praveena)-[:LIKES]->(indian),
       (zhen)-[:LIKES]->(french),
       (michael)-[:LIKES]->(french),
       (michael)-[:LIKES]->(italian)


>>
Added 7 labels, created 7 nodes, set 7 properties, created 4 relationships, completed after 11 ms.


다음은 각 사용자와 그들이 좋아하는 요리 유형에 대해 하나의 핫 인코딩을 반환합니다.
>
MATCH (cuisine:Cuisine)
WITH cuisine
  ORDER BY cuisine.name
WITH collect(cuisine) AS cuisines
MATCH (p:Person)
RETURN p.name AS name, gds.alpha.ml.oneHotEncoding(cuisines, [(p)-[:LIKES]->(cuisine) | cuisine]) AS embedding
  ORDER BY name


>>
name	embedding
"Arya"	[0, 0, 0]
"Michael"	[1, 0, 1]
"Praveena"	[0, 1, 0]
"Zhen"	[1, 0, 0]

관계 분할
===========================================================================================
예)
>
CREATE
    (n0:Label),
    (n1:Label),
    (n2:Label),
    (n3:Label),
    (n4:Label),
    (n5:Label),

    (n0)-[:TYPE]->(n1),
    (n1)-[:TYPE]->(n2),
    (n2)-[:TYPE]->(n3),
    (n3)-[:TYPE]->(n4),
    (n4)-[:TYPE]->(n5)

>>
Added 6 labels, created 6 nodes, created 5 relationships, completed after 10 ms.


카테고리
>
CALL gds.graph.create(
    'graph',
    'Label',
    { TYPE: { orientation: 'UNDIRECTED' } }
)

>>
	nodeProjection	relationshipProjection	graphName	nodeCount	relationshipCount	createMillis
{
  "Label": {
"properties": {

    },
"label": "Label"
  }
}
{
  "TYPE": {
"orientation": "UNDIRECTED",
"aggregation": "DEFAULT",
"type": "TYPE",
"properties": {

    }
  }
}
"graph"	6	10	6

>
CALL gds.alpha.ml.splitRelationships.mutate('graph', {
    holdoutRelationshipType: 'TYPE_HOLDOUT',
    remainingRelationshipType: 'TYPE_REMAINING',
    holdoutFraction: 0.2,
    randomSeed: 1337
}) YIELD relationshipsWritten

>>
relationshipsWritten
10


>
CREATE
    (n0:Label),
    (n1:Label),
    (n2:Label),
    (n3:Label),
    (n4:Label),
    (n5:Label),

    (n2)-[:TYPE_HOLDOUT { label: 0 }]->(n5), // negative, non-existing
    (n3)-[:TYPE_HOLDOUT { label: 1 }]->(n2), // positive, existing

    (n0)<-[:TYPE_REMAINING]-(n1),
    (n1)<-[:TYPE_REMAINING]-(n2),
    (n3)<-[:TYPE_REMAINING]-(n4),
    (n4)<-[:TYPE_REMAINING]-(n5),
    (n0)-[:TYPE_REMAINING]->(n1),
    (n1)-[:TYPE_REMAINING]->(n2),
    (n3)-[:TYPE_REMAINING]->(n4),
    (n4)-[:TYPE_REMAINING]->(n5)

