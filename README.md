# -AI-DRIVEN-KNOWLEDGE-GAP-IDENTIFICATION-AND-LEARNING-PATH-GENERATOR


# LearnPath AI — Java Web Project

Java 17 + Spring Boot + Thymeleaf + MySQL.

## Features
- Student registration/login
- Student dashboard
- Subject-based quizzes
- Quiz scoring
- Rule-based knowledge-gap classification: Weak / Moderate / Strong
- Personalized learning path
- YouTube learning resources
- Mistake Book
- Daily/weekly test schedule
- AI learning assistant demo
- Progress report with Print → Save as PDF
- Admin dashboard



## Windows setup
1. Install JDK 17, Maven, MySQL and VS Code.
2. Extract the ZIP and open `LearnPath-AI-Java` in VS Code.
3. Open `src/main/resources/application.properties`.
4. Change `spring.datasource.password=YOUR_MYSQL_PASSWORD` to your actual MySQL password.
5. Start MySQL.
6. In VS Code Terminal run: `mvn clean spring-boot:run`
7. Open: `http://localhost:8080`

The database is created automatically when the MySQL user has permission. You can also run `database/learnpath.sql` in MySQL Workbench first.

## If Maven is not recognized
Install Apache Maven and add its `bin` folder to Windows PATH. Restart VS Code.

## If database connection fails
Check MySQL is running and check the password in `application.properties`.

## Project demo flow
Home → Login → Dashboard → Take Quiz → Result/Knowledge Gap → Learning Path → Resources → Mistake Book → Tests → Chatbot → Report.

The AI assistant is a rule-based demo, so it works without an external API key. This matches the project review's rule-based intelligent analysis approach.
