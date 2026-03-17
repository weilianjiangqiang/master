# AGENTS.md

## Cursor Cloud specific instructions

### Overview

OASys is a Chinese-language Office Automation (OA) system — a monolithic Spring Boot 1.5.6 web app with MySQL, FreeMarker templates, JPA + MyBatis, and Bootstrap 3 frontend. It runs on port **8088** and the login page is at `/logins`.

### System requirements

- **Java 8** (OpenJDK 8). The project sets `<java.version>1.8</java.version>`; it does not compile or run on Java 11+.
- **Maven 3.x** (no Maven wrapper included in the repo).
- **MySQL 8.0** on `localhost:3306`, database `oasys`, user `root`, password `root`.

### Running the application

See `README.md` for the official deployment steps (in Chinese). Key commands:

```
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
mvn spring-boot:run -DskipTests
```

The app starts on `http://localhost:8088/logins`.

### Gotchas and non-obvious notes

- **MySQL connector version**: The original `pom.xml` uses mysql-connector-java managed by Spring Boot 1.5.6 (version 5.1.43), which is incompatible with MySQL 8.0 (`Unknown system variable 'tx_isolation'`). The `pom.xml` has been updated to pin version **5.1.49** which fixes this.
- **File paths in `application.properties`**: The original config uses Windows paths (`D:/oasys/...`). For Linux, these have been changed to `/tmp/oasys/file`, `/tmp/oasys/images`, `/tmp/oasys/attachment`. Create these directories before running.
- **MySQL must be started manually**: In the cloud VM, MySQL does not auto-start. Run `sudo mysqld --user=mysql --daemonize` before starting the app.
- **MySQL socket permission**: Use `-h 127.0.0.1` (TCP) instead of the default socket connection if you encounter socket permission errors.
- **Captcha on login**: The login page has a captcha. Test credentials from the database seed: username `soli`, password `123456`. Other users also exist (see `aoa_user` table). The README-listed `test/test` account does **not** exist in the seed data.
- **User-Agent NPE**: The login controller at `LoginsController.java:106` throws NPE if `Browser.getVersion()` returns null (e.g., when using curl without a browser-like User-Agent). Use a real browser or send a browser User-Agent header.
- **Tests**: The `pom.xml` sets `<skipTests>true</skipTests>` globally. Test classes exist but are mostly commented out. Run `mvn test -DskipTests=false` to execute the test suite.
- **Hot reload**: Spring Boot DevTools + springloaded are configured. After modifying Java files, run `mvn compile -DskipTests -q` to trigger a hot reload (DevTools watches `target/classes/`).
- **No linter**: There is no dedicated lint tool configured; `mvn compile` serves as the primary code validation step.
