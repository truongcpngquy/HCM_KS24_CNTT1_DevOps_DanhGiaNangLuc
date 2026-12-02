FROM gradle:8.8-jdk17-alpine AS build
WORKDIR /workspace
COPY build.gradle settings.gradle ./

RUN gradle dependencies --no-daemon || true
COPY src ./src
RUN gradle bootJar --no-daemon

FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

RUN addgroup -S shop && adduser -S shop -G shop

COPY --from=build --chown=shop:shop /workspace/build/libs/shoplite.jar app.jar

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

USER shop
EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]