# 2장. 솔라에 대해 알아보자.

* 이 장에서 알아볼 내용
  * Apache Solo 4.7 다운로드 및 설치
  * 솔라 서버 예제 시작하기
  * 정렬, 페이징 및 결과 형식 지정
  * Solritas 예제 검색 UI  살펴보기



친숙하지 않은 기술을 사용하기 시작할 때 불안감을 느끼는 것은 당연한 일이지만, Solr는 설치와 사용이 쉽게 설계 되었기 때문에 마음 편히 Solr를 사용할 수 있습니다. 빠르게 기초부터 시작하여 Solr 구성을 점진적으로 복잡하게 만들 수 있습니다. 예를 들어 Solr을 사용하면 큰 인덱스를 샤드 (shards)라는 작은 하위 집합으로 분할하고 복제본을 추가하여 쿼리를 처리 할 수 있도록 용량을 늘릴 수 있습니다. 그러나 스케일 이슈가 발생하기 전까지는 인덱스 샤딩이나 복제에 대해 걱정할 필요는 없습니다.

이 장의 읽고나면 컴퓨터에서 Solr을 실행하고, Solr을 시작 및 중지하는 방법과 웹 기반 관리 콘솔을 사용하는 방법을 알게될 것이며, Solr 홈, 코어 및 컬렉션과 같은 주요 Solr 용어에 대한 기본적인 이해를 하게 될 것이다.

```
Solr 4 와 SolrCloud라는 이름은 무엇일까?
SolrCloud에 대해 들어 보았을 수도 있고, Solr4와 SolrCloud의 차이점이 무엇인지 궁금해 할 수도 있습니다. 기술적으로 SolrCloud는 Solr 4의 기능 하위 집합에 대한 코드 이름으로 Solr 서버의 내결함성이 뛰어난 클러스터의 확장을 수행하고, 구성을 쉽게 할 수 있습니다. SolrCloud는 Solr 4의 분산 설치를 구성하는 방법으로 생각하면 됩니다.
또한 SolrCloud는 Amazon EC2와 같은 클라우드 컴퓨팅 환경에서 Solr을 실행하는 것과 관계가 없지만 클라우드에서 Solr을 실행할 수는 있습니다. 우리는 이 이름의 "cloud"라는 부분이 탄력있는 확장성, 고가용성 및 클라우드 기반 서비스에서 기대할 수있는 사용 편의성을 제공하는 SolrCloud 요소 세트의 근본적인 목표를 반영한다고 생각합니다. 우리는 13장에서 SolrCloud에 대해 자세히 다룰 것입니다.
```

이제 아파치 웹 사이트에서 Solr을 다운로드하고 컴퓨터에 설치도록 합시다.



## 2.1 시작하기

Solr에 대해 알아보기 전에 먼저 로컬 컴퓨터에서 Solr을 실행해야합니다. Apache에서 Solr 4.7의 바이너리 배포판을 다운로드하고 압축 파일을 해제하는 것으로부터 시작합니다. 설치가 끝나면 예제 Solr 서버를 시작하고 웹 브라우저에서 Solr 관리 콘솔에 접속하여 실행 중인지 확인합니다. 이 과정에서 여러분이 선택한 OS의 명령행(command line)에서 간단한 명령을 실행하는 것이 익숙할 것이라고 가정합니다. Solr을 위한 GUI 설치 프로그램은 없지만, 프로세스가 너무 간단해서 필요가 없다는 것을 곧 알게 될 것입니다.



### 2.1.1 Solr 설치하기

Solr 설치는 바이너리 배포판 (.zip 또는 .tgz)을 다운로드하고 압축을 해제해야한다는 점에서 다소 잘못된 표현입니다. 먼저 필수 프로그램인 Java 1.6 이상 (J2SE 6)이 설치되어 있는지 확인하십시오. Java가 올바르게 설치되었는지 확인하려면 컴퓨터에 명령 행을 열고 다음을 입력하십시오.
         java --version
다음과 유사하게 출력이 되어야 합니다.

```
java version "1.6.0_24"
        JavaTM SE Runtime Environment (build 1.6.0_24-b07)
        Java HotSpotTM 64-Bit Server VM (build 19.1-b02, mixed mode)
```

