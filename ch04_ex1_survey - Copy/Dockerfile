FROM tomcat:10.1-jdk17

# Remove default webapps to ensure only our app is deployed
RUN rm -rf /usr/local/tomcat/webapps/*

# Copy the project's `web` directory into Tomcat ROOT
# The workspace project has the web content in the `web/` folder
COPY ./web /usr/local/tomcat/webapps/ROOT

# Expose the standard Tomcat port
EXPOSE 8080

# Start Tomcat
CMD ["catalina.sh", "run"]
