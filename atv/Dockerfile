from bitxeno/atvloadly:latest as atv
run for f in \
    /entrypoint.sh \
    /lib/lsb/init-functions \
    /bin/sh \
    /bin/mkdir \
    /bin/rm \
    /bin/cp \
    /bin/ls \
    /bin/dash \
    /bin/ln \
    /data/lockdown \
    /keep \
    /var/lib/lockdown \
    /usr/bin/plumesign \
    /usr/bin/atvloadly \
        /etc/ssl/certs/ca-certificates.crt \
        /usr/share/zoneinfo/Asia/Shanghai \
        /lib/x86_64-linux-gnu/libdl.so.2 \
        /lib/x86_64-linux-gnu/libpthread.so.0 \
    /lib/x86_64-linux-gnu/ld-linux-x86-64.so.2 \
/lib64/ld-linux-x86-64.so.2 \
/lib/x86_64-linux-gnu/libselinux.so.1 \
/lib/x86_64-linux-gnu/libpcre2-8.so.0 \
/lib/x86_64-linux-gnu/libpcre2-8.so.0.10.4 \
    /lib/x86_64-linux-gnu/libgcc_s.so.1 \
    /lib/x86_64-linux-gnu/libm.so.6 \
    /lib/x86_64-linux-gnu/libavahi-client.so.3* \
    /lib/x86_64-linux-gnu/libavahi-common.so.3* \
    /lib/x86_64-linux-gnu/libc.so.6 \
    /lib/x86_64-linux-gnu/libstdc++.so.6* \
    ; do \
        mkdir -p "/runtime$(dirname "$f")"; \
        cp -a "$f" "/runtime$f"; \
    done
from scratch
copy  --from=atv /runtime /
env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
env HOME=/root
entrypoint /entrypoint.sh
volume /data
