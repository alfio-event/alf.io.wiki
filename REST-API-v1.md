# REST Api v1

While we're working on exposing all Alf.io functionalities through APIs (this will happen in v2) we decided to develop a very simple API for creating / updating / deleting and retrieving event statistics.

* [Authentication](#authentication)
* [Create Event](#create-event)
* [JSON Reference](#json-reference)

* [Credits](#credits)


## Authentication

You must specify an API Client ApiKey in order to call the APIs:

```
curl -X POST  http://localhost:8080/api/v1/admin/event/create \
-H "Authorization: ApiKey e210468a-1831-4cf2-93d8-8cc093c7bd7d"
```

You can create an API Key from your Alf.io instance (1.16+)

![Create API Key](https://i.imgur.com/v39bhOY.png)


## Create Event

### Request

**POST** `/api/v1/admin/event/create`

#### Sample Body ([Reference](#event-request-json))

```json
{
    "title": "Titolo",
    "slug": "titolo",
    "description": [{
        "lang": "de",
        "body": "text description"
    }],
    "location": {
        "fullAddress": "Pollegio 6742 Switzerland",
        "coordinate": {
            "latitude": "45.55",
            "longitude": "9.00"
        }
    },
    "timezone": "Europe/Zurich",
    "startDate": "2018-08-12T08:00:00",
    "endDate": "2018-08-12T09:00:00",
    "websiteUrl": "http://www.amicidelticino.ch/aktivitaten/exklusivbesuch-des-kommandoturms-der-sbb",
    "termsAndConditionsUrl": "http://www.amicidelticino.ch/agb",
    "imageUrl": "https://www.amicidelticino.ch/assets/adt/images/amicidelticino-logo.png",
    "tickets": {
        "freeOfCharge": false,
        "max": 10,
        "currency": "CHF",
        "taxPercentage": 7.7,
        "taxIncludedInPrice": true,
        "paymentMethods": ["ON_SITE"],
        "categories": [
            {
                "name":"Standard",
                "description": [{
                    "lang": "de",
                    "body": "text description"
                }],
                "maxTickets": null,
                "accessRestricted": false,
                "price": 10.0,
                "startSellingDate": "2018-08-02T15:24:22",
                "endSellingDate": "2018-08-12T07:00:00",
                "groupLink": {
                   "groupId": 123,
                   "type": "LIMITED_QUANTITY",
                   "matchType": "EMAIL_DOMAIN",
                   "maxAllocation": 2
                }
            }
        ]
    },
    "extensionSettings": [{
        "extensionId": "mailchimp",
        "key":"listId",
        "value":"your-list-id"
    }]
}
```
### Response
- **HTTP 200** _{slug}_
- **HTTP 400** Error descriptor
- **HTTP 500** Error descriptor

## Update Event

### Request
**POST** `/api/v1/admin/event/update/{slug}`

#### Sample Body ([Reference](#event-request-json))
{
    "title": "NewTitle",
    "startDate": "2018-08-12T08:01:00"
}

### Response
- **HTTP 200** _{slug}_
- **HTTP 400** Error descriptor
- **HTTP 500** Error descriptor

## Delete Event
**DELETE** `/api/v1/admin/event/{slug}`

### Response
- **HTTP 200** OK
- **HTTP 400** Error descriptor
- **HTTP 500** Error descriptor

## JSON Reference

### Event Request

| Name  | Description  | Mandatory  | Default Value  |
|---|---|---|---|
| title  |  The event name | * | - |
| slug  | Short name, used in URLs  |   |  auto-generated |
| description  | Array of i18n, Markdown-formatted descriptions  | *  |   |
| description.lang  | Language code  | *  |   |
| description.body  | Localized, Markdown formatted, text  | *  |   |
| location  | Event Location  | *  |   |
| location.fullAddress  | Location address  | *  |   |
| location.coordinate  | geolocation data: latitude and longitude  | *  |   |
| timezone  | time zone identifier (e.g. Europe/Zurich)  | *  |   |
| startDate  | start date/time, format: YYYY-MM-DDTHH:mm:SS  | *  |   |
| endDate  | start date/time, format: YYYY-MM-DDTHH:mm:SS  | *  |   |

## Credits

We would like to thank 

[![Amici del Ticino](https://www.amicidelticino.ch/assets/adt/images/amicidelticino-logo.png)](https://amicidelticino.ch)

for sponsoring the development of this feature. Thank you!
