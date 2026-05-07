# ???? 1: ?????????? Java-??????????
FROM eclipse-temurin:11-jdk AS builder
WORKDIR /app
COPY calc/Calc.java .
RUN javac Calc.java
RUN jar cfe calc.jar Calc Calc.class Calc\$ButtonListener.class

# ???? 2: ????????? ????? ? VNC
FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
    xvfb \
    x11vnc \
    fluxbox \
    novnc \
    websockify \
    openjdk-11-jre \
    libxrender1 \
    libxtst6 \
    libxi6 \
    libfreetype6 \
    fontconfig \
    && rm -rf /var/lib/apt/lists/*

COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

WORKDIR /app
COPY --from=builder /app/calc.jar .

EXPOSE 5900 6080

ENTRYPOINT ["/entrypoint.sh"]
CMD ["java", "-jar", "calc.jar"]