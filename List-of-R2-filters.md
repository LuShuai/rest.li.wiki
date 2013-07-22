### Compression filter
See: https://github.com/linkedin/rest.li/tree/master/r2/src/main/java/com/linkedin/r2/filter/compression

Client:
* Add an HTTP Accept-Encoding header to its outbound requests.
* On inbound responses, the filter would read the Content-Encoding header and decompress the payload accordingly.

Server:
* The server's compression filter can read the inbound request's Accept-Encoding header and store it as a local attribute.
* When the server response is ready to go, the filter can intercept the outbound response, compress it, and send the compressed payload off with the corresponding HTTP Content-Encoding header.

Currently supports Gzip, DEFLATE, bzip2, Snappy.

The server/client filter supports the standard HTTP protocol closely with one exception: normally, identity can be explicitly banned by setting the quality value to 0. This set of filters opts to use identity if the following case applies:

* Compression makes the payload longer for whatever reason.
* identity is the default when ANY is specified even if identity is explicitly banned; this is to ensure that server does not return something unintelligible to the client.