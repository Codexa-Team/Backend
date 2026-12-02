FROM grafana/grafana:11.2.2

ENV GF_USERS_ALLOW_SIGN_UP=false \
    GF_AUTH_ANONYMOUS_ENABLED=true \
    GF_AUTH_ANONYMOUS_ORG_ROLE=Viewer \
    GF_PATHS_DATA=/tmp/grafana/data \
    GF_PATHS_LOGS=/tmp/grafana/logs \
    GF_PATHS_PLUGINS=/tmp/grafana/plugins \
    GF_DASHBOARDS_DEFAULT_HOME_DASHBOARD_PATH=/etc/grafana/provisioning/dashboards/renticar-dashboard.json \
    PROMETHEUS_URL=http://renticar-prometheus:9090

COPY provisioning /etc/grafana/provisioning

EXPOSE 3000

ENTRYPOINT ["/bin/sh", "-c"]
CMD ["mkdir -p /tmp/grafana/data /tmp/grafana/logs /tmp/grafana/plugins && export GF_SERVER_HTTP_PORT=${PORT:-3000} && exec /run.sh"]
