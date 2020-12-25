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
* FROM node:10
* RUN npm install
* CMD ["node", "server.js"]          
* ==> node관련 실행 할 때 위처럼만 적어주면 package.json이 없다고 나옴 => node base Image에는 package.json이 없기 때문에 

* FROM node:10
* COPY package.json ./             --로컬에 있는 package.json을 도커의 ./파일에 복사해준다.
* RUN npm install
* CMD ["node", "server.js"]     

* FROM node:10
* COPY ./ ./             --로컬에 있는 파일들을 도커의 ./파일에 복사해준다.
* RUN npm install
* CMD ["node", "server.js"]   
* ==> 이렇게 생성한 이미지로는 웹에서 접근이 불가능 ==> 포트맵핑이 필요함

* docker run -p 5000 : 8080 <이미지 이름>      5000: 로컬호스트 네트워크 8080: 컨테이너 안의 포트 (server.js의 포트)

* FROM node:10
* WORKDIR /usr/src/app   --루트 디렉토리가 너무 더러워지기 때문에 app을 위한 폴더를 따로 만들어줌
* COPY ./ ./         
* RUN npm install
* CMD ["node", "server.js"] 

#### 변경된 부분을 바로 바꿔주기    --이미지 빌드하고 코드가 바뀌면 이미지를 다시 빌드해야하는 문제가 있다. 
* FROM node:10
* WORKDIR /usr/src/app 
* COPY package.json ./         
* RUN npm install                           --package.json을 따로 해주는 이유: 종속성이 바뀌지 않았으면 다시 npm install 할 이유가 없다!!
* COPY ./ ./                                --소스코드를 변경해도 종속성 다운 받았던것은 그대로기 때문에 캐시로 가져다가 쓴다. 
* CMD ["node", "server.js"] 

#### docker volumes  -- 이전까지는 copy로 복사를 해왔으면 volume은 도커 컨테이너에서 로컬을 참조한다. 
* docker run -p 5000:8000 -v/usr/src/app/node_modules -v$(pwd):/usr/src/app <이미지아이디>   ==> usr/src/app은 WORKDIR 이랑 똑같게.
* -v/usr/src/app/node_modules   ==> 호스트 디렉토리에 node_modules가 없기에 컨테이너에 맵핑을 하지 말라고 하는 것
* 맥: -v$(pwd):/usr/src/app  윈도우: -v %cd%:/usr/src/app        ==> pwd 경로에 있는 디렉토리 혹은 파일을 /usr/src/app 경로에서 참조   

#### docker compose   ==> 다중 컨테이너간에 통신 할 수 있게 해줌   
#### docker-compose.yml    ==> 띄어쓰기 조심!!
<img src="https://user-images.githubusercontent.com/67853463/102890831-7434b700-44a0-11eb-8629-d2a7effef5be.png" width="300" height="300"/>

* docker-compose up           ==> 이미지가 없을 때 이미지를 빌드하고 컨테이너 시작 
* docker-compose up --bulid   ==> 이미지가 있든 없든 이미지를 빌드하고 컨테이너 시작  ==> 코드 수정하고 많이 사용
* docker-compose down
* docker-compose up -d --build

----------------------------------------docker로 react ------------------------------------------
[docker-react-app](https://github.com/YuSunjo/docker-react-app)
* docker를 쓰려면 build를 해놔야 한다. 
* Dockerfile.dev 와 Dockerfile로 나눠서 하는게 좋다. 
* Dockerfile.dev를 써서 docker build ./ 하면 애러남  => docker build -f Dockerfile.dev ./  로 줘야한다. 
* 실행
* docker build -f Dockerfile.dev -t tnswh2023/docker-react-app ./  
* docker run -it -p 3000:3000 tnswh2023/docker-react-app
#### volume으로 실행
* docker run -it -p 3000:3000 -v /usr/src/app/node_modules -v $(pwd):/usr/src/app tnswh2023/docker-react-app
* 문제점: 명령어가 너무 길다.
#### compose로 실행
* docker-compose.yml 파일 생성
<img src="https://user-images.githubusercontent.com/67853463/103124663-cf96bd00-46cb-11eb-8bc5-de66e61cfd94.png" width="150" height="150" />
<img src="https://user-images.githubusercontent.com/67853463/103125128-82b3e600-46cd-11eb-8258-b7fe525e15f5.png" width="300" height="300" />

* docker-compose up 으로 실행 

#### 도커환경에서 react test 
* docker run -it tnswh2023/docker-react-app npm run test   => 코드를 변경하면 바뀌지가 않음 ==> volume을 사용할 수 있게 compose에 추가
<img src="https://user-images.githubusercontent.com/67853463/103125515-a88dba80-46ce-11eb-882c-bfceb1f3f48b.png" width="150" height="150" />

#### nginx   -- 80번이 기본 포트
* 개발서버에는 개발에 도움을 주는 많은 기능들이 있음(무거움) - 운영서버 개발서버에서 필요없는 것들 버리고 운영서버에 필요한게 있음
<img src="https://user-images.githubusercontent.com/67853463/103126089-85fca100-46d0-11eb-8867-8fd348e5e5ad.png" width="150" height="150" />
<img src="https://user-images.githubusercontent.com/67853463/103126127-a6c4f680-46d0-11eb-813b-63ca0bd1ce2c.png" width="150" height="150" />
<img src="https://user-images.githubusercontent.com/67853463/103129626-ce21c080-46dc-11eb-80ba-9e927dd3d1e0.png" width="300" height="150" />
* nginx 포트 맵핑까지!!

* [dockerhub 공식 nginx 참고](https://hub.docker.com/_/nginx)
* docker build ./
* docker run -p 8080:80 tnswh2023/docker-react-app     --기본 포트 80 

--------------------------------------------travis ci-----------------------------------------
* .travis.yml 파일 작성 
<img src="https://user-images.githubusercontent.com/67853463/103127412-0e7d4080-46d5-11eb-9738-365a139a2ff0.png" width="300" height="150" />
<img src="https://user-images.githubusercontent.com/67853463/103127525-792e7c00-46d5-11eb-8635-3ab27fe34319.png" width="300" height="150" />

* 배포 부분 추가된 travis.yml 설정 코드 
<img src="https://user-images.githubusercontent.com/67853463/103128683-9ebd8480-46d9-11eb-93ce-6aff0f4e3ce5.png" width="300" height="150" /> 
<img src="https://user-images.githubusercontent.com/67853463/103129469-39b75e00-46dc-11eb-89d5-2b2e90a9fb84.png" width="300" height="150" />
* 띄어쓰기 조심!
* bucket_name  ==> travis ci에서 가지고 있는 파일을 압축해서 s3에 보내기 때문에 써줌 

#### elastic beanstalk 
#### aws IAM
* 사용자 추가
* 프로그래밍 방식 엑세스  => 엑세스 키,비밀 엑세스 키를 줌 
* 기존 정책 - elastic beanstal full access    
* 비밀 엑세스키, 엑세스 키는 .travis.yml에 쓰면 안되고 travis 웹사이트에서 설정하기

* more option -> setting -> environment varialbles 
* AWS_ACCESS_KEY
* AWS_SECRET_ACCESS_KEY
* 이것을 .travis.yml에 추가해주기  
* 마지막으로 dockerfile에 nginx의 포트맵핑까지 해줘야함!! 

















