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

5. 원격저장소 추가(root 에서): git remote add heroku https://git.heroku.com/dry-lowlands-27961.git

6. git init

7. git add chapter-up-and-running

8. git subtree push --prefix chapter-up-and-running heroku master

### 결과 ###

1. heroku 에서 App 실행

`seok-2:AKKAStudy seokki$ git subtree push --prefix chapter-up-and-running herokuFoo master`
`git push using:  herokuFoo master`
`Counting objects: 454, done.`
`Delta compression using up to 4 threads.`
`Compressing objects: 100% (341/341), done.`
`Writing objects: 100% (454/454), 19.92 MiB | 592.00 KiB/s, done.`
`Total 454 (delta 131), reused 49 (delta 13)`
`remote: Compressing source files... done.`
`remote: Building source:`
`remote: `
`remote: -----> Scala app detected`
`remote: -----> Installing OpenJDK 1.8... done`
`remote: -----> Priming Ivy cache... done`
`remote: -----> Running: sbt compile stage`

2. http POST https://dry-lowlands-27961.herokuapp.com/events/RHCP tickets:=250
<img width="570" alt="2017-08-21 2 11 47" src="https://user-images.githubusercontent.com/5727310/29504424-a5dc7136-867a-11e7-8231-6f697a9336c1.png">

3. http POST https://dry-lowlands-27961.herokuapp.com/events/RHCP/tickets tickets:=4
<img width="582" alt="2017-08-21 2 14 08" src="https://user-images.githubusercontent.com/5727310/29504463-e18decd2-867a-11e7-84b2-c26cbdfc66a3.png">