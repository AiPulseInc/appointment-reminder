# SMSAPI Documentation

Official API documentation scraped from: https://www.smsapi.pl/docs/

## Table of Contents
- [Authentication & Setup](#authentication--setup)
- [API Endpoints](#api-endpoints)
- [SMS Messaging](#sms-messaging)
- [MMS & VMS](#mms--vms)
- [Templates](#templates)
- [Contact Management](#contact-management)
- [HLR (Phone Number Validation)](#hlr-phone-number-validation)
- [Account & Balance](#account--balance)
- [Callback Reporting](#callback-reporting)
- [Response Format](#response-format)
- [Additional Features](#additional-features)
- [Client Libraries](#client-libraries)

---

## Authentication & Setup

### OAuth 2.0 Authorization

SMSAPI uses OAuth 2.0 for authentication. All API requests require an authorization header.

**Authorization Header:**
```
Authorization: Bearer {token_api_oauth}
```

**Generate Tokens:**
- Visit the [API Tokens panel](https://ssl.smsapi.pl/react/oauth/manage)
- Create OAuth2 application and obtain credentials
- Exchange authorization code for access token

### API Endpoints

**Primary API URL:**
```
https://api.smsapi.pl/
```

**Backup API URL:**
```
https://api2.smsapi.pl/
```

### Rate Limits & Requirements

- **Rate Limit**: 100 requests per second per IP address
- **Required TLS Version**: 1.2 or higher
- **Response Formats**: JSON, XML, or plain text

---

## API Endpoints

### Base URLs
- Primary: `https://api.smsapi.pl/`
- Backup: `https://api2.smsapi.pl/`

### Common Parameters

All requests support the following common parameters:

| Parameter | Type | Description |
|-----------|------|-------------|
| `format` | string | Response format: `json`, `xml`, or `text` (default) |
| `encoding` | string | Character encoding: `utf-8` (recommended), `iso-8859-2`, etc. |
| `normalize` | int | Normalize diacritics: `0` (disabled), `1` (enabled) |
| `nounicode` | int | Remove unicode characters: `0` (disabled), `1` (enabled) |

---

## SMS Messaging

### Send Single SMS

**Endpoint:** `POST /sms.do`

**Required Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `to` | string | Recipient phone number (e.g., `48500500500`) |
| `from` | string | Sender name (max 11 chars alphanumeric or 16 numeric) |
| `message` | string | Message content (max 1530 characters) |

**Optional Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `encoding` | string | Character encoding (default: `utf-8`) |
| `fast` | int | Fast/priority delivery: `0` (normal), `1` (fast, 1.5x cost) |
| `date` | string | Schedule delivery (unix timestamp or ISO 8601) |
| `idx` | string | User-defined identifier for tracking |
| `check_idx` | int | Verify if idx already exists: `0` (no), `1` (yes) |
| `notify_url` | string | Callback URL for delivery reports |
| `partner_id` | string | Partner identifier |
| `details` | int | Include detailed response: `0` (no), `1` (yes) |
| `datacoding` | string | Data coding scheme |
| `udh` | string | User Data Header for binary messages |

**Example Request:**

```bash
POST https://api.smsapi.pl/sms.do
Authorization: Bearer {access_token}
Content-Type: application/x-www-form-urlencoded

to=48500500500&from=Test&message=Hello from SMSAPI!&encoding=utf-8&fast=1
```

**Example Response (JSON):**

```json
{
  "count": 1,
  "list": [
    {
      "id": "2019100112345678",
      "points": 0.04,
      "number": "48500500500",
      "status": "QUEUE"
    }
  ]
}
```

### Send Bulk SMS

Send to multiple recipients by providing comma-separated phone numbers in the `to` parameter:

```
to=48500500500,48600600600,48700700700
```

**Response:**

```json
{
  "count": 3,
  "list": [
    {"id": "id1", "points": 0.04, "number": "48500500500", "status": "QUEUE"},
    {"id": "id2", "points": 0.04, "number": "48600600600", "status": "QUEUE"},
    {"id": "id3", "points": 0.04, "number": "48700700700", "status": "QUEUE"}
  ]
}
```

### Scheduled SMS

Schedule message delivery using the `date` parameter:

**Unix timestamp:**
```
date=1609459200
```

**ISO 8601 format:**
```
date=2021-01-01T10:00:00+01:00
```

### Message Length & Cost

- **Standard SMS**: 160 characters (1 SMS)
- **Unicode SMS**: 70 characters (1 SMS)
- **Concatenated SMS**: Messages longer than limits are split automatically
  - Standard: 153 chars per part
  - Unicode: 67 chars per part

**Fast SMS Multiplier:**
- When `fast=1`, message cost is multiplied by 1.5x

---

## MMS & VMS

### Send MMS

**Endpoint:** `POST /mms.do`

**Required Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `to` | string | Recipient phone number |
| `from` | string | Sender name |
| `subject` | string | MMS subject line |
| `smil` | string | SMIL 1.0 formatted content with media references |

**Optional Parameters:**
- `date` - Schedule delivery
- `idx` - Custom identifier
- `notify_url` - Delivery report callback

**SMIL Format:**
SMIL (Synchronized Multimedia Integration Language) 1.0 is required for MMS content.

### Send VMS (Voice SMS)

**Endpoint:** `POST /vms.do`

**Required Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `to` | string | Recipient phone number |
| `from` | string | Sender name |
| `tts` | string | Text-to-speech content OR |
| `file` | string | Audio file URL (WAV, MP3) |

**Optional Parameters:**
- `tts_lector` - Voice: `Agnieszka`, `Jan`, `Ewa`, `Maja`, `Jacek`
- `date` - Schedule delivery
- `tries` - Number of call attempts (1-5)
- `interval` - Interval between attempts in seconds

---

## Templates

Templates allow you to predefine message content with placeholder substitution.

### Create Template

**Endpoint:** `POST /templates`

### Use Template

**Endpoint:** `POST /sms.do`

**Parameters:**
- `template` - Template name
- `param1` - Value for `[%1%]`
- `param2` - Value for `[%2%]`
- `param3` - Value for `[%3%]`
- `param4` - Value for `[%4%]`

**Example:**

```
Template: "Hello [%1%], your appointment is [%2%]."

Request:
template=appointment_reminder&param1=John&param2=tomorrow at 3pm

Result: "Hello John, your appointment is tomorrow at 3pm."
```

---

## Contact Management

### List Contacts

**Endpoint:** `GET /contacts`

**Parameters:**
- `group` - Filter by group name
- `search` - Search by name or phone number

### Add Contact

**Endpoint:** `POST /contacts`

**Parameters:**
- `first_name` - Contact first name
- `last_name` - Contact last name
- `phone_number` - Phone number
- `email` - Email address
- `gender` - Gender: `M`, `F`
- `birthday_date` - Birth date (YYYY-MM-DD)
- `groups` - Comma-separated group names
- Custom fields: `city`, `description`, etc.

### Edit Contact

**Endpoint:** `PUT /contacts/{phone_number}`

### Delete Contact

**Endpoint:** `DELETE /contacts/{phone_number}`

### Contact Groups

**List Groups:** `GET /contacts/groups`
**Create Group:** `POST /contacts/groups`
**Delete Group:** `DELETE /contacts/groups/{group_name}`

### Custom Fields in Messages

Use contact custom fields in messages with placeholders:

```
message=Hello [%kontakt.first_name%], your appointment is today.
```

Available placeholders:
- `[%kontakt.first_name%]`
- `[%kontakt.last_name%]`
- `[%kontakt.email%]`
- `[%kontakt.city%]`
- And any custom fields

---

## HLR (Phone Number Validation)

HLR (Home Location Register) validates phone numbers and provides carrier information.

**Endpoint:** `GET /hlr.do`

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `number` | string | Phone number(s) to validate (comma-separated, max 20) |
| `idx` | string | Custom identifier |
| `notify_url` | string | Callback URL for results |

**Example Request:**

```bash
GET https://api.smsapi.pl/hlr.do?number=48500500500
Authorization: Bearer {access_token}
```

**Response:**

```json
{
  "count": 1,
  "list": [
    {
      "id": "hlr_id",
      "number": "48500500500",
      "status": "QUEUE"
    }
  ]
}
```

**HLR Callback Response:**

```json
{
  "number": "48500500500",
  "status": "DELIVERED",
  "ported": "0",
  "mccmnc": "26002",
  "network": "T-Mobile Poland",
  "country": "Poland"
}
```

---

## Account & Balance

### Get Profile Information

**Endpoint:** `GET /profile`

**Response:**

```json
{
  "username": "your_username",
  "points": 123.45,
  "account_type": "PRE",
  "user_type": "1"
}
```

**Fields:**
- `username` - Account username
- `points` - Current point balance
- `account_type` - `PRE` (prepaid) or `POST` (postpaid)
- `user_type` - User type identifier

---

## Callback Reporting

SMSAPI sends HTTP callbacks for various events.

### Delivery Report Callback

**Callback Types:**
- SMS delivery status
- MMS delivery status
- VMS call status
- Link click tracking
- Received messages (2-way SMS)
- HLR results

**Callback Parameters:**

| Parameter | Description |
|-----------|-------------|
| `MsgId` | Message ID |
| `status` | Delivery status |
| `to` | Recipient number |
| `from` | Sender name |
| `idx` | Custom identifier (if provided) |
| `points` | Message cost |
| `donedate` | Delivery timestamp |

**Delivery Statuses:**
- `QUEUE` - Message queued
- `SENT` - Sent to operator
- `DELIVERED` - Delivered to recipient
- `UNDELIVERED` - Delivery failed
- `REJECTED` - Rejected by operator
- `EXPIRED` - Expired (not delivered within validity period)
- `UNKNOWN` - Unknown status

**Example Callback Request:**

```
POST https://yourserver.com/callback
Content-Type: application/x-www-form-urlencoded

MsgId=2019100112345678&status=DELIVERED&to=48500500500&from=Test&idx=custom123&points=0.04&donedate=1633024800
```

**Required Response:**

Your callback endpoint MUST return the string `"OK"` to prevent retry attempts:

```
HTTP/1.1 200 OK
Content-Type: text/plain

OK
```

---

## Response Format

### JSON Response

Default format when `format=json` parameter is used.

**Success Response:**

```json
{
  "count": 1,
  "list": [
    {
      "id": "message_id",
      "points": 0.04,
      "number": "48500500500",
      "status": "QUEUE"
    }
  ]
}
```

**Error Response:**

```json
{
  "error": 101,
  "message": "Invalid authorization"
}
```

### Error Codes

| Code | Description |
|------|-------------|
| 101 | Invalid authorization (wrong token or expired) |
| 102 | Invalid username or password |
| 103 | Insufficient points balance |
| 104 | No recipient specified |
| 105 | No message content |
| 106 | Invalid sender name |
| 107 | Message too long |
| 108 | Invalid phone number format |
| 109 | Invalid sender name |
| 110 | Message contains prohibited content |
| 111 | Invalid date format |
| 666 | Internal server error |
| 999 | Unknown error |

---

## Additional Features

### Discount Codes

Attach promotional codes to campaigns for tracking:

**Parameter:** `discount` - Discount code identifier

### Link Shortening & Tracking

Generate tracked shortened URLs using the `idz.do` service:

**Placeholder in message:**
```
message=Click here: [%idzdo:https://example.com%]
```

SMSAPI will:
1. Generate shortened URL (e.g., `https://idz.do/abc123`)
2. Track clicks
3. Send callback when link is clicked

**Link Click Callback:**

```
POST https://yourserver.com/callback
id=message_id&url=https://example.com&ip=1.2.3.4&date=1633024800
```

### Opt-Out Functionality

Include unsubscribe links for recipients:

**Placeholder:**
```
message=To unsubscribe, click: [%opt_out_link%]
```

When recipient clicks, they are automatically added to opt-out list and won't receive future messages.

### Email-to-SMS

Send SMS via email using special gateway address:

**Email Address:** `sms.do@smsapi.pl`

**Subject Format:**
```
to:48500500500;from:Test;pass:md5_hash_of_password
```

**Body:** Message content

### SMPP Interface

SMSAPI supports direct SMPP protocol implementation for high-volume integrations.

**SMPP Details:**
- Host: `api.smsapi.pl`
- Port: `2775` (SMPP 3.4)
- Authentication: Username + password

---

## Client Libraries

Official SDKs available on GitHub: https://github.com/smsapi

**Supported Languages:**
- PHP
- Python
- Java
- C#
- JavaScript/Node.js
- Go
- Bash

**Example (Node.js):**

```javascript
const smsapi = require('smsapi');

const client = new smsapi({
  oauth: {
    accessToken: 'your_access_token'
  }
});

client.message
  .sms()
  .to('48500500500')
  .from('Test')
  .message('Hello from SMSAPI!')
  .execute()
  .then(response => {
    console.log('Message sent:', response);
  })
  .catch(error => {
    console.error('Error:', error);
  });
```

---

## Best Practices

### Security
- Always use HTTPS endpoints
- Store OAuth tokens securely
- Implement token refresh mechanism
- Never expose credentials in client-side code

### Performance
- Use bulk sending for multiple recipients
- Implement exponential backoff for retries
- Monitor rate limits (100 req/sec)
- Use backup endpoint if primary fails

### Delivery Optimization
- Verify sender names in SMSAPI panel
- Test with HLR before bulk campaigns
- Use `fast=1` for time-sensitive messages
- Implement delivery report callbacks

### Message Content
- Keep messages concise (under 160 chars for best cost)
- Test unicode characters for proper encoding
- Use templates for frequently sent messages
- Include opt-out links for marketing messages

---

## Support & Resources

- **Official Documentation**: https://www.smsapi.pl/docs/
- **API Console**: https://ssl.smsapi.pl/react/oauth/manage
- **GitHub Libraries**: https://github.com/smsapi
- **Support**: Contact SMSAPI support team

---

*Last updated: 2025-10-31*
*Source: https://www.smsapi.pl/docs/*
