1. 예제소스 받기: git clone https://github.com/gilbutITBook/006877

2. JAR 패키징: sbt assembly

3. JAR 실행: java -jar target/scala-2.12/goticks-assembly-1.0.jar

4. Test 실행: sbt clean compile test

5. 로컬 App 실행: sbt run

6. httpie 설치 : brew install httpie

7. 티켓 10장 생성: http POST localhost:5000/events/RHCP tickets:=10

8. 모든 이벤트 정보 얻기: http GET localhost:5000/events

9. 티켓 2장 구매: http POST localhost:5000/events/RHCP/tickets tickets:=2

10. 다시 이벤트 정보 얻기

11. 남은 티켓 8장 구매: http POST localhost:5000/events/RHCP/tickets tickets:=8

12. 이제 매진이기 때문에 구매하려 하면 404 오류가 난다: http POST localhost:5000/events/RHCP/tickets tickets:=2

### 로컬에서 클라우드 환경으로 ###

1. heroku toolbelt 설치: brew install heroku

2. heroku 계정 생성

3. 로그인: heroku login

4. App 생성: heroku local <= 집에서는 되는데, 에어에서는 실패. (foreman lib 관련 오류)

5. git push 실패 
<= seok-2:AKKAStudy seokki$ git subtree  push --prefix  chapter-up-and-running heroku master
git push using:  heroku master
remote: !11 (10)Invalid path.
remote: !	Syntax is: https://git.heroku.com/<app>.git where <app> is your app's name.
fatal: repository 'https://git.heroku.com/mysterious-plateau-67509/' not found