# springboot-hikaricp-sample

[![Java CI with Maven](https://github.com/hendisantika/springboot-hikaricp-sample/actions/workflows/maven.yml/badge.svg)](https://github.com/hendisantika/springboot-hikaricp-sample/actions/workflows/maven.yml)
![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.0-brightgreen?logo=springboot)
![Maven](https://img.shields.io/badge/Maven-3.9.11-blue?logo=apachemaven)

Sample Spring Boot application showing how to use and tune the [HikariCP](https://github.com/brettwooldridge/HikariCP)
JDBC connection pool with Spring Data JPA and MySQL.

## Tech Stack

| Component       | Version / Notes                                  |
|-----------------|--------------------------------------------------|
| Java            | 25 (Temurin / Corretto)                          |
| Spring Boot     | 4.2.0 (Web, Data JPA, DevTools)                  |
| Connection pool | HikariCP (default pool of Spring Boot)           |
| Database        | MySQL (runtime), H2 in-memory (tests)            |
| Build           | Maven Wrapper 3.9.11                             |
| Misc            | Lombok                                           |
| CI              | GitHub Actions + Dependabot                      |

## Overview

[Hikari](https://github.com/brettwooldridge/HikariCP) is a JDBC `DataSource` implementation that provides a connection
pooling mechanism. Compared to other implementations, it promises to be lightweight and
[better performing](https://github.com/brettwooldridge/HikariCP#checkered_flag-jmh-benchmarks).

Since Spring Boot 2.x, **HikariCP is the default connection pool**: `spring-boot-starter-data-jpa` (and
`spring-boot-starter-jdbc`) pull it in transitively, and Spring Boot's `DataSource` discovery prefers Hikari over other
pools. There is nothing to add to `pom.xml` — just tune it via `spring.datasource.hikari.*` properties.

## Prerequisites

- JDK 25
- MySQL 8+ running on `localhost:3306` (user `root` / password `root`, see `application.properties`)
  - quick start with Docker:
    ```bash
    docker run -d --name mysql-hikari -p 3306:3306 -e MYSQL_ROOT_PASSWORD=root mysql:8
    ```

> The database `hikariCP` is created automatically thanks to `createDatabaseIfNotExist=true`.

## Running the Application

```bash
./mvnw spring-boot:run
```

On startup, the configured `DataSource` is logged (it should be a `HikariDataSource`), and with
`logging.level.com.zaxxer.hikari=DEBUG` you can watch the pool statistics.

## Running the Tests

Tests use an in-memory **H2** database (`src/test/resources/application.properties`), so no MySQL instance is required:

```bash
./mvnw verify
```

The test suite verifies the Spring context loads and that the configured `DataSource` is a `HikariDataSource`:

```java
@SpringBootTest
class SpringbootHikaricpSampleApplicationTests {

    @Autowired
    private DataSource dataSource;

    @Test
    void hikariConnectionPoolIsConfigured() {
        assertThat(dataSource).isInstanceOf(HikariDataSource.class);
    }
}
```

## API Endpoints

| Method | Path                 | Description          |
|--------|----------------------|----------------------|
| GET    | `/user/articles`     | List all articles    |
| POST   | `/user/article`      | Create a new article |

Example:

```bash
curl -X POST http://localhost:8080/user/article \
  -H "Content-Type: application/json" \
  -d '{"title":"Spring Boot HikariCP","category":"Java"}'

curl http://localhost:8080/user/articles
```

## Tuning Hikari Configuration Parameters

One of Hikari's advantages over other `DataSource` implementations is the number of configuration parameters it offers.
Specify them with the prefix `spring.datasource.hikari` followed by the Hikari parameter name. This project uses:

```properties
# maximum number of milliseconds that a client will wait for a connection
spring.datasource.hikari.connection-timeout=20000
# minimum number of idle connections maintained by HikariCP in a connection pool
spring.datasource.hikari.minimum-idle=5
# maximum pool size
spring.datasource.hikari.maximum-pool-size=12
# maximum idle time for a connection
spring.datasource.hikari.idle-timeout=300000
# maximum lifetime in milliseconds of a connection in the pool after it is closed
spring.datasource.hikari.max-lifetime=1200000
# default auto-commit behavior
spring.datasource.hikari.auto-commit=true
```

A list of all Hikari parameters with a good explanation is available on
[the HikariCP GitHub page](https://github.com/brettwooldridge/HikariCP#gear-configuration-knobs-baby).

### Forcing a specific pool explicitly

If several pools are on the classpath, you can still force Hikari explicitly:

```properties
spring.datasource.type=com.zaxxer.hikari.HikariDataSource
```

## Legacy: Spring Boot 1.x

Spring Boot 1.x used the [Tomcat JDBC Connection Pool](https://tomcat.apache.org/tomcat-8.5-doc/jdbc-pool.html) by
default. To use Hikari there you had to add the `com.zaxxer:HikariCP` dependency and either set
`spring.datasource.type=com.zaxxer.hikari.HikariDataSource` or exclude `org.apache.tomcat:tomcat-jdbc` from
`spring-boot-starter-data-jpa`. None of this is needed anymore with Spring Boot 2.x and later.

## CI & Dependency Updates

- **GitHub Actions** (`.github/workflows/maven.yml`) builds and tests the project with JDK 25 on every push and pull
  request to `master`, and submits the Maven dependency graph on pushes to `master`.
- **Dependabot** (`.github/dependabot.yml`) checks Maven dependencies and GitHub Actions weekly (Monday 05:00
  Asia/Jakarta), grouping minor/patch updates into fewer PRs and ignoring Spring Boot major upgrades, which need a manual
  migration.

## Author

**Hendi Santika** — [s.id/hendisantika](https://s.id/hendisantika) · Telegram [@hendisantika34](https://t.me/hendisantika34)
