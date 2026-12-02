FROM prom/prometheus:v2.54.1

COPY prometheus.render.yml /etc/prometheus/prometheus.yml
COPY alert_rules.yml /etc/prometheus/alert_rules.yml

EXPOSE 9090

ENTRYPOINT ["/bin/sh", "-c"]
CMD ["exec /bin/prometheus --config.file=/etc/prometheus/prometheus.yml --storage.tsdb.path=/tmp/prometheus --web.listen-address=0.0.0.0:${PORT:-9090}"]
