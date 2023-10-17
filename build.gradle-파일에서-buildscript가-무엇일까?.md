[https://docs.gradle.org/current/userguide/tutorial_using_tasks.html](https://docs.gradle.org/current/userguide/tutorial_using_tasks.html)

```
buildscript {
    repositories {
        mavenCentral()
    }
    dependencies {
        classpath group: 'commons-codec', name: 'commons-codec', version: '1.2'
    }
}
```

buildscript는 외부 라이브러리를 사용해야 하는 경우 buildscript 자체의 스크립트 클래스 경로에 해당 라이브러리를 추가 할 수 있습니다.


여기서 궁금한 것은 

```
plugins { // 어플리케이션 개발등을 하기 위해 모아 놓은 Task 들의 묶음
    id 'org.springframework.boot' version '3.1.3'  apply false
    id 'io.spring.dependency-management' version '1.1.3'
}
```

해당 plugin에 있는 springframework도 외부 라이브러리인데 해당 코드 블럭은 효율적이지 않은 블럭인지 확인이 필요할 것 같다.