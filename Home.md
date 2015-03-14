## Using Obvs

To use Obvs you must choose two things:
* a transport across which to send the messages
* a serialization format for your messages

## Transports

Obvs currently supports two transports, [ActiveMQ](https://github.com/inter8ection/Obvs.ActiveMQ) and [NetMQ](https://github.com/inter8ection/Obvs.NetMQ).

## Serialization

Obvs supports multiple serialization formats, in including JSON, XML, and ProtoBuf. You can find the code [here](https://github.com/inter8ection/Obvs.Serialization). It can also be easily extended by implementing your own custom serializers.