FROM atlassian/jira-software:latest

USER root
RUN apt-get update -y && apt-get install -y --no-install-recommends postgresql-client \
    && rm -rf /var/lib/apt/lists/*

COPY ./dbconfig.xml ./quickreload-5.0.6.jar ./quickreload.properties /opt/

COPY ./start.sh /opt/start.sh
RUN chmod +x /opt/start.sh

CMD ["/opt/start.sh"]
