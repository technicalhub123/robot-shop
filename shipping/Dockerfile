#
# Build
#
FROM debian:11 AS build

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates-java \
        maven && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/* && \
    update-ca-certificates -f

WORKDIR /opt/shipping

COPY pom.xml /opt/shipping/
RUN mvn dependency:resolve

COPY src /opt/shipping/src/
# YEH NAYI LINE ADD KAREIN
COPY src/main/resources/application.properties /opt/shipping/src/main/resources/application.properties

RUN mvn package

#
# Run
#
FROM openjdk:8-jdk

EXPOSE 8080

WORKDIR /opt/shipping

ENV CART_ENDPOINT=cart:8080
ENV DB_HOST=mysql

COPY --from=build /opt/shipping/target/shipping-1.0.jar shipping.jar

CMD [ "java", "-Xmn256m", "-Xmx768m", "-jar", "shipping.jar" ]
