Binaries are available at [Github](https://github.com/tanersener/smart-exception/releases) and [Maven Central](https://repo1.maven.org/maven2).

#### 1. Gradle

Add SmartException dependency to your `build.gradle`.

- Java 9 or later

```gradle
dependencies {
    implementation 'com.arthenica:smart-exception-java9:0.2.0'
}
```

- Java 7/8 or Android

```gradle
dependencies {
    implementation 'com.arthenica:smart-exception-java:0.2.0'
}
```

#### 2. Manual

You can import `SmartException` jars into your IDE manually. Remember that both `smart-exception-java9` and
`smart-exception-java` jars depend on `smart-exception-common`. So, do not forget to import `smart-exception-common`
too.
