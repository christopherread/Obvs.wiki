## Updates/Roadmap

### 5.X _incomplete_
* .NET Standard support

### 4.X _released_
* New .csproj format to support .NET Core/Standard in the future.
* Replaces old Rx-* packages with System.Reactive.* packages

### 3.X
* Legacy

## Getting Started

To use Obvs you must choose two things:
* a transport across which to send the messages, e.g. ActiveMQ
* a serialization format for your messages, e.g. JSON

All packages can be installed from [NuGet.org](https://www.nuget.org/packages?q=obvs) with CI builds hosted on [AppVeyor](https://ci.appveyor.com/nuget/obvs).

## Transports

Obvs currently supports [ActiveMQ](https://github.com/inter8ection/Obvs.ActiveMQ), [NetMQ](https://github.com/inter8ection/Obvs.NetMQ), [RabbitMQ](https://github.com/inter8ection/Obvs.RabbitMQ), [NATS](https://github.com/inter8ection/Obvs.NATS), [Azure ServiceBus](https://github.com/drub0y/Obvs.AzureServiceBus)

And some experimental ones: [EventStore](https://github.com/megakid/Obvs.EventStore) and [Kafka](https://github.com/megakid/Obvs.Kafka)

## Serialization

Obvs supports multiple serialization formats, including JSON, XML, and ProtoBuf. You can find the code [here](https://github.com/inter8ection/Obvs.Serialization). It can also be easily extended by implementing your own custom serializers.