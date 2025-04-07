```kotlin
implementation("org.eclipse.jetty.http2:http2-client:10.0.22") {
    exclude(group = "log4j", module = "log4j")
    exclude(group = "ch.qos.logback", module = "*")
    exclude(group = "commons-logging", module = "commons-logging")
    exclude(group = "com.google.code.findbugs", module = "jsr305")
    exclude(group = "com.google.code.findbugs", module = "annotations")
    exclude(group = "javax.annotation", module = "javax.annotation-api")
    exclude(group = "org.slf4j", module = "slf4j-log4j12")
    exclude(group = "org.apache.yetus", module = "audience-annotations")
    exclude(group = "org.codehaus.mojo", module = "animal-sniffer-annotations")
    exclude(group = "net.jcip", module = "jcip-annotations")
}
```
