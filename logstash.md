## filebeats

* filebeats는 file에 저장된 로그 데이터를 실시간으로 수집하여 logstash로 전달한다.
  * 파일이 추가되거나 변경되면 실시간으로 logstash에 반영한다.
* filebeat.yml 설정
  * 기본 설정으로 elasticsearch에 데이터를 바로 전달하게 되어 있는데 이를 logstash로 변경하기 위해 filebeat.yml 파일을 수정해야 한다.
  * 
* 실행
```
$ ./filebeat -e -c filebeat.yml
```