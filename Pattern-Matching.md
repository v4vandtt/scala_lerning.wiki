정리가 잘된 문서들
- https://docs.scala-lang.org/tour/pattern-matching.html
- https://kerflyn.wordpress.com/2011/02/14/playing-with-scalas-pattern-matching/
- http://docs.scala-lang.org/tour/case-classes.html
- https://stackoverflow.com/questions/23115023/case-insensitive-pattern-matching-for-strings
- https://www.dotnetperls.com/match-scala
- https://docs.scala-lang.org/ko/tutorials/tour/default-parameter-values.html.html
- https://github.com/lloydmeta/enumeratum/search?utf8=%E2%9C%93&q=match&type=


case 구문은 라인을 구분하여 다중 줄이 들어갈 수 있다.


case 클래스 일반 사용예:
```scala
scala> case class CaseClassExam(message: String)
defined class CaseClassExam

scala> val x2 = CaseClassExam("hello")
x2: CaseClassExam = CaseClassExam(hello)

scala> x2 match {
     | case CaseClassExam(msg) => println(msg)
     | case _ => println("x2 is not CaseClassExample")
     | }
hello

scala>
```


match 구문에서 if 문 사용
```scala
def f(n: Int): Int = n match {
    case n if n > 0 && n <= 7 ⇒ n + 5
    case _ ⇒ n
}
```

match 구문에서 정규표현식
https://gist.github.com/jeroenr/3358869
```scala
   val MaxInt = """inf""".r
   val NormalInt = """\d*""".r

   def parseInt(integerString:String) = {
      integerString match {
        case MaxInt(_) => Integer.MAX_VALUE
        case NormalInt(_) => Integer.valueOf(integerString)
        case _ => throw new NumberFormatException(String.format("Cannot parse %s as an integer", integerString))
      }
   }
```



