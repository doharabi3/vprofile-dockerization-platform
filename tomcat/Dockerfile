# Single-stage build: compile and run in this one image.
FROM tomcat:9-jdk8-temurin
USER root
RUN apt-get update && apt-get install -y --no-install-recommends maven curl \
    && rm -rf /var/lib/apt/lists/* \
    && groupadd -g 10001 app && useradd -u 10001 -g app -M -s /usr/sbin/nologin app \
    && rm -rf /usr/local/tomcat/webapps/* /usr/local/tomcat/webapps.dist \
    && install -d -o app -g app /usr/local/tomcat/tmpFiles
WORKDIR /opt/build
COPY pom.xml .
COPY src ./src
# Package the original source without compiling or running its legacy test suite.
RUN mvn -B -ntp -Dmaven.test.skip=true clean package \
    && mkdir -p /usr/local/tomcat/webapps/ROOT \
    && cd /usr/local/tomcat/webapps/ROOT && jar -xf /opt/build/target/vprofile-v2.war \
    && rm -rf /opt/build /root/.m2
RUN chown -R app:app /usr/local/tomcat/temp /usr/local/tomcat/work /usr/local/tomcat/logs \
    && sed -i 's/<Server port="8005"/<Server port="-1"/' /usr/local/tomcat/conf/server.xml
WORKDIR /usr/local/tomcat
USER 10001:10001
EXPOSE 8080
CMD ["catalina.sh", "run"]

