## 외부에서 접속 방법

* kibana의 bind 기본 설정은 localhost이므로 외부에서 접속이 불가능하다. 아래와 같이 `config/kibana.yml` 파일을 수정한다.
```
server.host = "0.0.0.0"
```

## kibana kill 방법

* ps 명령을 수행하면 kibana라는 이름의 프로세스가 존재하지 않는다. kibana 프로세스를 확인하려면 아래 명령 수행
```
$ ps -ef | grep '.*node/bin/node.*src/cli'
```

