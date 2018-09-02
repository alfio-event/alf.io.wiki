# REST Api v1

While we're working on exposing all Alf.io functionalities through APIs (this will happen in v2) we decided to develop a very simple API for creating / updating / deleting and retrieving event statistics.

* [Authentication](#authentication)
* [Create Event](#create-event)
* [Update Event](#update-event)
* [Delete Event](#delete-event)
* [JSON Reference](#json-reference)
* [Credits](#credits)


## Authentication

You must specify an API Client ApiKey in order to call the APIs:

```
curl -X POST  http://localhost:8080/api/v1/admin/event/create \
-H "Authorization: ApiKey e210468a-1831-4cf2-93d8-8cc093c7bd7d" \
-H "Cache-Control: no-cache" -H "Content-Type: application/json" \
-d "REQUEST_BODY_JSON (see below)"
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
- **HTTP 200** _{slug}_ - the given slug or a new, auto-generated one
- **HTTP 400** Error descriptor
- **HTTP 500** Error descriptor

## Update Event

### Request
**POST** `/api/v1/admin/event/update/{slug}`

#### Sample Body ([Reference](#event-request-json))
```json
{
    "title": "NewTitle",
    "startDate": "2018-08-12T08:01:00"
}
```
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


***


## JSON Reference

### Event Request

| Name  | Description  | Mandatory  |
|---|---|---|
| title  |  The event name | * |
| slug  | Short name, used in URLs  |   |
| description  | Array of i18n, Markdown-formatted descriptions  | *  |
| description.lang  | Language code  | *  |
| description.body  | Localized, Markdown formatted, text  | *  |
| location  | Event Location  | *  |
| location.fullAddress  | Location address  | *  |
| location.coordinate  | geolocation data: latitude and longitude  | *  |
| timezone  | time zone identifier (e.g. Europe/Zurich, see [List of tz database time zones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones))  | *  |
| startDate  | start date/time, format: YYYY-MM-DDTHH:mm:SS  | *  |
| endDate  | start date/time, format: YYYY-MM-DDTHH:mm:SS  | *  |
| websiteUrl  | The URL of the event website (can be a dedicated page, or a generic website)  | *  |
| termsAndConditionsUrl  | T&C URL  | *  |
| privacyPolicyUrl  | Privacy Policy URL  |   |
| imageUrl  | URL for retrieving the Event Logo. Must be accessible from alf.io's server  | *  |
| tickets  | ticket categories definition  | *  |
| tickets.freeOfCharge  | whether or not the event is free of charge  | *  |
| tickets.max  | the maximum allowed seats  | *  |
| tickets.currency  | ISO 4217 currency code (e.g. CHF, EUR, USD)  | if freeOfCharge is false |
| tickets.taxPercentage  | VAT/GST percentage  | if freeOfCharge is false |
| tickets.taxIncludedInPrice  | Whether the prices are already VAT/GST inclusive  | if freeOfCharge is false |
| tickets.paymentMethods  | Allowed [Payment methods](https://github.com/alfio-event/alf.io/blob/master/src/main/java/alfio/model/transaction/PaymentProxy.java#L26)  | if freeOfCharge is false |
| tickets.categories  | Available ticket categories | * |
| tickets.categories[n].name  | Name | * |
| tickets.categories[n].description  | i18n Localized descriptions |  |
| tickets.categories[n].maxTickets  | Maximum tickets to allocate for this category |  |
| tickets.categories[n].accessRestricted  | Make the category private and generate unique access codes for it. Requires maxTickets > 0 |  |
| tickets.categories[n].price  | Ticket price for this category | if tickets.freeOfCharge is false |
| tickets.categories[n].startSellingDate  | Start Selling Date/Time | * |
| tickets.categories[n].endSellingDate  | End Selling Date/Time | * |
| tickets.categories[n].groupLink  | Tickets for this category can only be assigned to people in the given Group |  |
| tickets.categories[n].groupLink.groupId  | Group ID | * |
| tickets.categories[n].groupLink.type  | [Link type](https://github.com/alfio-event/alf.io/blob/master/src/main/java/alfio/model/group/LinkedGroup.java#L29) | * |
| tickets.categories[n].groupLink.matchType  | [Matching type](https://github.com/alfio-event/alf.io/blob/master/src/main/java/alfio/model/group/LinkedGroup.java#L44) | * |
| tickets.categories[n].groupLink.maxAllocation  | max tickets allowed per match | if matchType is "LIMITED_QUANTITY" |
| extensionSettings  | settings for extensions |  |
| extensionSettings.extensionId  | the id as defined in the [Repository](https://github.com/alfio-event/alf.io-extensions) | * |
| extensionSettings.key  | extension setting key | * |
| extensionSettings.value  | extension setting value | * |

## Credits

We would like to thank 

[<img src="https://www.amicidelticino.ch/assets/adt/images/amicidelticino-logo.png" height="50" width="113">](https://amicidelticino.ch)

for sponsoring the development of this feature. Thank you!
