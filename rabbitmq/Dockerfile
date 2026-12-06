FROM rabbitmq:4.1
USER root
RUN chown -R rabbitmq:rabbitmq /var/lib/rabbitmq
COPY rabbitmq.conf /etc/rabbitmq/rabbitmq.conf
USER rabbitmq
