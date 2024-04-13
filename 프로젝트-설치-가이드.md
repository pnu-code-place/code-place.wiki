## CSEP Backend 프로젝트 설치
CSEP BE의 개발환경은 Docker Container에 기반합니다.

[Docker Desktop](https://www.docker.com/products/docker-desktop/)을 미리 설치해두고 프로젝트를 설치하는 것을 권장합니다.

### Linux
```bash

# 의존 라이브러리 설치
cd deploy
pip3 install -r requirements.txt

# 데이터베이스 배포 스크립트 실행
sh init_db.sh

# md5sum secret key 초기화 및 django migrate 실행
# super admin 생성(아이디 root, 비밀번호 rootroot로 자동생성됩니다.)
sh init_db.sh --migrate

# 프로젝트를 실행합니다. localhost:8080으로 접속할 수 있습니다.
python3 manage.py runserver


```

아래는 문제 채점 및 제출과 같은 비동기 작업을 처리하는 **dramatiq**를 실행시키는 방법입니다. 

```bash
# 1. 터미널을 하나 더 생성합니다.

# 2. dramitiq를 실행합니다.
python3 manage.py rundramatiq
```

## CSEP FE 프로젝트 설치
서버가 설치되어 있지 않은 경우, [OnlineJudgeBE 프로젝트]()를 이용하여 DB와 서버를 설치해야 합니다.
### Linux
```bash
npm install
# we use webpack DllReference to decrease the build time,
# this command only needs execute once unless you upgrade the package in build/webpack.dll.conf.js
# webpack DllReference를 사용하여 빌드 시간을 줄입니다.
export NODE_ENV=development
npm run build:dll

# the dev-server will set proxy table to your backend
# api를 요청할 사용할 백엔드 서버 주소를 설정합니다.
export TARGET=http://Your-backend

# serve with hot reload at localhost:8080
# 프로젝트를 실행합니다. localhost:8080으로 접속할 수 있습니다.
npm run dev
```

### Windows

```bash
npm install
# we use webpack DllReference to decrease the build time,
# this command only needs execute once unless you upgrade the package in build/webpack.dll.conf.js
set NODE_ENV=development
npm run build:dll

# the dev-server will set proxy table to your backend
set TARGET=http://Your-backend

# serve with hot reload at localhost:8080
npm run dev
```