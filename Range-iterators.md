By default the [Range](https://github.com/Dormilich/network-objects/wiki/Range) object is not iterable.
There are two extensions that define iteration behaviour.

## NetRange

An extension of the `Range` object that allows iteration over the range’s network list.

## IpRange

An extension of the `Range` object that allows iteration over the range’s IPs. Be aware that IPv6 ranges can contain a lot of IPs and hence iterating over them might not be the best idea.