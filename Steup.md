## Current Status

Thanks to [jobe-m](https://github.com/jobe-m) Fleks also has a Kotlin Multiplatform version which will be the future for Fleks.
However, since KMP is still in alpha and in my opinion the developer experience is not yet there where it should be,
Fleks will come in two flavors and will also have two releases in parallel:
- **JVM** which can be used for any backend that supports a JVM like native Java applications or Android
- **KMP** which can be used for any platform and can also be used in a [KorGE](https://korge.org/) game

You can find the KMP version [here](https://github.com/Quillraven/Fleks/tree/kmp).
It has a slightly different API for the world's configuration due to limitations in reflection but after that
everything is the same as in the JVM version. And as mentioned above, in the future those
two flavors will be combined into a single one which is most likely the KMP version once I figured out
how to support a similar nice user experience as in the JVM flavor ;)

To use Fleks add it as a dependency to your project:

#### Apache Maven

```kotlin
<dependency>
  <groupId>io.github.quillraven.fleks</groupId>
  <artifactId>Fleks</artifactId>
  <version>1.3-JVM</version>
</dependency>
```

#### Gradle (Groovy)

```kotlin
implementation 'io.github.quillraven.fleks:Fleks:1.3-JVM'
```

#### Gradle (Kotlin)

```kotlin
implementation("io.github.quillraven.fleks:Fleks:1.3-JVM")
```