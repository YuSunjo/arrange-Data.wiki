#### 컨테이너 나열 
* docker ps 
* docker ps --format 'table{{.Names}}\table{{.Image}}' 이런식으로 원하는 항목만 보는 것도 가능 
* docker ps -a

#### 도커의 생명 주기 
* docker create <컨테이너 이름>
* docker start -a <컨테이너 이름/아이디>   -a는 attatch  => -a가 없으면 실행하고 끝나버림  
==> docker run <컨테이너 이름/아이디> 

* docker stop <컨테이너 이름/아이디>   --gracefully하게 중지
* docker kill <컨테이너 이름/아이디> 

#### 중지된 컨테이너 삭제(실행중인 것은 삭제가 안됨)
* docker rm <아이디/이름>  
* docker rm 'docker ps -a -q'    -전체 삭제
* docker rmi <이미지id>  
* docker system prune     --한번에 이미지 네트워크 등 다 지워줌

#### exec - 실행중인 컨테이너에 명령어 전달
* docker exec <컨테이너 아이디>

#### 컨테이너가 하나 실행되고 있고 다른 터미널에서 실행되고 있는 컨테이너 서버에 접근
* -it   => it를 붙여줘야 명령어를 실행 한 후 계속 명령어를 적을 수 있다. 
*docker run redis   -- redis 서버 실행 
* docker exec -it <컨테이너 아이디> redis-cli   -- exec명령어로 redis 서버에 접근 

#### 다른 컨테이너 안의 shell에 접근
* docker exec -it <컨테이너 아이디> sh/bash...등 
* 나올때는 ctrl+d로 나올 수 있음 

#### Dockerfile (dockerfile -> docker client -> docker server -> create image) 전체적인 틀
* From baseImage           --베이스 이미지 명시
* RUN command              --추가적으로 필요한 파일들을 다운로드
* CMD ["executable"]       --컨테이너 시작시 실행 될 명령어 명시

#### docker build
* docker build ./  => 현재 디렉토리에서 Dockerfile을 찾아서 실행시켜줌 
* ==> 이미지 -> 임시컨테이너(새로운 명령어+ 새로운 파일 스냅샷) -> 새로운 이미지 생성

#### 기억하기 쉬운 docker 이름   -- 규칙( -t <나의 docker ID>/<저장소/프로젝트이름>: 버전) (ex:-t tnswh2023/hello:latest)
* docker build -t tnswh2023/hello:latest ./    --빌드해주고 
* docker run -it tnswh2023/hello               --실행시켜줌 

---------------------------------------실전-------------------------------------------------------------------------
#### Nodejs 관련 Dockerfile
* 





