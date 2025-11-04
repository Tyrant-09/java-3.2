# Spring + Hibernate Nimbus Project

This is a Spring Boot project (Spring Data JPA + Hibernate) demonstrating:

- Part A: Dependency Injection using Spring (StudentService injected into application)
- Part B: Hibernate CRUD operations for Student entity using JPA repositories
- Part C: Transaction management for banking transfers using @Transactional

## How to run

### Using the bundled H2 in-memory DB (default)
1. Ensure Java 17+ and Maven are installed.
2. Build and run:
   ```
   mvn spring-boot:run
   ```
3. The application seeds sample data and demonstrates a banking transfer in the console.

### Using MySQL
1. Uncomment MySQL dependency in `pom.xml`.
2. Update `src/main/resources/application.properties` with your MySQL connection (URL, username, password).
3. Run the SQL in `SQL/create_db_mysql.sql` to create tables (or allow JPA to create them).
4. Build and run.

## Project structure
- `com.example.nimbus.model` — JPA entities (Student, Account, Transaction)
- `com.example.nimbus.repo` — Spring Data repositories
- `com.example.nimbus.service` — Service layer demonstrating CRUD and transactions
- `NimbusApplication` — Main class with a CommandLineRunner to demonstrate features

