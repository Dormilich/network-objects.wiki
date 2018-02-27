# Range

An object to work with IP ranges.

### Supported input formats
- start & end IP (object)
- CIDR (`'192.168.2.0/29'`)
- IP range string (`'192.168.2.1 - 192.168.2.6'`)
- an object implementing `NetworkInterface` or `RangeInterface`

`new Range(...)` throws a `RuntimeException` if the IPs cannot be parsed or have a different version.

## Supported interfaces
- [JsonSerializable](http://php.net/JsonSerializable), returns an object with the first & last IP address.
- [RangeInterface](https://github.com/Dormilich/network-interfaces/blob/master/src/RangeInterface.php)

## getFirstIP()

Get the IP object for the first IP address in the range.

```php
IpInterface public function Range::getFirstIP ()
```

## getLastIP()

Get the IP object for the last IP address in the range.

```php
IpInterface public function Range::getLastIP ()
```

## count()

Returns the number of IPs in the range. Since for IPv6 networks this can exceed the integer range, the count is returned as a string.

```php
string public function Range::count ()
```

## getNetworks()

Returns a list of networks that cover the IP range.

```php
NetworkInterface[] public function Range::getNetworks ()
```

## contains()

Tests whether an IP, network, or range is contained in this range. It accepts any input format valid for the Range constructor.
This method throws a `RuntimeException` if the input cannot be parsed.

```php
boolean public function Range::contains ( mixed $input )
```


