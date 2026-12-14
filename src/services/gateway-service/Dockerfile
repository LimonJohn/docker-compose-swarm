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
EXPOSE 8087
CMD java -jar app.jar