Java를 설치하지 않은 경우 Oracle의 JVM (www.oracle.com/technetwork/java/javase/downloads/index.html)을 사용할 것을 추천합니다. Solr 서버가 Java를 필요로한다고해도, 애플리케이션에서 Java를 사용하여 Solr과 상호 작용해야한다는 것을 의미하지는 않습니다.

Solr와의 클라이언트 상호 작용은 HTTP를 통해 발생하므로 HTTP 클라이언트 라이브러리를 제공하는 모든 언어에서 사용할 수 있습니다. 또한 .NET, Python, Ruby, PHP 및 Java와 같은 널리 사용되는 언어에 대해 Solr에서는 여러 가지 오픈 소스 클라이언트 라이브러리를 사용할 수 있습니다.
Java가 설치되었다고 가정하고, 이제 Solr을 설치할 준비가 되었습니다. Apache는 Solr의 소스 및 바이너리 배포판을 제공합니다. 지금은 바이너리 배포판을 사용하는 설치 단계에 초점을 맞출 것이고, 12 장에서 소스로부터 Solr을 빌드하는 것을 다룹니다.

Solr의 최신 버전을 다운로드하려면, [Solr 홈페이지](http://lucene.apache.org/solr)로 이동해서 오른쪽의 Apache Solr 다운로드 버튼을 클릭하십시오. 그러면 Apache 다운로드를 위한 미러 사이트로 연결됩니다. 미러 사이트에서 최신 버전을 다운로드하여 기본 Apache 사이트에 과부하가 발생하지 않도록하는 것이 좋습니다. Windows를 사용하는 경우 solr-4.7.0.zip을 다운로드하십시오. Unix, Linux 또는 Mac OS X 사용자 인 경우 solr-4.7.0.tgz을 다운로드하십시오. 이 책의 모든 예제는 Solr 4.7.0을 기반으로하므로, Solr 4.7.0을 홈페이지에서 구할 수 없는 상태에서 예제를 따르기를 원한다면 http://archive.apache.org/dist/lucene/solr/4.7.0/에서 Apache Software Foundation의 Solr 4.7.0을 받을 수 있습니다.
다운로드 후 다운로드 한 파일을 컴퓨터의 변하지 않는 위치로 이동하십시오. Windows에서는 C:\root 디렉토리로 이동하거나 Linux에서는 /opt/solr/과 같은 위치를 선택할 수 있습니다. Windows 사용자의 경우 공백이 없는 디렉토리명으로 생성하는 것이 좋습니다. 즉, C:\Documents and Settings\ 또는 C:\Program Files\와 같은 디렉토리에 Solr를 생성하지 마십시오. Solr는 Java 기반 소프트웨어이기 때문에 공백이 포함 된 경로에 문제가 발생할 가능성이 있습니다.

Solr는 하나의 압축 파일에 자체 포함되어 있기 때문에 정식 설치 프로그램이 필요하지 않고, 압축 해제만하면 됩니다. 압축을 해제하면 모든 파일이 solr-4.7.0/ 디렉토리 아래에 생성됩니다. Windows에서는 기본적으로 지원하는 ZIP 압축 해제 또는 WinZip과 같은 도구를 사용할 수 있습니다. Unix, Linux 또는 Mac에서는 tar zxf solr-4.7.0.tgz를 실행하십시오. 그러면 그림 2.1과 같은 디렉토리 구조가 생성됩니다.
Solr 압축 파일을 해제한 위치 (.zip 또는 .tgz)는 $SOLR_INSTALL/로 이 책의 나머지 부분에서 참조합니다. Solr 홈은 다른 경로가 될 것이므로 Solr을 압축 해제한 최상위 디렉토리의 별칭으로 $SOLR_HOME/을 사용할 수 없기 때문에 이 이름을 사용합니다. Solr가 설치되었으므로 이제 시작할 준비가 되었습니다.



### 2.1.2 Solr 예제 서버 시작하기

Solr을 시작하려면 명령 행을 열고 다음을 입력하십시오.

```
cd $SOLR_INSTALL/example 
java -jar start.jar
```

$SOLR_INSTALL/은 Windows에서 C:\solr-4.7.0\과 같이 Solr 압축 파일의 압축을 푼 디렉토리를 나타내는 데 사용하는 별칭입니다. 위 명령은 Solr을 시작하는 것이 전부입니다.

![](https://github.com/YonghoChoi/develope-note/raw/master/images/solr_in_action/chap2_1.png)

초기화하는 동안 콘솔에 인쇄 된 일부 로그 메시지가 표시됩니다. 모두 정상적으로 작동하면 아래 또는 근처에 다음과 같은 로그 메시지가 표시됩니다.

```
3504 [main] INFO  org.eclipse.jetty.server.AbstractConnector  – Started
     SocketConnector@0.0.0.0:8983
```

**어떻게 된 일 일까요?**
뭔가 쉽게 이루어져서 어떤것이 수행되었는지 궁금할 것입니다. 컴퓨터에는 실행중인 Solr 4.7 버전이 있을 것입니다. 웹 브라우저에서 http://localhost:8983/solr의 Solr 관리 페이지에 접속하여 Solr가 올바르게 시작되었는지 확인할 수 있습니다. 그림 2.2는 Solr 관리 콘솔의 스크린 샷입니다. 잠시 시간을 내어 콘솔의 레이아웃 및 탐색 도구를 숙지하십시오.

![](https://github.com/YonghoChoi/develope-note/raw/master/images/solr_in_action/chap2_2.png)

그 뒤에서도 start.jar는 포트 8983에서 수신 대기중인 Jetty라는 Java 웹 서버를 시작했습니다. Solr은 Jetty에서 실행되는 웹 응용 프로그램입니다. 그림 2.3은 현재 컴퓨터에서 실행중인 것을 보여줍니다.

![](https://github.com/YonghoChoi/develope-note/raw/master/images/solr_in_action/chap2_3.png)



**문제 해결**
예제 서버를 시작할 때 크게 잘못되는 경우는 드뭅니다. 서버가 올바르게 시작되지 않으면 가장 일반적인 문제는 기본 포트 8983이 이미 다른 프로세스에서 사용되고 있다는 것입니다. 이 경우 java.net.Bind- Exception : Addressalreadyinuse와 같은 오류가 표시됩니다. Solr 바인딩 포트를 변경하면 쉽게 해결할 수 있습니다. 시작 명령을 변경하여 java -Djetty.port = 8080 -jar start.jar을 사용하여 Jetty가 바인드 할 다른 포트를 지정하십시오. 이 명령을 사용하여 Jetty는 8983 대신 8080 포트에 바인딩합니다.



```
Jetty vs Tomcat
Solr을 처음 배울 때는 Jetty를 사용할 것을 권합니다. 귀사에서 Tomcat 또는 Resin과 같은 다른 Java 웹 응용 프로그램 서버를 사용하는 경우에도 Solr WAR 파일을 배포 할 수 있습니다. 이 장에서 Solr에 대해 알게되었으므로 12 장에서 Solr WAR 파일을 배포하는 방법을 배우게 될 것입니다.
Solr는 Jetty를 사용하여 초기 설정 및 구성 프로세스를 간단하게 만듭니다. 그러나 이것이 Jetty가 실제 프로덕션 개발에 있어서 안좋은 선택임을 의미하지는 않습니다. 조직에 이미 표준 Java 웹 응용 프로그램 플랫폼이있는 경우 그것을 사용하면 됩니다. 그러나 선택의 여지가 있다면 Jetty를 사용해 보는 것이 좋습니다. 빠르고, 안정적이며, 성숙하며, 관리 및 사용자 지정이 쉽습니다. 실제로, Google은 App Engine에 Jetty를 사용합니다 (www.infoq.com/news/2009/08/google-chose-jetty/). 가장 까다로운 환경에서도 Solr을 실행하기 위한 견고한 플랫폼으로 Jetty에 큰 신뢰를 보냅니다!
```



**SOLR 중지**
로컬 작업의 경우 Solr를 시작한 콘솔 창에서 Ctrl-c를 눌러 Solr 서버를 종료 할 수 있습니다. 일반적으로 이것은 개발 및 테스트에 충분히 안전합니다. Jetty는 12 장에서 설명 할 서버를 중지시키는 더 안전한 메커니즘을 제공합니다.

이제 실행중인 서버가 있으므로 Solr가 설정 정보를 얻는 위치와 Lucene 색인을 관리하는 위치에 대해 잠시 알아봅시다. 시작한 예제 서버가 어떻게 구성되어 있는지 이해하고나면 응용 프로그램용 Solr 서버 설정을 하기 위한 준비가 되었을 때 도움이 될 것입니다.



### 2.1.3 Solr 홈 이해하기

Solr에서 코어는 일련의 설정 파일, Lucene 색인 파일 및 Solr의 트랜잭션 로그로 구성됩니다. Jetty에서 실행되는 하나의 Solr 서버는 여러 코어를 호스트 할 수 있습니다. 1 장에서 우리는 집을 위한 코어와 토지 목록을 위한 별도의 코어를 가진 부동산 검색 응용 프로그램을 설계했음을 상기하십시오. 인덱싱 된 데이터가 서로 다른 두 가지 인덱스 구조를 갖기 때문에 완전히 다른 두 개의 코어를 사용했습니다. 2.1.2 절에서 시작한 Solr 예제 서버에는 collection1이라는 단일 코어가 있습니다.
간단히 말하자면, Solr는 Collection이라는 용어도 사용합니다. Solr 클러스터의 컨텍스트에서 의미가있는 것은 단일 인덱스가 여러 서버에 분산되어 있다는 의미입니다. 결과적으로 Solr 코어가 현재 무엇인지 이해하는데 초점을 맞추는 것이 더 쉽다고 느낍니다. 우리는 SolrCloud를 다룰 때 13장에서 코어와 컬렉션의 특징에 대해 되짚어 볼 것입니다.

Solr home은 하나 이상의 코어를 캡슐화하는 디렉토리 구조로, 실제로 solr.xml이라는 구성 파일로 구성되었습니다. 그러나 Solr 4.4부터는 코어를 자동 발견 할 수 있으므로 solr.xml에서 코어를 정의 할 필요가 없습니다. 따라서 클라우드 모드에서 실행중인 Solr에만 적용되는 고급 옵션이 포함되어 있으므로 현재 예제 서버에 제공된 solr.xml 파일은 무시해도 됩니다. 또한 Solr은 애플리케이션에서 프로그래밍 방식으로 코어를 생성, 업데이트 및 삭제할 수있는 핵심 관리 API를 제공합니다. 핵심 관리 API에 대해서는 12 장에서 자세히 다룹니다.
지금 당장은 각 Solr 서버가 모든 코어를 포함하는 Solr 홈 디렉토리를 하나씩 가지고 있다는 것을 이해하는 것이 중요합니다. 전역 Java 시스템 등록 정보 solr.solr.home은 Solr 홈 디렉토리의 위치를 설정합니다. 그림 2.4는 예제 서버에 대한 기본 Solr 홈 solr의 디렉토리 목록을 보여줍니다.
우리는 4 장에서 solrconfig.xml이라는 코어의 주요 Solr 구성 파일에 대해 더 배우게 될 것 입니다. 또한 schema.xml은 문서와 쿼리에 대한 인덱스 구조와 텍스트 분석을 관리하는 주요 구성 파일이고, 이는 5장에서 모두 배우게 될 것입니다. 이제는 그림 2.4를 살펴보고 Solr 홈 디렉토리의 기본 구조를 이해하십시오.

예제 디렉토리에는 고급 기능을 탐색 할 수 있는 두 개의 다른 Solr 홈 디렉토리가 있습니다. 특히 example/example-DIH/ 디렉토리는 Solr의 DIH 기능을 학습하기위한 Solr 코어를 제공합니다. 또한 example/multicore/ 디렉토리는 다중 코어 구성의 예를 제공합니다. 이 기능에 대한 자세한 내용은이 책의 뒷부분에서 설명합니다. 지금은 색인에 문서를 추가하여 간단한 예제를 계속 진행할 것입니다. 2.2 절의 예제를 통해 작업해야합니다.

![](https://github.com/YonghoChoi/develope-note/raw/master/images/solr_in_action/chap2_4.png)



### 2.1.4 예제 문서 인덱싱

Solr을 처음 시작하면 색인에 document가 없습니다. 검색 할 데이터로 가득 찬 대기중인 서버입니다. 5 장에서 색인 생성에 대해 더 자세히 다룹니다. 이제는 Solr 색인에 예제 데이터를 가져와 몇 가지 쿼리를 시도해 볼 수 있도록 세부 사항을 자세히 살펴 보겠습니다. 새 명령 행 인터페이스를 열고 다음을 입력하십시오.

```
cd $SOLR_INSTALL/example/exampledocs
java -jar post.jar *.xml
```

아래와 같은 결과가 출력될 것입니다.:

```
SimplePostTool version 1.5
Posting files to base url http://localhost:8983/solr/update using content-
     type application/xml..
POSTing file gb18030-example.xml
POSTing file hd.xml
POSTing file ipod_other.xml
POSTing file ipod_video.xml
POSTing file manufacturers.xml
POSTing file mem.xml
POSTing file money.xml
POSTing file monitor.xml
POSTing file monitor2.xml
POSTing file mp500.xml
POSTing file sd500.xml
POSTing file solr.xml
POSTing file utf8-example.xml
POSTing file vidcard.xml
14 files indexed.
COMMITting Solr index changes to http://localhost:8983/solr/update..
```

post.jar 파일은 HTTP POST를 사용하여 XML 문서를 Solr에 보냅니다. 모든 문서가 Solr에 전송 된 후 post.jar 응용 프로그램은 Solr에서 예제 문서를 찾을 수 있도록 커밋을 실행합니다. 예제 문서가 성공적으로 추가되었는지 확인하려면 Solr 관리 콘솔의 쿼리 페이지 (http://localhost:8983/solr)로 이동하여 모든 문서 찾기 쿼리 (* : *)를 실행하십시오. Query 페이지로 이동하려면 왼쪽의 드롭 다운 상자에서 collection1을 선택해야합니다. 그림 2.5는 모든 문서 찾기 쿼리를 실행 한 후 표시되는 내용을 보여줍니다.
이 시점에서 몇 가지 예제 document에서 로드 된 Solr 인스턴스가 실행 중입니다.



## 2.2 검색이 모든 것을 의미합니다.

이제 Solr의 빛나는 모습을 볼 시간입니다. 의심의 여지없이 Solr의 강점은 강력한 쿼리 처리입니다. 이런 식으로 생각하십시오; 검색 엔진이 반환하는 결과가 유용하지 않거나 정확하지 않은 경우 검색 엔진의 확장성 또는 빠른 처리에 누가 관심을 갖겠습니까? 이 섹션에서는 솔라 (Solr) 쿼리 처리가 실제로 작동하는 것을 볼 수 있는데, 솔라가 왜 그렇게 강력한 검색 기술인지를 알 수 있습니다.
이 절 전반에 걸쳐 우리가 실행하는 각 쿼리와 Solr가 반환하는 document, 특히 결과에서 document의 순서 사이의 링크에 주의를 기울이십시오. 이렇게하면 곧 배우게 될 3장의 코어 검색 개념을 다루게 될 때 검색 엔진처럼 생각하게끔 도움을 줄 것입니다.



### 2.2.1 Solr의 쿼리 폼 탐색

이미 Solr의 쿼리 폼을 사용하여 모든 document 찾기 쿼리를 실행했습니다. Solr가 지원하는 쿼리 폼에 대한 이해를 얻으려면이 폼의 다른 기능들을 살펴보십시오. 그림 2.6은이 폼의 주요 부분에 대한 몇 가지 주석을 제공합니다. 잠시 시간을 내어 다이어그램의 각 주석을 읽어보십시오.

![](https://github.com/YonghoChoi/develope-note/raw/master/images/solr_in_action/chap2_5.png)

그림 2.6에서는 2.1.4 절에서 추가 한 예제 document 두 개를 반환하는 쿼리를 작성합니다. 폼을 채우고 자신의 환경에서 쿼리를 실행하십시오. Solr가 반환 한 두 개의 document가 의미가 있습니까? 표 2.1은 이 예제에서 사용하는 폼 필드의 개요를 제공합니다.
1 장 (1.2.3 절)에서 설명한 것처럼, 질의 처리와 같은 Solr의 핵심 서비스와의 모든 상호 작용은 HTTP 요청으로 수행됩니다. 쿼리 폼을 채울 때 HTTP GET 요청이 생성되어 Solr로 전송됩니다. 표 2.1에 표시된 폼 필드 이름은 HTTP GET 요청에서 Solr에 전달 된 매개 변수에 해당합니다. Listing 2.1에서는 그림 2.6에서 설명한 쿼리를 실행할 때 Solr에 전송 된 HTTP GET 요청을 보여 줍니다. 요청에는 매개 변수 사이에 줄 바꿈이 포함되지 않습니다. 이 매개 변수는 별도의 매개 변수를 더 쉽게 볼 수 있도록 여기에 포함되었습니다.

![](https://github.com/YonghoChoi/develope-note/raw/master/images/solr_in_action/chap2_6.png)



**테이블 2.1 그림 2.6의 쿼리 매개 변수 개요**

| 폼 필드  | 값                           | 설명                                       |
| ----- | --------------------------- | ---------------------------------------- |
| q     | iPod                        | 기본 쿼리 매개 변수. 문서는이 매개 변수의 용어와 유사 함으로 점수가 매겨집니다. |
| fq    | manu:Belkin                 | 필터 쿼리. 결과 집합을 이 필터와 일치하는 document로 제한하지만 채점에는 영향을 주지 않습니다. 이 예에서는 제조업체 필드가 Belkin과 동일한 결과를 필터링합니다. |
| sort  | price asc                   | 정렬 필드 및 정렬 순서를 지정합니다. 이 경우 가격 필드별로 정렬 된 결과가 오름차순 (오름차순)으로 표시되어 가장 낮은 가격의 document가 먼저 나열됩니다. |
| start | 0                           | 결과의 시작 페이지를 지정합니다. 이것이 첫 번째 요청이기 때문에 첫 번째 페이지에서 0 기반 색인을 사용하기를 원합니다. 시작은 다음 페이지로 넘어 가기 위해 페이지 크기만큼 증가해야합니다. |
| rows  | 10                          | 페이지 크기; 페이지 당 반환되는 결과의 수를 제한합니다 (이 경우 10). |
| fl    | name,price, features, score | 결과 집합의 각 document에 대해 반환 할 필드 목록입니다. 점수 필드는 쿼리에 대한 각 document의 관련성 점수를 유지하는 기본 제공 필드입니다. 이 예제에서와 같이 점수 필드가 명시 적으로 반환되도록 요청해야합니다. |
| df    | text                        | 검색 할 필드를 지정하지 않은 검색어의 기본 검색 필드입니다. text는 예제 서버의 catch-all 필드입니다. |
| wt    | xml                         | 응답 작성자 유형. 응답 형식을 결정합니다.                 |



![](https://github.com/YonghoChoi/develope-note/raw/master/images/solr_in_action/chap2_7.png)

```
더 많은 예제 쿼리를 찾고 계십니까?
7 장에서 좀 더 깊이있는 쿼리를 다룹니다. 그러나 오래 기다리지 않고 더 많은 쿼리를 보고 싶다면 Solr와 함께 제공되는 튜토리얼을 살펴 보는 것이 좋습니다. 웹 브라우저에서 $SOLR_INSTALL/docs/tutorial.html을 열면 2.1.4 절에서로드 한 예제 문서에 대한 추가 쿼리를 찾을 수 있습니다.
```

이 폼은 최종 사용자를 위해 설계되지 않았다고 할 필요는 없습니다. Solr는 개발자와 관리자가 HTTP 요청을 수동으로 공식화하지 않고도 쿼리를 보내거나 클라이언트 애플리케이션을 개발하여 Solr에 쿼리를 보낼 수 있도록 쿼리 형식을 제공합니다. 그러나 Solr 기반 응용 프로그램을 사용하면 UI 개발까지 담당하게 됩니다. 2.2.5 절에서 볼 수 있듯이 Solr은 멋진 검색 응용 프로그램을 프로토 타이핑 할 수 있도록 Solritas라는 사용자 정의 가능한 검색 UI를 제공합니다.

### 2.2.2 검색 할 때 Solr로부터 되돌아 오는 것

우리는 검색을 수행했을 때 Solr에 어떠한 것들이 보내 졌는지 보았습니다. 이제 결과로 어떤 것들이 돌아오는지 알아 보겠습니다. 이 섹션의 핵심은 Solr가 쿼리와 일치하는 document를 반환하고 Solr 클라이언트가 고품질 검색 환경을 제공하기 위해 처리 할 수 있는 추가 정보를 반환한다는 것입니다.