Shortify is used for minimizing your coding effort in your development environment. It has some builtin method and classes which helps you in creating mostly used element and tasks in Android app.
## Download
Grab library via Gradle
```groovy
compile 'net.dhruvpatel:shortify:1.2.4'
```
or Maven
```xml
<dependency>
  <groupId>net.dhruvpatel</groupId>
  <artifactId>shortify</artifactId>
  <version>1.2.4</version>
  <type>pom</type>
</dependency>
```

## Features

- [Binding of views](#binding-of-any-views)
- [Binding of resources](#binding-of-resources)
- [Customize views](#customize-views)
- [Parsing JSON data](#parsing-json-data)
- [AJAX](#ajax)
- [Event handlers](#event-handlers)
- [Dialogs](#dialogs)
- [Other functions](#other-functions)

## How to use
Initialize library before using it in `onCreate` method
```java
$.init(this);
```
