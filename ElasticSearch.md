## 외부에서 접속이 안될 때

* `config/elasticsearch.yml` 파일에 바인딩 설정
```
network.bind_host: 0.0.0.0
```

## vm.max_map_count 부족 오류

* 로그에 찍힌 오류메세지
```
max virtual memory areas vm.max_map_count [65530] is too low, increase to at least [262144]
```

* 설정되어 있는 vm.max_map_count 값 확인
```shell
$ sysctl vm.max_map_count
```

* vm.max_map_count 값 설정
```shell
$ sysctl -w vm.max_map_count=262144
```

* conf 파일로 설정
```shell
$ vi /etc/sysctl.conf
```
```shell
$ sysctl -p
```

* [elasticsearch 홈페이지 참고](https://www.elastic.co/guide/en/elasticsearch/reference/current/vm-max-map-count.html)