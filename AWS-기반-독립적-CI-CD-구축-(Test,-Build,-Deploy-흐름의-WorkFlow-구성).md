**CICD란?**

CI/CD란 Continuous Integration, Continuous Deployment라는 의미를 가지고 있습니다. 쉽게 표현하자면 **CI/CD는 테스트(Test), 통합(Merge), 배포(Deploy)의 과정을 자동화하는 걸 의미합니다.**

---

### 1. 서비스 초기 CICD 구성 방법

`Github Actions`를 통한 `CICD 프로세스`를 처음 시도할 땐 가장 쉬운 방법부터 적용하기로 하였고, 장단점을 파악해가면서 점차 고도화를 하기로 결정하였습니다.

```bash
# workflow 일부 코드
name: Deploy To EC2
on:
  push:
    branches:
      - dev

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: SSH로 EC2에 접속하기
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USERNAME }}
          key: ${{ secrets.EC2_PRIVATE_KEY }}
          script_stop: true # 아래 script 중 실패하는 명령이 하나라도 있으면 실패로 처리
          script: |
            cd /home/ubuntu/forwork-server
            git pull origin main
            ./gradlew clean build
            sudo fuser -k -n tcp 8080 || true
            # jar 파일을 실행
            nohup java -jar build/libs/*SNAPSHOT.jar > ./output.log 2>&1 &

```

서비스 중인 `EC2 서버`에서 Github Actions를 통해 코드를 받아 `빌드` 하는 방식으로 Workflow를 구성하였습니다.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/1869b37f-c785-416f-84f5-736dc1d83d99" />

위 그림을 보면 구조가 **매우 간단하다는 장점**이 있습니다. 또한 Git pull을 통해 전체 프로젝트를 교체하는 방식이 아닌 변경된 부분만 업데이트를 하기 때문에 **비교적 빠르다는 장점**이 존재합니다.

하지만 **서비스 중인 서버에서 빌드를 직접 하기 때문에 성능의 악영향**을 끼칠 수 있고, YML 파일이 EC2 서버에 필수로 존재해야하기 때문에 **보안에 취약한 단점**이 있습니다.

따라서 해당 방식의 단점을 보안한 CICD 프로세스를 아래와 같은 방식으로 적용 하였습니다.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/d7b0346b-866b-465f-89c9-5828ebfe2580" />

기존에는 git pull을 하고 직접 빌드를 진행했다면 `Github Actions에`서 `빌드`를 진행하고 `JAR 파일`을 서버에 `전달`하는 방식으로 수정하였습니다.

해당 방식은 기존의 단점을 해결할 수 있지만, 온디맨드 클라우드 환경에서 **무중단 배포를 구현하기엔 다소 까다로운 방식**입니다.

---

### 2. AWS 인프라 활용 & 적절한 JOB 으로 구성된 CICD 파이프라인

PR이 Push가 되더라도 테스트 코드를 통과하지 못하거나 기타 등의 이유로 merge가 되지 못할 경우 해당 파이프라인 또한 중지가 되어야 합니다.

하지만 위에서 시도한 `WorkFlow`는 이러한 논리적인 흐름이 없는 문제점도 존재합니다.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/3ac27c0b-96b5-473a-bbe3-1cc0b7bb7dff" />

최종적으로 위 그림과 같이 `S3`, `CodeDeploy`, `ECR`을 이용해서 무중단 배포 CICD 파이프라인을 구축하였고, 아래와 같은 JOB으로 Workflow를 구성하였습니다.

**2.1 TEST JOB (PR opened, synchronize)**

PR이 처음 열리거나 수정될 때 테스트를 통과해야지 정상 등록 되도록 JOB을 구성하였습니다.

```bash
jobs:
  test:
    if: github.event.action == 'opened' || github.event.action == 'synchronize'
    runs-on: ubuntu-latest
    steps:
      - name: Github Repository 파일 불러오기
        uses: actions/checkout@v4

      - name: JDK 17버전 설치
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17

      - name: application.yaml 파일 만들기
        run: echo "${{ secrets.APPLICATION_PROPERTIES }}" > ./src/main/resources/application.yaml

      - name: 테스트 진행
        run: ./gradlew test

```

**2.2 Image-build JOB (PR merged)**

해당 JOB에서 ECR에 이미지를 push 하고 CodeDeploy에 전달할 파일을 S3에 업로드합니다.

```bash
  # PR이 병합될때 빌드를 수행 하는 JOB의 코드 일부 입니다.
  image-build:
    if: github.event.pull_request.merged == true
    runs-on: ubuntu-latest
    steps:
      - name: Github Repository 파일 불러오기
        uses: actions/checkout@v4

      - name: JDK 17버전 설치
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17

      - name: application.yaml 파일 만들기
        run: echo "${{ secrets.APPLICATION_PROPERTIES }}" > ./src/main/resources/application.yaml

      - name: 빌드 실행
        run: ./gradlew clean build

```

**2.3 Deploy Job**

needs 키워드를 통해 image-build job이 성공해야지 deploy job이 실행됩니다. CodeDeploy 관련 작업과 해당 내용을 슬랙에 알람을 보내는 job입니다.

```bash
  # 배포 수행 하는 JOB의 코드 일부 입니다.
  deploy:
    runs-on: ubuntu-latest
    needs: [ image-build ]
    steps:
      - name: AWS Resource에 접근할 수 있게 AWS credentials 설정
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-region: ap-northeast-2
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}

```

**해당 파이프라인의 장단점**

✅  **장점**

- 컨테이너 기반의 서버가 여러 대이더라도 쉽게 자동 배포를 구축할 수 있다.
- 쉽게 무중단 배포를 적용시킬 수 있다.

✅  **단점**

- CodeDeploy를 사용함으로써 인프라 구조가 복잡해졌다. 구조가 복잡해짐에 따라 관리 비용, 유지보수 비용, 난이도, 트러블 슈팅 어려움, 복잡도가 증가했다.

---

### 3. Nginx를 통해 트래픽 분산 시키기

해당 프로젝트에서는 AWS ALB를 사용하지 않고, Nginx를 리버스 프록시로 활용하여 upstream을 구성하고, weight를 조정하여 다중 서버 간 트래픽을 분산하는 방식으로 무중단 배포를 지원하였습니다.

```
http {
    upstream search-info-server {
        server search-info.n-e.kr weight=5;
        server 43.201.73.11:8083 weight=5;
    }

    server {
        listen 80;

        location / {
            proxy_pass http://search-info-server;
			      proxy_set_header Host $host;
			      proxy_set_header X-Real-IP $remote_addr;
			      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
			      proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

---

### 4. 정리

해당 과정을 통해 각각의 상황에 맞는 다양한 CICD 프로세스 구축을 경험하였습니다.

**개인 토이 프로젝트를 진행할 때는 처음 적용한 두 가지 방법을 적용하는것이 유지 보수 및 비용적인 관점에서 더 적합하고, 실제 서비스 초기 단계에도 적합한 방식이라고 생각합니다.**

**하지만 무중단 배포가 꼭 필요하고 여러 대의 서버 운영을 고려하고 있다면 마지막에 시도한 방식을 적용하는 것이 옳다고 생각합니다.**