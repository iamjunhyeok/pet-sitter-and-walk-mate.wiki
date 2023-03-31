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

`pipeline {
    agent any

    tools {
        gradle "gradle 8.1-rc-2"
    }

    stages {
        stage('Pull the project') {
            steps {
                git 'https://github.com/iamjunhyeok/pet-sitter-and-walk-mate.git'
            }
        }
        stage('Build the project') {
            steps {
                sh "gradle clean build"
            }
        }
    }
}
`
간단하게 GitHub Repository 에서 프로젝트를 가져와서 빌드하는 것까지만 작성했다.




