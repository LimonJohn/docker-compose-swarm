FROM eclipse-temurin:8-jdk-alpine AS build
WORKDIR /src
ENV MAVEN_OPTS=-Djdk.tls.client.protocols=TLSv1.2
COPY mvnw pom.xml ./
COPY .mvn ./.mvn/
RUN ./mvnw dependency:go-offline
COPY src ./src
RUN ./mvnw package -DskipTests

FROM eclipse-temurin:8-jre-alpine AS run
WORKDIR /src
RUN apk add --no-cache bash
COPY --from=build /src/target/*.jar ./app.jar
COPY wait-for-it.sh ./
ENV POSTGRES_HOST=127.0.0.1\
    POSTGRES_PORT=5432\
    POSTGRES_USER=postgres\
    POSTGRES_PASSWORD=postgres\
    POSTGRES_DB=reservations_db
EXPOSE 8083
CMD bash /src/wait-for-it.sh -h 127.0.0.1 -p 5432 -- bash /src/wait-for-it.sh -h 127.0.0.1 -p 5672 -- java -jar app.jar
