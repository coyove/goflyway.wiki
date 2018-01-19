`v1.0.11g`

goflyway默认启用UDP中继功能，若要禁止，需在服务端显式指定`-disable-udp`。

目前该功能只在Discord、Chrome（QUIC）等软件中测试过（使用SocksCap64和SSTap），且不会区分国内外流量（默认全局）。

goflyway使用的是UDP over TCP的传输方式，`-udp-tcp N`可以指定使用N个TCP连接来承载1个UDP连接（默认N=1），您可以适当调整该值优化传输速度。用语“TCP连接”在这里泛指用于连接goflyway客户端和服务端的网络连接。