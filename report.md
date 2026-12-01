# COMP 3350 Legacy Maintenance

## 1. Getting the System Running

I installed Java 21 and downloaded the Apache Maven binary ZIP. I updated the Windows system variables so Command Prompt could find the `mvn` command.

When I ran `mvn install`, I got the following error.

<img src="image.png" alt="Error from the first Maven build" width="480">

Some generated files used jOOQ 3.21, but the project compiled with jOOQ 3.19.9. I set the jOOQ generator version in `JdbcDao/pom.xml` to 3.19.9 so the two versions matched. After that, the project built successfully.

<img src="image-1.png" alt="Screenshot taken after fixing the jOOQ version" width="560">

<img src="image-2.png" alt="Second screenshot taken after fixing the jOOQ version" width="560">

## 4. Testing and Build State

When I ran `mvn test`, two JDBC tests failed because Java could not find the files that contain the error messages.

<img src="image-3.png" alt="Maven output showing the two JDBC test failures" width="480">

I added this block to `JdbcDao/pom.xml` so Maven would copy those files into the build output. Java could then find the messages and throw the exceptions the tests expected.

```xml
<resources>
    <resource>
        <directory>src/main/resources</directory>
    </resource>
</resources>
```

The tests passed after this change.

<img src="image-4.png" alt="Maven output showing the tests passed" width="480">
