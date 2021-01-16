https://search-guard.com/signals-elasticsearch-alerting/
홈> 리소스 허브> 블로그> 신호 경고 : 첫 번째 단계
신호 경고 : 첫 번째 단계

-----
https://community.neo4j.com/t/neo4j-install-service-where-to-set-java-home-path/15281/4

안녕,

내 서버 1.8과 11에 두 가지 버전의 Java가 있습니다 (다른 앱에는 1.8이 필요함)
neo4j.bat의 경우 java_home 삽입 행을 설정하기 만하면됩니다.

SET "JAVA_HOME=C:\Program Files\Java\jdk-11.0.4"

neo4j 설치 서비스를 관리하는 방법은 무엇입니까?
java_home을 어디에 설정해야합니까? Get-Java.ps1에서 $ javaPath = 'C : \ Program Files \ Java \ jdk-11.0.4'및 '$ javaCMD ='C : \ Program Files \ Java \ jdk-11.0.4 \ bin '을 시도했지만 아직 시도했습니다. 작동하지 않습니다. 이 파일의 '$ javaPath ='C : \ Program Files \ Java \ jdk-11.0.4 '에 대해서도 동일합니다.

---

당시 설정된 JAVA_HOME 환경 변수 값을 기반으로 서비스 생성시 한 번만 자동으로 설정되는 것 같습니다. 그 이후에는 JAVA_HOME이 서비스에서 무시됩니다 (하지만 분명히 CLI 실행에서 여전히 존중되고 있습니다.) Neo4j 명령).

처음에 Neo4j 서비스는 JAVA_HOME이 OpenJDK 14로 설정된 상태로 생성되었습니다.
그런 다음 다른 소프트웨어가 필요하기 때문에 Oracle JDK 1.8을 설치하고 JAVA_HOME을 설정했습니다.
ProcessExplorer에 따르면 Neo4j는 OpenJDK 14를 계속 사용했습니다.
내가하려고 <neo4j_home>\bin\neo4j uninstall-service한 것은 새로운 JAVA_HOME 설정 으로 실행 하는 것이지만 Neo4j와의 JRE 버전 호환성에 대해 불평하면서 나를 허용하지 않았습니다. 이것은 그 시점까지 서비스가 어떻게 든 보존 된 오래된 JAVA_HOME 설정을 사용하여 Neo4j를 시작했다는 추가 증거로 사용되었습니다.

따라서 올바른 단계 순서는 다음과 같습니다.

JAVA_HOME을 Neo4j 버전과 호환되는 것으로 알려진 JRE 위치로 임시 설정합니다
(시스템 전체 설정이 필요한지 아니면 세션 설정으로 충분한 지 확실하지 않습니다)
운영 <neo4j_home>\bin\neo4j uninstall-service
JAVA_HOME을 새 JRE 위치로 설정
<neo4j_home>\bin\neo4j install-serviceNeo4j 서비스를 다시 생성하기 위해 실행 하십시오.

JAVA_HOME 시스템 환경 변수를 다른 프로그램이 필요로하는 것으로 설정하십시오. 
Neo4j 서비스는이를 무시해야합니다.

추신 나는 neo4j.conf이것에 대한 설정을 찾을 수 없었습니다 . 이미 생성되고 테스트 된 시스템 서비스에 대한 JRE의 위치를 ​​변경할 수없는 것은 어리석은 사람들에 대한 의도적 인 보호 였을까요?