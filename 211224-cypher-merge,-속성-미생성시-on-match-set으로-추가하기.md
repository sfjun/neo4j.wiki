=사이퍼 병합
https://neo4j.com/developer/kb/understanding-how-merge-works/

== map 스타일 string 배열을 조회 후 분해
with ['{"a":42,"b":"foo","c":[1,2,3]}', '{"a":42,"b":"foo","c":[1,2,3]}'] as aa
unwind aa as cc //배열 항목별로 풀어 각개로 
with apoc.convert.fromJsonMap(cc) // string 타입을 map으로 convert
with collect(cc.a) // 배열로 합치기

apoc.convert.fromJsonMap('{"a":42,"b":"foo","c":[1,2,3]}'[,'json-path', '경로 옵션'])


== map 처리
노드의 속성이 모두 map 스타일이기 때문에 속성항목에 map을 설정하는것은 불가, [[]] 중첩 배열도 사용할수 없음
생성 map이 노드(관계) +=로 추가만 가능(노드,관계의 속성, 값의 형태로 직접 붙이는 거만 가능)
즉, 노드의 속성항목이 map의 key값으로 생성 가능 

----
with {수학:100, 영어:99, 국어:50} as grades
MATCH (student:Student{id:123})
MERGE (student)-[:EARNED]->(reportCard:ReportCard{term:'Spring2017'})
ON CREATE SET reportCard += grades
RETURN reportCard
----
>>
ReportCard
<id>	9
term	Spring2017
국어	50
수학	100
영어	99

== on match set 에서 변수 추가하기, coalesce 활용
on match set r.횟수 = r.횟수 + 1 의경우 r.횟수가 존재하지 않으면 작동 불가
r.횟수가 생성되지 않았을때 중간부터 시작하기??

----
merge (student:Student{id:456})
merge (spring:Term{name:'Spring2017'})
merge (class:Class{name:'Cypher101'})
merge (class)-[r:FOR_TERM]->(spring)
on match set r.횟수 = coalesce(r.횟수,0) + 1, r.업데이트= '고고2'
MERGE (student)-[:ENROLLED_IN]->(class)
----
횟수라 "0" 부터 시작하면 첫 매치때 부터 값을 바로 계산하여 default가 "1"인것 처럼 처리가 가능

문자열인 경우는
with 'aa' as aa
on match set r.리스트 = coalesce(r.횟수,aa) + ['bb'] , r.업데이트= '고고2'
로 찍어면 default가 ['aa', 'bb']로 찍혀서 자국이 남는 현상이 발생


== 기타
n.횟수 += 는 실행이 안됨, 모두 풀어서 사용 n.횟수 = n.횟수 + 1 처럼


----
MERGE는 무엇이며 어떻게 작동합니까?
이 MERGE절은 그래프에 패턴이 존재하는지 확인하고 없거나 일부만 존재할 경우전체 패턴을 생성

MERGE를 패턴에 대해 MATCH를 시도하고 일치하는 항목이 없으면 패턴을 생성하는 것으로 생각하는 것이 도움이 됩니다.

바운드 변수가 없는 MERGE는 중복 요소를 생성할 수 있습니다.
패턴이 이미 존재하지 않는 경우 패턴의 모든 새 요소가 생성됩니다. 

해당 학생이 이미 존재하거나 해당 클래스가 이미 존재하는 경우 중복 노드가 생성될 수 있습니다. 
주어진 속성에 대한 학생 또는 클래스 노드에 대한 고유 제약 조건이 있는 경우 오류가 발생합니다. 
그렇지 않으면 중복 노드가 생성되어 특히 초보 사용자의 경우 알림을 피할 수 있습니다.

바운드 변수가 있는 MERGE는 기존 그래프 요소를 재사용합니다.

MERGE (student:Student{id:123})
MERGE (class:Class{name:'Cypher101'})
MERGE (student)-[:ENROLLED_IN]->(class)

MATCH (student:Student{id:123})
MERGE (reportCard:ReportCard{term:'Spring2017'})
MERGE (student)-[:EARNED]->(reportCard)

MATCH (student:Student{id:123})
MERGE (student)-[:EARNED]->(reportCard:ReportCard{term:'Spring2017'})
student변수는 노드에 바인딩되어 있기 때문에 패턴을 생성해야 하는 경우 해당 노드가 사용되며, 
student모든 학생이 공유하는 것이 아니라 이를 위해 :ReportCard가 생성됩니다 .

MATCH (student:Student{id:123})
MERGE (student)-[:EARNED]->(:ReportCard{term:'Spring2017'})


MATCH (student:Student{id:123})
MATCH (spring:Term{name:'Spring2017'})
MATCH (class:Class{name:'Cypher101'})
MERGE (student)-[:ENROLLED_IN]->(class)-[:FOR_TERM]->(spring)

이것은 올바르게 보일 수 있으며 이러한 관계가 미리 존재하지 않을 때 올바르게 작동할 수 있지만 
패턴의 절반만 존재하는 여기에 불균형이 있으면 결국 중복 요소가 생성됩니다. 
쿼리가 한 학생이 아닌 여러 학생에 대해 실행된 경우 가장 분명합니다.

MATCH (student:Student{id:123})
MATCH (class:Class{name:'Cypher101'})-[:FOR_TERM]->(spring:Term{name:'Spring2017'})
MERGE (student)-[:ENROLLED_IN]->(class)

:FOR_TERM 관계가 이미 존재하는지 모르는 경우 학생, 수업 및 학기에 대해 MATCHing한 다음
 :FOR_TERM에 대해 MERGE를 수행한 다음 :ENROLLED_IN에 대해 MERGE를 수행하여 이를 더 세분화해야 합니다.

여기서 중요한 점은 더 긴 패턴의 MERGE는 일반적으로 피해야 한다는 것입니다. 
패턴의 일부가 존재하지만 전체 패턴이 아닌 경우 중복을 볼 수 있으므로 더 큰 패턴의 MERGE를 
더 작은 패턴의 개별 MERGE로 나누는 것을 고려하십시오.

MERGE 동작에 따라 SET 속성에 MERGE 후 ON MERGE 및 ON CREATE 사용

MATCH (student:Student{id:123})
MERGE (student)-[:EARNED]->(reportCard:ReportCard{term:'Spring2017'})
ON CREATE SET reportCard += {grades}

바인딩된 노드를 사용하지 않는 더 큰 패턴의 MERGE도 중복을 생성할 수 있습니다.

MERGE (class:Class{name:'Cypher101'})-[:FOR_TERM]->(spring:Term{name:'Spring2017'})
----
