FROM dhi.io/amazoncorretto:25-alpine3.23

ARG VERSION
ARG RELEASE

LABEL name="Factor Platform" \
      maintainer="support@factorhouse.io" \
      vendor="Factor House" \
      version=$VERSION \
      release=$RELEASE \
      summary="Empower engineers, analysts and business leaders with a platform that unifies management of your entire data ecosystem, starting with Apache Kafka®, Flink®, Iceberg®, and Spark®." \
      description="A unified control plane for real-time data streaming that brings together Apache Kafka®, Apache Flink®, and beyond. Built for scale, engineered for speed. Factor Platform delivers full visibility and control across technologies, regions, and teams."

COPY resources/eula-factor-platform.txt /licenses/eula.txt
COPY target/platform-java25-standalone.jar /opt/factorhouse/lib/factor-platform.jar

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
     "/opt/factorhouse/lib/factor-platform.jar"]
