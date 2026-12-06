FROM mariadb:11.4
USER root
RUN chown -R mysql:mysql /var/lib/mysql /run/mysqld
COPY src/main/resources/db_backup.sql /docker-entrypoint-initdb.d/01-db-backup.sql
USER mysql
CMD ["mariadbd", "--innodb-buffer-pool-size=128M", "--max-connections=75"]
