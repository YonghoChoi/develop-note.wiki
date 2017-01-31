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

## 인덱스 패턴 설정 중 time-field name 드롭다운 메뉴가 비어있는 경우

1. Settings → Advanced.
2. metaFields 에서 수정 버튼을 눌러 "_timestamp"를 추가한 후 저장.
3. 다시 인덱스 패턴 설정 페이즈로 이동해보면 time-field 드롭다운 메뉴에 _timestamp가 추가되어있다.

