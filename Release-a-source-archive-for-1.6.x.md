```shell
#!/bin/sh

VERSION="$1"

cd celestia-1.6
libtoolize
autoreconf -f
cd ..

tar cJf celestia-$VERSION.tar.xz \
    --exclude-backups \
    --exclude-vcs \
    --exclude=autom4te.cache \
    --exclude-vcs-ignores \
    --exclude=.git \
    --owner=root \
    --group=root \
    --transform "s/^celestia-1.6/celestia-$VERSION/" \
    celestia-1.6/
```