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
HERE SIMI
```
