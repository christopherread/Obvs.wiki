## Getting Started

To use Obvs you must choose two things:
* a transport across which to send the messages, e.g. ActiveMQ
* a serialization format for your messages, e.g. JSON

All packages can be installed from [NuGet.org](https://www.nuget.org/packages?q=obvs) with CI builds hosted on [MyGet.org](https://www.myget.org/feed/Packages/inter8ection).

## Transports

Obvs currently supports [ActiveMQ](https://github.com/inter8ection/Obvs.ActiveMQ), [NetMQ](https://github.com/inter8ection/Obvs.NetMQ), and [RabbitMQ](https://github.com/inter8ection/Obvs.RabbitMQ)

## Serialization

Obvs supports multiple serialization formats, including JSON, XML, and ProtoBuf. You can find the code [here](https://github.com/inter8ection/Obvs.Serialization). It can also be easily extended by implementing your own custom serializers.