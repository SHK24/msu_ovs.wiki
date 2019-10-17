Запихать в скрипт

1. P4-fork 
./configure --with-dpdk=/root/ovs/deps/dpdk CFLAGS="-g -O0 -Wno-cast-align" p4inputfile=./include/p4/examples/l2_switch/l2_switch.p4 p4outputdir=./include/p4/src --prefix=/usr

2. Mainline - ./configure --with-dpdk=/root/ovs/deps/dpdk --prefix=/usr

make -j2 && make install