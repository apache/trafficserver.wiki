# Building the HTTP/3 tools and libraries
## Install package dependencies
    # Fedora or RHEL
    sudo dnf -y install libev-devel jemalloc-devel python2-devel install libxml2-devel c-ares-devel libevent-devel jansson-devel zlib-devel systemd-devel
    # Ubuntu
    sudo apt -y install libev-dev libjemalloc-dev python2-dev libxml2-dev libpython2-dev libc-ares-dev libsystemd-dev libevent-dev libjansson-dev zlib1g-dev

# Build and install the HTTP/3 tools and libraries
    git clone git@github.com:apache/trafficserver.git
    cd trafficserver
    git checkout -b 10-Dev
    cd tools
    ./build_h3_tools.sh
    # There will be HTTTP/3 versions of curl and h2load under the /opt/bin directory

# Building trafficserver with HTTP/3 support
    mkdir target
    cd target
    # gcc build
    ../configure --prefix=/opt/ats --enable-ccache --enable-werror --enable-experimental-plugins --enable-example-plugins --with-quiche=/opt/quiche -- 
    enable-expensive-tests
    # ASAN build with clang
    LUAJIT_CFLAGS=-Wno-unused-command-line-argument CC=/bin/clang CXX=/bin/clang++ CLANG_TIDY=/bin/clang-tidy ../configure --prefix=/opt/ats --enable-ccache --enable-werror --enable-experimental-plugins --enable-example-plugins --with-quiche=/opt/quiche --enable-asan --enable-expensive-tests

# Configuring trafficserver with HTTP/3 support
