# IP

An object to work with IPs.

### Supported input formats
- IPv4 & IPv6 addresses (`'192.168.2.1'`, `'2001:db8:85a3::'`)
- zero-padded IP addresses (`'192.168.002.001'`)
- binary IP representation (`'11000000101010000000001000000001'`)
- decimal IP representation (`3232236033`)
- hexadecimal IP representation (`'c0a80201'`)
- objects implementing `IpInterface`
- _in_addr_ (byte stream) format

`new IP(...)` throws a `RuntimeException` if the input cannot be parsed.

## Supported interfaces
- [JsonSerializable](http://php.net/JsonSerializable), returns the IP address.
- [IpInterface](https://github.com/Dormilich/network-interfaces/blob/master/src/IpInterface.php)

## getVersion()

Returns the version number (`4` or `6`) of the IP address.

```php
integer public function IP::getVersion ()
```

## toBin()

Returns the binary representation of the IP address.

```php
string public function IP::toBin ()
```

## toDec()

Returns the decimal representation of the IP address. IPv4 addresses are returned as an integer value, 
IPv6 addresses as a string value.

```php
string|integer public function IP::toDec ()
```

## toHex()

Returns the hexadecimal representation of the IP address.

```php
string public function IP::toHex ()
```

## inAddr()

Returns the binary string of the IP address. Cf. [inet_pton()](http://php.net/inet-pton).

```php
string public function IP::inAddr ()
```

## next()

Returns the next IP address.

```php
IpInterface public function IP::next ()
```

## prev()

Returns the previous IP address.

```php
IpInterface public function IP::prev ()
```

## is()

Returns `true` if both IP addresses are equal.

```php
boolean public function IP::is ()
```

## gt()

Returns `true` if the compared IP address is greater than the IP address.

```php
boolean public function IP::gt ( IpInterface $ip )
```

## lt()

Returns `true` if the compared IP address is smaller than the IP address.

```php
boolean public function IP::lt ( IpInterface $ip )
```