FROM 192.168.65.254:5056/base/ubi8-minimal:8.10-1792742827

RUN microdnf install -y sqlite sqlite-devel util-linux libpng python3 && microdnf clean all

COPY app.sh /usr/local/bin/app.sh
CMD ["/usr/local/bin/app.sh"]
