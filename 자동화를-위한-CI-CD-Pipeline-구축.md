CI/CD 자동화를 위해서 Jenkins 를 택했다.

다양한 CI/CD 도구가 있다. 당장 생각나는 것만 해도 GitLab, GitHub Action, Travis CI 정도가 있다.

Jenkins 를 택한 이유는 워낙에 널리 쓰이는 도구이다 보니 사용자가 많고 생태계가 잘 갖춰져 있다.

그만큼 커뮤니티도 활성화되어 있고, Jenkins 안에서 사용할 수 있는 플러그인도 많이 제공된다.

그리고 가장 정이 갔던 이유는 몇 년 전, 프리랜서 시절에 Jenkins 라는 도구를 처음 알게 되었는데 버튼 하나만 클릭하면 배포까지 자동으로 수행해 주는 것을 보고 엄청 놀랐던 기억이 있다.

왜냐하면 처음 개발을 시작했을 때만 해도 애플리케이션 하나 띄우려면 Tomcat 을 설치해야 했고,
또, Tomcat 의 설정을 바꾸려면 긴 xml 에서 설정 부분을 찾아가서 일일이 수정해 줘야 했고,
또, 프로젝트를 war 파일로 묶고 Tomcat 에 올려서 서버를 실행해야 했고, 문제가 발생하거나 수정 사항이 생겨서 파일 몇 개를 수정하면
또, 다시 war 파일로 묶던지 수정한 class 파일 몇 개만 복사해다가 덮어씌우고 재구동시키던지
이러한 반복적인 작업을 수도 없이 했었다.
그러니 당연히 Jenkins 를 보고 놀랄 수밖에 없었다.

빌드는 기본적으로 리소스가 많이 필요하므로 EC2 인스턴스 유형을 t2.medium (2 vCPU, 4GB 메모리) 롤 선택했다.
<img width="775" alt="image" src="https://user-images.githubusercontent.com/93698160/229052199-f52e5404-c58b-4a3a-9594-9cb2fbe4036a.png">

그 다음, 키 페어를 생성해주고, 인스턴스를 생성하면 된다.

<img width="597" alt="image" src="https://user-images.githubusercontent.com/93698160/229052072-3da5cccf-556f-4fae-93c1-a215f74a753d.png">


생성한 키 페어를 이용해서 접속하자
<img width="937" alt="image" src="https://user-images.githubusercontent.com/93698160/229056565-91c04970-b1ed-41bb-bf8b-139ab8cd7ac0.png">

다음으로 Git, Java, Jeninks 를 설치해야 한다.

Jenkins 를 Git 과 연동하기 위해서 Git 이 필요하고,
`sudo yum install git -y`
Jenkins 는 Java 기반이기 때문에 jdk 가 필요하다.
`sudo yum install java-11-amazon-corretto-headless`

마지막으로 Docker 로 Jenkins 를 사용하기 위해 설치 후
`sudo yum install docker -y`

Jenkins 이미지를 가져오고, 도커로 실행한다.
`sudo systemctl start docker`
`sudo docker pull jenkins/jenkins:lts-jdk17`
`sudo docker container run --name jenkins -p 8080:8080 jenkins/jenkins`
jenkins 를 실행하면 초기 암호를 생성해서 보여준다. jenkins 로 접속하고, 이 암호를 이용해서 로그인하자... 깜빡하고 8080 포트를 안열어주었다.
보안 규칙에서 인바운드를 추가해주자

그리고 접속하면?

<img width="981" alt="image" src="https://user-images.githubusercontent.com/93698160/229060168-932368d3-5690-463a-b9a9-1df0565642bf.png">

초기 암호를 입력하고 들어간다. 그리고 추천 플러그인들은 설치하자
<img width="985" alt="image" src="https://user-images.githubusercontent.com/93698160/229101021-13a3ba5d-8261-4699-b312-9910edaafd34.png">


다음은 빌드 도구인 Gradle 과의 연동을 위해 Jenkins 관리 -> Tools -> Gradle 에서 Add Gradle 을 클릭해서 설정해준다.

<img width="1229" alt="image" src="https://user-images.githubusercontent.com/93698160/229061963-e1cd49d4-df0d-4a0a-805b-203d2b9db76f.png">


설정은 거의 완료되었다.
New Item -> Pipeline 을 생성하고, 파이프라인 스크립트를 작성해본다.

