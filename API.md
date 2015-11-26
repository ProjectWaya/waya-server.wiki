# WAYA API Endpoints

#### Request locations
A client may request a set of points of interest for a specific filter, without any authentication etc.

**Request for showing all points of interest for a given role, city and country:**

```
/api/v1/en/points_of_interest?filter[role]=asylum&filter[country]=France&filter[city]=Paris
```

**Request for showing all locations for a given role, city, country, main- and subcategory:**
```
https://[host]:[port]/api/v1/en/points_of_interest?filter[role]=asylum&filter[country]=France&filter[city]=Paris&filter[main_category]=Shelter&filter[sub_category]=HealthCare
```

**Response for a locations query:**

```javascript
{
    "data": [
        {
            "id": "uuid-1",
            "type": "poi",
            "attributes": {
                "name": "KH Linz",
                "lat": 1,
                "long": 1,
                "description": "Unfallkrankenhaus in Linz",
                "address": "KH-Strasse 21, 4020 Linz",
                "city": "Linz",
                "zip": "4020",
                "country": "Austria",
                "phones": [
                    "+4310000000",
                    "+43664000000"
                ],
                "openhours": {
                    "mo": [
                        {
                            "from": 8,
                            "to": 10
                        }
                    ],
                    "tu": [
                        {
                            "from": 8,
                            "to": 10
                        }
                    ],
                    "we": [
                        {
                            "from": 8,
                            "to": 10
                        }
                    ],
                    "th": [
                        {
                            "from": 8,
                            "to": 10
                        }
                    ],
                    "fr": [
                        {
                            "from": 8,
                            "to": 10
                        }
                    ],
                    "sa": [
                        {
                            "from": 8,
                            "to": 10
                        }
                    ],
                    "su": [
                        {
                            "from": 8,
                            "to": 10
                        }
                    ]
                },
                "mails": [
                    "office@domain.at",
                    "office2@domain.at"
                ],
                "webaddress": "http://maybekhlinz.at"
            },
            "relationships": {
                "tags": {
                    "data": [
                        {
                            "id": "1",
                            "type": "tag"
                        },
                        {
                            "id": "1",
                            "type": "tag"
                        }
                    ]
                }
            }
        }
    ],
    "included": [
        {
            "type": "tag",
            "id": "1",
            "attributes": {
                "name": "Shelters",
                "key": "translation_key_shelter",
                "description": "some tag desc"
            }
        },
        {
            "type": "tag",
            "id": "2",
            "attributes": {
                "name": "Woman",
                "key": "translationkey_woman",
                "description": "some tag desc"
            }
        }
    ]
}
```
