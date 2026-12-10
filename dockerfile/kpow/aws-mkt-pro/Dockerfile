FROM dhi.io/amazoncorretto:25-alpine3.23

ARG VERSION
ARG RELEASE

LABEL name="Kpow for Apache Kafka" \
      maintainer="support@factorhouse.io" \
      vendor="Factor House" \
      version=$VERSION \
      release=$RELEASE \
      summary="Kpow is a toolkit for engineers who build, manage, and maintain systems powered by Apache Kafka." \
      description="Kpow features a rich data-oriented UI, specialized dashboards that deliver instant visibility into Kafka Clusters, Schema Registries, and Connect Installations, and developer tools that allow engineers to get to the heart of their systems quickly."

COPY resources/eula-kpow.txt /licenses/eula.txt
COPY target/kpow-java25-aws-mkt-hourly-standalone.jar /opt/factorhouse/lib/kpow.jar

EXPOSE 3000

ENTRYPOINT ["java"]

CMD ["-server", \
     "-Dorg.xerial.snappy.tempdir=/tmp", \
     "-XX:MaxInlineLevel=15", \
     "-Djava.awt.headless=true", \
     "-XX:InitialRAMPercentage=70", \
     "-XX:MaxRAMPercentage=70", \
     "--sun-misc-unsafe-memory-access=allow", \
     "--enable-native-access=ALL-UNNAMED", \
     "-XX:+UseCompactObjectHeaders", \
     "-XX:+UseStringDeduplication", \
     "-jar", \
     "/opt/factorhouse/lib/kpow.jar"]
