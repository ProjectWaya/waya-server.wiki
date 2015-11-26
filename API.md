# WAYA API Endpoints

#### Request tags information
A client may request the tags information localized.
A tag has a parent id, which can have following values:

* `null`: only a tag, not a main_category or sub_category, so also has no parent_id
* `0`: tag is a main_category, does have the root parent_id of 0
* `<some-id>`: tag is a sub_category and has the id of its parent tag as id

**Request for showing all available tags**

```
https://[host]:[port]/api/:locale/v1/tags
```

### Example
```
/api/en/v1/tags
```

**Response for a tag query:**

```javascript
{
    "data": [
        {
            "id": "1",
            "type": "tag",
            "attributes": {
                "category": "main_category",
                "sortno": "1",
                "name": "tag name 1",
                "description": "some localized descriptione"
            },
            "relationships": {
                "parent_tag": {
                    "data": null
                }
            }
        },
        {
            "id": "2",
            "type": "tag",
            "attributes": {
                "category": "sub_category",
                "sortno": "1",
                "name": "tag name 1",
                "description": "some localized descriptione"
            },
            "relationships": {
                "parent_tag": {
                    "data": {
                        "id": "1",
                        "type": "tag"
                    }
                }
            }
        },
        {
            "id": "3",
            "type": "tag",
            "attributes": {
                "category": "tag",
                "sortno": "1",
                "name": "tag name 1",
                "description": "some localized descriptione"
            },
            "relationships": {
                "parent_tag": {
                    "data": null
                }
            }
        }
    ]
}
```
#### Request roles information
A client may request the roles information localized before being able to show available roles to users.

**Request for showing all available roles localized**

```
https://[host]:[port]/api/:locale/v1/user_statuses
```

### Example
```
/api/en/v1/user_statuses
```

**Response for a seed query:**

```javascript
{
    "data": [
        {
            "id": "uuid-1",
            "type": "user_status",
            "attributes": {
                "name": "asylum_seeker",
                "description": "some description",
                "key": "asylum_seeker_key"
            }
        },
        {
            "id": "uuid-2",
            "type": "user_status",
            "attributes": {
                "name": "refugee",
                "description": "some description",
                "key": "refugee_key"
            }
        },
        {
            "id": "uuid-3",
            "type": "user_status",
            "attributes": {
                "name": "just_arrived",
                "description": "some description",
                "key": "just_arrived_key"
            }
        }
    ]
}
```

#### Request countries and cities
A client may request the countries and cities localized before being able to show available countries and cities to users.

**Request for showing all available country and city information localized**

```
https://[host]:[port]/api/:locale/v1/countries?include=cities
```

### Example
```
/api/en/v1/countries?include=cities
```

**Response for a countries and cities query:**

```javascript
{
    "data": [
        {
            "id": "uuid-1",
            "type": "country",
            "attributes": {
                "name": "Austria",
                "key": "country_at"
            },
            "relationships": {
                "cities": {
                    "data": [
                        {
                            "id": "1",
                            "type": "city"
                        },
                        {
                            "id": "2",
                            "type": "city"
                        }
                    ]
                }
            }
        }
    ],
    "included": [
        {
            "type": "city",
            "id": "1",
            "attributes": {
                "name": "Linz",
                "key": "linz_key",
                "zip_code": "4040"
            }
        },
        {
            "type": "city",
            "id": "2",
            "attributes": {
                "name": "Pasching",
                "key": "pasching_key",
                "zip_code": "4061"
            }
        }
    ]
}
```

#### Request points of interests
A client may request a set of points of interest for a specific filter, without any authentication etc.

**Request for showing all locations for a given role, city, country, main- and subcategory:**
```
https://[host]:[port]/api/:locale/v1/points_of_interest?filter[country]=:country_id&filter[city]=city_id&filter[tag]=:tag_id
```

### Example
```
/api/en/v1/points_of_interest?filter[country]=12&filter[city]=13&filter[tag]=shelter&include=tags
```

**Response for a locations query:**

```javascript
{
    "data": [
        {
            "id": "uuid-1",
            "type": "point_of_interest",
            "attributes": {
                "name": "KH Linz",
                "latitude": 1,
                "longitude": 1,
                "description": "Unfallkrankenhaus in Linz",
                "address": "KH-Strasse 21, 4020 Linz",
                "phones": [
                    "+4310000000",
                    "+43664000000"
                ],
                "opening_hours": {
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
                "web_address": "http://maybekhlinz.at"
            },
            "relationships": {
                "city": {
                    "data": {
                        "id": "1",
                        "type": "city"
                    }
                },
                "country": {
                    "data": {
                        "id": "1",
                        "type": "country"
                    }
                },
                "tags": {
                    "data": [
                        {
                            "id": "1",
                            "type": "tag"
                        },
                        {
                            "id": "2",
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
                "key": "translation_key_woman",
                "description": "some tag desc"
            }
        }
    ]
}
```