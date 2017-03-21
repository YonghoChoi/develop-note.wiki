* 주어진 문자열을 포함한 이미지 제거
```shell
$ docker rmi --force $(docker images | awk '$1 ~ /문자열/ { print $3 }')
```

* docker 명령어는 아니지만 apt-get update 수행시 상세한 정보 표시
```shell
$ apt-get -o Debug::pkgAcquire::Auth=true update
```

* 해당 컨테이너의 log 파일 위치 확인
```shell
$ docker inspect --format='{{.LogPath}}' $INSTANCE_ID
```

* 컨테이너 정보 중 필요한 정보만 추출
  * jq 패키지가 설치되어 있어야 함. (apt-get install jq)
```shell
$ docker inspect -f "{{json .Mounts}}" <컨테이너명> | jq .
```