Contents
===
This wiki documents the LegionPE API. Please [create an issue](../issues) if you have any requests or found any bugs.

1. [Overview of the API](#Overview)
1. [Accounts and authentication](Accounts)
1. [User information](User)

Overview
===
Requests should be sent in HTTP format to `http://legionpvp.eu/api/*`.

In this documentation, each component consists of _parameters_ and _response data_.

Parameters are data sent using GET or POST.

The response of each successful request is like this:

```json
{
  "status": true,
  "error": null,
  "data": responseData
}
```

where `responseData` is an object with the structure as described in _response data_.

For each unsuccessful request, the response is like this:

```json
{
  "status": false,
  "error": errorMessage,
  "data": null
}
```

where `errorMessage` is a string containing a human-readable error information. It should be directly displayed to the user. However, it may also show mistakes done by the developer of the client.

In order to make it easier for developers to read, an extra GET parameter `pretty` (value-insensitive) can be used to make the result JSON data formatted with spaces and line breaks.

# Termininology
Some terms used in this documentation are defined in [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt) and [RFC 6919](https://www.ietf.org/rfc/rfc6919.txt). JSON standards are from [PHP function json_encode](http://php.net/json-encode), which conforms to [RFC 7159](http://ietf.org/rfc/rfc7159.txt).