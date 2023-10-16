`rootProject.name = 'TheCamp'`
`include 'app'`
`//include ':app'`

[Gradle 공식문서](https://docs.gradle.org/current/dsl/org.gradle.api.initialization.Settings.html)

위의 공식문서에 따르면

As an example, the path a:b adds a project with path :a:b, name b and project directory $rootDir/a/b. It also adds the a project with path :a, name a and project directory $rootDir/a, if it does not exist already.

rootProject인 TheCamp 하위에 app module이 존재하기 때문에

include 'app'과 include':app' 모두 rootProject의 하위에 있다고 식별함으로 같은 동작을 한다고 볼 수 있습니다.