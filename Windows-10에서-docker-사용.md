* [bash 설치](http://www.howtogeek.com/249966/how-to-install-and-use-the-linux-bash-shell-on-windows-10/)
* [docker toolbox 설치](https://github.com/docker/toolbox/releases/tag/v1.12.5)
* [hyper-V 활성화](https://docs.docker.com/machine/drivers/hyper-v/)
  * 위 가이드 대로 따라 한 후 마지막으로 docker-machine create 명령을 수행한 뒤 출력되는 Command를 실행 시켜줘야 한다.
  * 이 때, 명령을 수행하는 터미널은 관리자 권한으로 실행되어야 한다.
  ```
  > @FOR /f "tokens=*" %i IN ('docker-machine env local') DO @%i
  ```
* windows에서는 기본적으로 docker toolbox와 compose를 사용할 때 /c/Users 와 같은 스타일의 경로를 사용할 수가 없다. 이를 사용하기 위해서는 환경변수에 `COMPOSE_CONVERT_WINDOWS_PATHS=1`을 설정해야 한다. ([참고](https://github.com/docker/compose/blob/master/CHANGELOG.md#190-2016-11-16))