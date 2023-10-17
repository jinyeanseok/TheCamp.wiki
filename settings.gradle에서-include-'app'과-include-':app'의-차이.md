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



[https://docs.gradle.org/current/userguide/intro_multi_project_builds.html#sec:project_standard](https://docs.gradle.org/current/userguide/intro_multi_project_builds.html#sec:project_standard)

위의 문서에도

```
[Project path](https://docs.gradle.org/current/userguide/intro_multi_project_builds.html#sec:project_path)
A project path has the following pattern: it starts with an optional colon, which denotes the root project. The root project, :, is the only project in a path that is not specified by its name.

The rest of a project path is a colon-separated sequence of project names, where the next project is a subproject of the previous project such as :subproject.

You can see the project paths when running gradle projects shown [below](https://docs.gradle.org/current/userguide/intro_multi_project_builds.html#sec:identifying_project_structure).

Project paths usually reflect the filesystem layout, but there are exceptions. Most notably for [composite builds](https://docs.gradle.org/current/userguide/composite_builds.html#defining_composite_builds).

See how to declare [dependencies between subprojects](https://docs.gradle.org/current/userguide/declaring_dependencies_between_subprojects.html#declaring_dependencies_between_subprojects) using include and how to [create composite builds](https://docs.gradle.org/current/userguide/composite_builds.html#defining_composite_builds) with includeBuild.
```

루트 프로젝트를 나타내기 위해 선행 콜론으로 시작된다고 합니다.

```
> gradle -q 프로젝트
------------------------------------- ---------- 
루트 프로젝트 'multiproject' 
---------------------- ------------------------- 

루트 프로젝트 'multiproject' 
+--- 프로젝트 ':api' 
+--- 프로젝트 ':services' 
| +--- 프로젝트 ':services:shared' 
| \--- 프로젝트 ':services:webservice' 
\--- 프로젝트 ':shared' 
```

다른 프로젝트를 참조할 때는
```
include("TheCamp:test")
```
와 같이 사용하지만 루트 프로젝트 그대로 사용하는 경우 

```
include("TheCamp:test")
```