### MySQL JDBC - Time Zone Issue
* [StackOverflow](https://stackoverflow.com/questions/26515700/mysql-jdbc-driver-5-1-33-time-zone-issue)

@`src/main/resources/application.properties`
```
spring.datasource.url= jdbc:mysql://localhost:3306/beaver?useSSL=false&useLegacyDatetimeCode=false&serverTimezone=UTC
```