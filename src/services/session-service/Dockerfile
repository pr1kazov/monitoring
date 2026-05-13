#stage build
FROM maven:3.8-openjdk-8 AS builder

WORKDIR /app

# Копируем pom.xml для кэширования зависимостей
COPY pom.xml .

# Скачиваем все зависимости (этот слой будет кэшироваться)
RUN mvn dependency:go-offline

# Копируем исходный код
COPY src src

# Собираем JAR
RUN mvn package -DskipTests

#stage RUN
FROM eclipse-temurin:8-jre-focal

WORKDIR /app

# Копируем JAR из стадии сборки
COPY --from=builder /app/target/*.jar app.jar

# Порт (меняйте для каждого сервиса)
EXPOSE 8081

# Запускаем приложение
ENTRYPOINT ["java", "-jar", "app.jar"]
