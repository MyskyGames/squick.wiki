## About squick

A highly scalable, high-performance, high-availability, cross-platform (Windows, Linux, MacOS) server-side framework. This framework is co-written using C++23 and Lua languages, surport c++ & lua coroutine feature, and the framework is split into the kernel layer, node layer and business layer to improve the scalability and maintainability of the program. Split business functions to run on different nodes to achieve decoupling of different functions and efficient utilization of resources. Using dynamic load balancing algorithms, tasks can be effectively distributed among different nodes to ensure system stability and performance.



## Server-side architecture

Connections

![img](F:\PWNSKY\Github\squick\docs\images\object_connections.png)

RPC communication method between servers

<img src="./docs/images/server_to_server_rpc.png" alt="img" style="zoom: 33%;" />





## Quick Start

[Windows](https://github.com/pwnsky/squick/wiki/Develop-on-windows)

[Linux](https://github.com/pwnsky/squick/wiki/Develop-on-linux)

[MacOS](https://github.com/pwnsky/squick/wiki/Develop-on-macos)

[Docker](https://github.com/pwnsky/squick/wiki/Develop-on-docker)