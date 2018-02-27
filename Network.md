# Network

An object to work with networks.

### Supported input formats
- a CIDR (`'192.168.2.1/29'`)
- an IP address
- an object implementing `NetworkInterface`

`new Network(...)` throws a `RuntimeException` if the IP part cannot be parsed or the prefix length is invalid.

## Supported interfaces
- [JsonSerializable](http://php.net/JsonSerializable), returns the network CIDR.
- [NetworkInterface](https://github.com/Dormilich/network-interfaces/blob/master/src/NetworkInterface.php)
- [RangeInterface](https://github.com/Dormilich/network-interfaces/blob/master/src/RangeInterface.php)

## getNetwork()

Get the network address object.

```php
IpInterface public function Network::getNetwork ()
```

## getBroadcast()

Get the broadcast address object.

```php
IpInterface public function Network::getBroadcast ()
```

## getNetmask()

Get the netmask address object.

```php
IpInterface public function Network::getNetmask ()
```

## getPrefixLength()

Get the prefix length of the network.

```php
integer public function Network::getPrefixLength ()
```

## getCIDR()

Get the CIDR of the network.

```php
string public function Network::getCIDR ()
```

## getFirstIP()

Get the IP object for the first IP address in the network.

```php
IpInterface public function Network::getFirstIP ()
```

## getLastIP()

Get the IP object for the last IP address in the network.

```php
IpInterface public function Network::getLastIP ()
```

## getHosts()

Returns a range of usable (host) IPs. For IPv6 this includes all IPs, for IPv4 this excludes the network and broadcast addresses.

```php
RangeInterface public function Network::getHosts ()
```

## count()

Returns the number of IPs in the network. Since for IPv6 networks this can exceed the integer range, the count is returned as a string.

```php
string public function Network::count ()
```

## getNetworks()

Returns a copy of this network.

```php
NetworkInterface[] public function Network::getNetworks ()
```
