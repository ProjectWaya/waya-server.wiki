# Waya

Waya is a website which does provide refugees, asylum seekers, etc. with important information which enables them to integrate more easily in a foreign country (currently targeted for France). All information will be translated to many different languages with easy-to-understand infographics and other multimedial material.

This project was initiated by SINGA France and supported by Runtastic GmbH.



## Technical Specification

### Data captured during usage

There will be no user-registration, to keep interaction anonymous.
By entering the website, the user is asked to enter of following information...

#### User Role

* Asylum Seeker
* Refugee 
* Just arrived

#### Target city

* Country
* City 

#### (Language)

* Language Code
* Selectable on the top of the page
* Does not have an effect on the visible information (except localization)

The chosen role, country and city will be kept during usage or may be stored in a cookie.
It will be important for the filtering of location data.

### Navigation / Data Relation

Since we don't have too much time to implement a content management system, we are using static data structures, which serve as navigation points and also as reference key for location filtering.

#### Main Category

A main category represents a main navigation point (group of subcategories). Following categories will be implemented:

*(Names may be treated as UID):*
* Shelter
* Health Care
* Transportation
* Asylum Process
* Education
* Administrative process
* Entertainment
* Food
* Contacts

Each main category contains a subset of subcategories.
Also each category has a specific icon and localized title.

*There are also following special main categories with special functionality:* 

* Show map (shows all locations, without any category filter)

#### Subcategory

Subcategories contain (besides icon, title) useful information for the user, which consists of:

* Locations related to the category>>subcategory filter (which will be shown on a map)
* A localized descriptive text for the topic (may consist multimedia / images)
* A visibility flag (true / false) for each user role

Following constraints are implemented for subcategories:

* A subcategory is only shown to the user, if 
#### "Specification"

Specifications technically are subcategories, but they may appear (kinda as a duplicate) in different main-categories. Following specifications are possible:

* Woman
* Minor
* Trans
* Couple
* Family
* Handicap

There is technically NO DIFFERENCE between a subcategory / specification, since it may look like they implement different logic.

### Location

A location is a data retrieved from the database, which represents the actual spot on the map with following information (when clicked):

* Name
* Latitude
* Longitude
* Short description
* Address
* City
* Post-Zip
* Country
* Phone Number
* Opening Hours
* E-Mail
* Webaddress

A location has following relation to main categories // subcategories:

* A location can be referred by a filter (= maincategory>>subcategory)
* A location may contain 0..n filters
* On a maincateogry>>subcategory, a location is also filtered by city / country 
* On the `show map` special category, only city / country are used without any mc>>sc filter


### Localization Concept

For translations, lingohub is being used (http://lingohub.com), which can be used to translate all categories / subcategories / "specifications" / predefined texts...

#### Keys for categories

A localization is a data json object with a lang-code as attribute and with a nested data structure, which is organized via dot-notation.

**Example for a main-category:**

```javascript
{
  'en': {
      'maincategory.shelter.title': 'Shelter' 
   }
}
```

**Example for a subcategory:**

```javascript
{
  'en': {
     'subcategory.healthcare.title': 'Health Care'
  }
}
```

**Example for a specification:**

```javascript
{
    'en': {
        'subcateogry.woman.title': 'Woman'
    }

```


#### Image Localization

Since there will be images used in certain subcategory-layouts (infographs etc.), a convention makes sure that images are loaded for the proper language.
The frontend then just provides a utilty function to create a proper url to the localized resource.

**Directory Structure Proposal for Images:**
```
server/assets/img/en/shelter_healthcare_1.png
```

### Client-Server Communication Proposal

The server implements a JSON-REST-interface, which is defined by the jsonapi standard (http://jsonapi.org). 

#### Request locations

A client may request a set of locations for a specific filter, without any authentication etc.

**Request for showing all locations for a certain role, city and country:**

```
/api/v1/locations?filter[role]=asylum&filter[country]=France&filter[city]=Paris
```

**Request for showing all locations for a certain role, city, country, main- and subcategory:**
```
https://[host]:[port]/api/v1/locations?filter[role]=asylum&filter[country]=France&filter[city]=Paris&filter[maincategory]=Shelter&filter[subcategory]=HealthCare
```


**Response for a locations query:**

```javascript
{
   "data": [{
        "id": "uuid-1",
        "type": "location",
        "name": "KH Linz",
        "attributes": {
          "lat": 1.0,
          "long": 1.0,
          "description": "Unfallkrankenhaus in Linz",
          "address": "KH-Strasse 21, 4020 Linz",
          "city": "Linz",
          "zip": "4020",
          "country": "Austria",
          "phones": ["+4310000000", "+43664000000"],
          "openhours": {
            "mo": [{ "from": 8, "to": 10}],
            "tu": [{ "from": 8, "to": 10}],
            "we": [{ "from": 8, "to": 10}],
            "th": [{ "from": 8, "to": 10}],
            "fr": [{ "from": 8, "to": 10}],
            "sa": [{ "from": 8, "to": 10}],
            "su": [{ "from": 8, "to": 10}] 
          },
          "mails": ["office@domain.at", "office2@domain.at"],
          "webaddress": "http://maybekhlinz.at"
        }
   }]
}
```
