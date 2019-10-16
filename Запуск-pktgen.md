Запихать в скрипт
/etc/default/grub CMDLINE_LINUX isolcpus=2-3
update-grub

sudo ./pktgen -c 0x3 -n 4 -- -P -m "1.0" -f /home/examples/vagrant/examples/l2_switch/generator.pkt

*   -c COREMASK         Hexadecimal bitmask of cores to run on
*   -n CHANNELS         Number of memory channels
*   -P           Enable PROMISCUOUS mode on all ports
*   -m <string>  matrix for mapping ports to logical cores
*       1.0, 2.1, 3.2                 - core 1 handles port 0 rx/tx,
*                                       core 2 handles port 1 rx/tx
*                                       core 3 handles port 2 rx/tx
*  -f filename  Command file (.pkt) to execute or a Lua script (.lua) file

Описание всех параметров командной строки: https://pktgen-dpdk.readthedocs.io/en/latest/usage_eal.html