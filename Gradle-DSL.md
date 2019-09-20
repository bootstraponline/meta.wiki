# Ignore exit code on exec task

Gradle

```groovy
afterEvaluate {
    tasks.named("execFlank").configure {
        ignoreExitValue = true
    }
}
```

Gradle Kotlin DSL

```kotlin
# v1
tasks.named("execFlank", JavaExec::class.java).configure {
  setIgnoreExitValue(true)
}
```


```kotlin
# v2
tasks.named("execFlank", JavaExec::class.java).configure {
  isIgnoreExitValue = true
}
```

```kotlin
# v3
tasks.named<JavaExec>("execFlank").configure {
  isIgnoreExitValue = true
}
```

# Java compatibility

Gradle

```
java {
  sourceCompatibility = JavaVersion.VERSION_12
  targetCompatibility = JavaVersion.VERSION_12
}
```

Gradle Kotlin DSL

```
tasks.withType<JavaCompile> {
    sourceCompatibility = JavaVersion.VERSION_12.toString()
    targetCompatibility = JavaVersion.VERSION_12.toString()
}
```