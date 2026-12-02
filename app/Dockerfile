# Giai đoạn 1: Build ứng dụng bằng Gradle và JDK 17, đồng thời tạo JRE gọn nhẹ bằng jlink
FROM gradle:8.10.2-jdk17-alpine AS build
WORKDIR /workspace

COPY build.gradle settings.gradle ./
RUN gradle dependencies --no-daemon || true

COPY src ./src
RUN gradle bootJar --no-daemon && \
    jlink \
      --add-modules java.se,jdk.unsupported,jdk.crypto.ec,jdk.management,jdk.zipfs \
      --strip-debug \
      --no-man-pages \
      --no-header-files \
      --compress=2 \
      --output /opt/jre

# Giai đoạn 2: Chạy ứng dụng chỉ với JRE 17 và tệp jar (không JDK, Gradle, mã nguồn)
FROM alpine:3.21
WORKDIR /app

RUN apk add --no-cache tzdata && \
    addgroup -S shoplite && \
    adduser -S shoplite -G shoplite

ENV JAVA_HOME=/opt/jre
ENV PATH="${JAVA_HOME}/bin:${PATH}"

COPY --from=build /opt/jre /opt/jre
COPY --from=build /workspace/build/libs/shoplite.jar /app/shoplite.jar

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

USER shoplite

EXPOSE 8080

HEALTHCHECK --interval=10s --timeout=3s --start-period=20s --retries=5 \
  CMD wget -qO- "http://127.0.0.1:${SERVER_PORT:-8080}/actuator/health" | grep -q '"UP"' || exit 1

ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]
