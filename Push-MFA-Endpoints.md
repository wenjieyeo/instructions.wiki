
## Push MFA Endpoints

> **Note**

> User can only one prompt device.
> Multiple users can be connected a single device


### GET /mfa/push/generate/
#### Response
```json
{
    "result":true,
    "public_key":"public key"
}
```

### GET /mfa/push/email/
#### Response
```json
{
    "result": true
}
```

server emails the QR code with following data:
```json
{
    "n":"user's email",
    "pk":"public_key"
}
```

### POST /mfa/push/add/:session_uuid/
#### Request Body
```
{
    "payload":"payload_encoded_encrypted", /* encrypted data with server side public key only */
}
```

#### payload (plain)
```json
{
    "key": "client side public key",
    "sns_endpoint_arn": "sns endpoint arn"
}
```
#### Response
```json
{
    "result": true
}
```
#### Discussion
**payload_encoded_encrypted** is Base 64 encoded of encrypted payload data.
```code
payload_encoded_encrypted = base64_encoded ( box.encrypt ( payload_plain ) )
```

reference: HEADER_WRAPPED_PUBLIC_KEY

### POST /mfa/push/message/:session_uuid/
#### Request Body
```
{
    "payload":"payload_encoded_encrypted" // encrypted with server side public key and client side private key
}
```

#### payload - Access Response (plain)
```
{
    "request_id":"",
    "sns_endpoint_arn":"", //mobile will send, no matter whether you use or not
    "approved_until":"",
    "access_response":{
        "approved":true
    }
}
```
#### payload - Unpair Response (plain)
```
{
    "request_id":"",
    "sns_endpoint_arn":"", //mobile will send, no matter whether you use or not
    "unpair_response":{} // empty
}
```

#### Response
```json
{
    "result": true
}
```

#### Reference:
    * protocol.go -> type Response struct
    *

### Sending push notification
There are 2 type of notifications: access request notification & unpair request notification. We can ignore unpair request notification for now.

```json
{
    "aps": {
        "session_uuid": "session_uuid, you know how to generate it",
        "c": "base64 encoded string of encrypted data"
    }
}
```

data - Access Request (plain) :
```
{
    "request_id": "",
    "unix_seconds":"",
    "access_request":{} // empty
}
```

data - Unpair Request (plain) :
```
{
    "request_id": "",
    "unix_seconds":"",
    "unpair_request":{} // empty
}
```

#### Reference:
protocol.go -> func NewRequest() (request Request, err error)

