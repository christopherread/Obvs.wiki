## Getting Started

To use Obvs you must choose two things:
* a transport across which to send the messages
* a serialization format for your messages

All packages can be installed from [NuGet.org](https://www.nuget.org/packages?q=obvs) with CI builds hosted on [MyGet.org](https://www.myget.org/feed/Packages/inter8ection).

To install Obvs using ActiveMQ and JSON:
1. Open package manager console
2. install-package Obvs.ActiveMQ
3. install-package Obvs.Serialization.Json

## Transports

Obvs currently supports two transports, [ActiveMQ](https://github.com/inter8ection/Obvs.ActiveMQ) and [NetMQ](https://github.com/inter8ection/Obvs.NetMQ).

## Serialization

Obvs supports multiple serialization formats, including JSON, XML, and ProtoBuf. You can find the code [here](https://github.com/inter8ection/Obvs.Serialization). It can also be easily extended by implementing your own custom serializers.