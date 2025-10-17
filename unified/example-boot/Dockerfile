FROM java:21

WORKDIR /example-boot

ARG JAR_FILE=example-boot.jar

COPY ${JAR_FILE} app.jar

EXPOSE 9999

ENV TZ=Asia/Shanghai JAVA_OPTS="-Djava.security.egd=file:/dev/./urandom"

CMD  java $JAVA_OPTS -jar app.jar
