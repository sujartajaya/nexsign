
FROM mysql:8.4

LABEL maintainer="NexSign Development"
LABEL description="NexSign MySQL Database Server"

# Copy custom MySQL configuration
COPY my.cnf /etc/mysql/conf.d/nexsign.cnf

# Set secure file permissions
RUN chmod 644 /etc/mysql/conf.d/nexsign.cnf \
    && chown root:root /etc/mysql/conf.d/nexsign.cnf

EXPOSE 3306
