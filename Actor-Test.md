set based scala test를 만드는게 여간 어려웠는데...

결국 sbt template (http://www.scala-sbt.org/1.0/docs/sbt-new-and-Templates.html)를 사용하면 끝날 문제였다.
prompt>> set new akka/akka-scala-seed.g8

괜히 build.sbt, dependencies.scala 요딴것들 보고 수작업으로 관련 내용을 작성했는데, 무슨 이유였는지 모르겠지만 모두 akka 라이브러리를 import 하는게 실패했다.

1주일 넘게 끈 set scalatest 를 결국 실행 성공하였다. 이얏호 ^^

[IJ]> testOnly aia.testdriven.SilentActor01Test
[info] Compiling 2 Scala sources to /Users/seokki/workspace/sbtEx/ls/target/scala-2.12/test-classes...
[info] SilentActor01Test:
[info] A Silent Actor
[info] - must change state when it receives a message, single threaded *** FAILED ***
[info]   not implemented yet (SilentActor01Test.scala:14)
[info] - must change state when it receives a message, multi0threaded *** FAILED ***
[info]   not implemented yet (SilentActor01Test.scala:18)
[info] Run completed in 834 milliseconds.
[info] Total number of tests run: 2
[info] Suites: completed 1, aborted 0
[info] Tests: succeeded 0, failed 2, canceled 0, ignored 0, pending 0
[info] *** 2 TESTS FAILED ***
[error] Failed tests:
[error] 	aia.testdriven.SilentActor01Test
[error] (test:testOnly) sbt.TestsFailedException: Tests unsuccessful
[error] Total time: 4 s, completed 2017. 10. 9 오전 1:57:49

물론 구현이 되지 않았기 때문에 red 상태이다. 이것을 green 으로 바꿔야 한다.