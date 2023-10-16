`rootProject.name = 'TheCamp'
include 'app'
//include ':app'
`

[Gradle 공식문서](https://docs.gradle.org/current/dsl/org.gradle.api.initialization.Settings.html)

위의 공식문서에 따르면

As an example, the path a:b adds a project with path :a:b, name b and project directory $rootDir/a/b. It also adds the a project with path :a, name a and project directory $rootDir/a, if it does not exist already.

에 따르면 결국 `include 'app'`과 `include ':app'` 모두 rootProject/app으로 식별되어 같은 동작을 합니다.

하지만 프로젝트 구조가

```
rootProject
-app
 -test
-core
```

와 같은 구조일 때 `include 'app:test'`와 같이 작성해야 합니다.