대략적인 구조를 잡기 위해 우측의 메뉴를 이용하면 좋다.
<img width="999" alt="image" src="https://user-images.githubusercontent.com/93698160/229064407-6bd81c6b-836f-479c-a0a5-024ed820449f.png">

```
pipeline {
    agent any

    tools {
        gradle "gradle-7.6.1"
    }

    stages {
        stage('Pull') {
            steps {
                git branch: 'main', url: 'https://github.com/iamjunhyeok/pet-sitter-and-walk-mate.git'
            }
        }
        stage('Build') {
            steps {
                sh 'gradle clean build -x test'
            }
        }
    }
}
```

간단하게 GitHub Repository 에서 프로젝트를 가져와서 빌드하는 것까지만 작성했다.

이미지를 빌드하고, ECR 에 푸시하는 것까지 해보자
Jenkins 에서 Docker Pipeline 과 Amazon ECR plugin 을 추가로 설치한다.

Jenkins 컨테이너에서 Docker 와 상호작용할 수 있도록 해줘야 한다.
Docker Socket Mount 방식을 사용했다.
Jenkins Docker 를 실행할 때
docker run -d -p 8080:8080 -v /var/run/docker.sock:/var/run/docker.sock jenkins/jenkins:lts-jdk17
위 명령어로 실행하면 된다.
옵션만 설정해주면 매우 간단하지만 보안상 문제도 있고, 완전한 격리가 되지 않는다는 문제가 있긴 하다.
그런데 Docker 측에서는 실제로 이 방식을 권장한다고 한다.

Jenkins 관리 -> Global Tool Configuration -> Docker 를 설정해주었다.
<img width="1226" alt="image" src="https://user-images.githubusercontent.com/93698160/229278575-aadba15e-177f-4b4b-9be7-e74ecc63c393.png">


파이프라인에 변수에 관련한 내용과 Docker 설정
```
    tools {
        gradle 'gradle-7.6.1'
        docker 'docker-latest'
    }

    environment {
        registry = '589617767566.dkr.ecr.ap-northeast-2.amazonaws.com/pet-repo'
        dockerImage = ''
    }
```

'Build the image' 단계를 추가했다.
```
        stage('Build the image') {
            steps {
                dockerImage = docker.build registry + ":$BUILD_NUMBER"
            }
        }
```

여기까지 Continuous Delivery 라고 할 수 있고, 자동화가 완료되었다.

마지막으로 자동으로 서버 인스턴스에서 이미지를 가져와 자동으로 run 하는 Deploy 과정을 보겠다.

SSH 를 이용하여 수행할 것이므로 SSH Agent 플러그인을 설치한다.


빠른 소프트웨어 업데이트를 수행하려면 다음 명령을 사용하여 소프트웨어 패키지가 인스턴스에서 최신 상태인지 확인하십시오.

sudo yum update –y

다음 명령을 사용하여 Jenkins 저장소를 추가합니다.

sudo wget -O /etc/yum.repos.d/jenkins.repo \ https://pkg.jenkins.io/redhat-stable/jenkins.repo

sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat/jenkins.repo


패키지에서 설치할 수 있도록 Jenkins-CI에서 키 파일을 가져옵니다.
sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key

sudo rpm --import https://pkg.jenkins.io/redhat/jenkins.io-2023.key

sudo yum upgrade

자바17 설치:
sudo yum install java-17-amazon-corretto-headless

젠킨스 설치:
sudo yum install jenkins -y

Jenkins 서비스가 부팅 시 시작되도록 활성화합니다.
sudo systemctl enable jenkins

Jenkins를 서비스로 시작합니다.
sudo systemctl start jenkins


Deploy to EC2 단계

Jenkins 에서 원격 서버에 파일을 전송하고, 명령을 실행할 수 있도록 SSH 플러그인을 설치한다. SSH Agent

SSH Credential 을 설정해준다.

Pipeline 에 Deploy 단계를 추가해주고, sshPublisher Script 로 SSH 로 접속한다.

여기서 aws cli 를 이용하여 ecr, docker 인증과 ECR 에 Push 된 이미지를 가져와 컨테이너를 띄우는 것까지 수행해준다.

```
aws ecr get-login-password --region ap-northeast-2 | docker login --username AWS --password-stdin <ECR_REPOSITORY>
docker run -d --name <CONTAINER_NAME> -p 8080:8080 --restart=unless-stopped <ECR_REPOSITORY>:<BUILD_NUMBER>
```

