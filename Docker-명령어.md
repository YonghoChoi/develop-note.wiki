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