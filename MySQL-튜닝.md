어디서나 돌아갈 수 있도록 최저 사양에 맞춰서 설정이 되어 있다. 그냥 사용하면 성능에 큰 영향을 미치게 된다. 반드시 튜닝을 해야함. 구할 수 있다면 검증된 my.cnf 파일을 구하는 것이 가장 좋음. (커뮤니티 및 github에서 참고)

한대로 처리하려고 하면 안된다. 샤딩 필요. master는 최대한 한대로 두는 것이 좋다. master가 분산되면 연산이 복잡해진다.(join을 통해 결과를 얻어와야하는 경우가 늘어남.)

DB로 활용할 서버는 사양을 충분히 높게 사용해야 한다. (일반 서버의 최소 두배 정도) 데이터 마이그레이션을 해야하는 이슈가 있어서 적은 리소스로는 충분한 성능을 낼 수 없고 튜닝도 의미가 없어진다.

CPU 코어가 많아야하고 메모리도 높아야 한다(수십 기가). IO 성능도 좋아야 한다. CPU 클럭 수는 최대한 높아야하고 칩셋도 최신이어야 한다. 칩셋이 좋으면 좋을 수록 그와 함께 최신 아키텍처가 적용되므로 자동으로 성능이 향상된다.

메모리가 100기가 이상 올라가면 커널 튜닝이 필요할 수 있다. 클라우드의 경우에는 비싼 장비 쓰면 됨.

처음에는 그냥 돌려보고 하나씩 고쳐나가는 것이 좋음. 안좋은 상황을 먼저 봐야 어떤 튜닝을 통해 좋아졌는지를 체감할 수 있음. 다 고치고 하면 왜 나아졌는지 알 방법이 없음.

클라우드에서는 하이퍼바이저에서 막혀서 튜닝이 안먹힐 수 있다.

RDS 추천. 성능과 관리의 이슈가 있긴함. admin 권한을 막아놓은 부분들이 있고, 해당 사항들은 api로 제공.

## Tips

0. 벤치마크를 절대 믿지 마라.
1. RAM은 충분히!
2. 빠른 멀티코어 프로세서를 사용하라.
  * 32 코어정도로 하면 성능의 최대치를 활용할 수 있다. 그 이상은 크게 나아지지 않음.
  * 1코어에 2~4기가 정도로 메모리 산출. 32코어면 32*4GB 정도의 메모리 사용
  * hyper-threading을 활성화 시켜라. disable은 레이턴시가 중요한 경우. 그래도 활성화 시켰을 때의 이점이 더 많음.
3. 무조건 디스크는 좋은 걸로!
  * hdd < ssd < flash
  * 멤브레이크 (퓨전IO 대신)
4. 올바른 OS 선택
  * mysql이 개발된 환경이 linux. 그러므로 linux에 최적화 되어 있다.
  * 튜닝 포인트가 전부 linux에 맞춰져있다.
  * linux는 다양한 파일시스템을 선택할 수 있다.
5. OS 리소스 제한에 주의
  * 오픈 파일수, 유저 스레드 수는 최대치로.
  * 디폴트로 사용하게 되면 장애날 수 있음.
  * ulimit으로 최대치 설정
  * 윈도 서버의 경우 MaxUserPort가 지정되어 있어서 성능에 제한이 있음.
6. malloc 사용을 고려하라.
  * jemalloc
  * tcmalloc
  * 성능이 크게 좋아지지는 않음.
  * 경합이 많이 붙었을때 조금 해소해줄 수 있음.
  * 지속적인 스트레스에는 jemalloc이 도움이 될 수 있음.
7. CPU affinity 설정
  * CPU 코어와 메모리를 인터렉티브 하게 다 사용하겠다는 의미.
  * 누마 아키텍쳐    
8. 올바른 파일시스템을 선택하라.
  * 디비 서버의 파일시스템은 XFS가 절대적.
  * ext4도 성능이 나쁘진 않지만 XFS로 정착.
9. 마운트 옵션
  * 가장 중요! 디폴트로 설정할 경우 IO 성능이 좋지 않음.
  * ext4 (rw,noatime,nodiratime,nobarrier,data=ordered)
  * xfs (rw, noatime,nodiratime,nobarrier,logbufs=8,logbsize=32k)
  * 마운트 옵션 주기 전에 성능 측정 후 비교 필수
10. 최적의 I/O 스케쥴러를 선택하라.
  * deadline (대체적으로 많이 사용)
  * noop (SSD 또는 RAID 관련은 noop 추천)
  * 어떤 것으로 선택하든 크게 차이는 없음.
11. 배터리 체크
  * RAID 사용 시 배터리 여부 반드시 확인.
  * 이중화 반드시 필요.
12. 디스크 별로 부하 밸런싱
  * 하나의 디스크 사용은 좋지 않은 선택
  * 용도별로 분할하라.
  * 로그, 데이터 등을 하나의 디스크에 작성할 경우 성능에 악영향.
  * SSD를 사용한다면 같이 사용해도 크게 지장 없음.
13. Query Cache를 반드시 꺼라.
  * 쿼리 캐시 성능이 좋지 않음.
  * 싱글 스레드이기 때문에 bottleneck 발생.
  ```
  query_cache_type=0
  query_cache_size=0
  ```
14. Thread Pool을 사용하라.
  * oracle mysql은 enterprise 버전에서만 사용가능.
  * mariadb는 community 버전에서도 사용 가능.
  * 백업과 모니터링 기능을 위해 enterprise 사용을 권장.
15. table 캐싱을 설정하라.
  * 테이블을 읽을 때 캐싱.
  * 테이블 캐싱을 하면 락걸리는 현상이 현저히 줄어들지만 성능 향상이 크진 않음.

## keyword

* InnoDB
* QPS : query per seconds
  * 수천 QPS 이상의 성능이 나오긴 힘들다. 대부분 수백 ~ 수천 정도의 QPS
  * 피존?퓨전? io 사용하면 성능 향상됨.
  * 10만 동접의 트래픽이 엄청난 경우 피죤 io를 사용해야 함.
  *
* TPS : transaction per seconds
* TLB
* MMU

## 참고

### 사이트

* MySQL 퍼포먼스 블로그
* [percona](https://www.percona.com/blog)
* [레드헷 퍼포먼스 튜닝 가이드](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/pdf/Performance_Tuning_Guide/Red_Hat_Enterprise_Linux-7-Performance_Tuning_Guide-en-US.pdf)
* 델 퍼포먼스 튜닝 가이드
* [50가지 MySQL 성능 튜닝 팁](http://aadant.com/blog/wp-content/uploads/2013/09/50-Tips-for-Boosting-MySQL-Performance-CON2655.pdf)

### 책

* MySQL 성능 최적화
* Real MySQl/MariaDB