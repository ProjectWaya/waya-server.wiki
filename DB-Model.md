This page covers the current and proposed database models.




## Proposal for DB Model

![ ](erd_proposal.png  "Proposal for DB Model")


### tags

Tags are a lously coupled construct to represent the following types:

- Main categories
- Sub categories
- Location tags

Description of the fields:

- **parent_id**: A main category must have the parent_id of the "root" tag which is always **0**. Sub categories always have a parent_id of their main category. Only location tags don't have any parent_id set, so the value have to be null.
- **key**: Identifier of the localized string to be used for the frontend.
- **sortno**: This field helps to define a certain sort order used in the frontend.


### points_of_interest

Points of interest are locations which can be represented on a map and can be mapped to multiple tags.

Description of the fields:

- **latitude**/**longitude**: Coordinates to be used in a map.
- **address**: The postal address.
- **city_id**: Foreign key to the city where the POI is in.
- **contact**: Contact information (e.g. phone, email, website, ...). Could also be separated into another table.
- **opening_hours**: Freely definable text to inform about opening hours of the POI.


### descriptions

Descriptions are localized text parts which can be used either for categories (tags) or point of interests.

Description of the fields:

- **lang_code**: Defines the localization of the text.
- **text**: The localized text.


### users

Users are authors or translators who are able to manage the contents.

Description of the fields:

- **role**: Defines the user's role (e.g. "author" or "translator").
- **username**: Name to be used for authentication.
- **password_salted_hash**: The encrypted password of the user. Could be derived via a salted-hash function.
- **first_name**/**last_name**: Real name of the user.
- **last_login_at**: Timestamp of user's last login.
- **enabled**: Flag which can be used to deny a user's login.


### cities

Model to represent a city.

Description of the fields:

- **country_id**: Foreign key of the country the city belongs to.
- **zip_code**: Self-explanatory
- **key**: Identifier of the localized string to be used for the frontend.


### countries

Model to represent a country.

Description of the fields:

- **key**: Identifier of the localized string to be used for the frontend.


### user_statuses

A lookup table to be used within the frontend to represent the user type (Refugee, Asylum seeker or "Just arrived").

Description of the fields:

- **key**: Identifier of the localized string to be used for the frontend.







## Current DB Model

![ ](erd_prototype.png  "Current DB Model")

The current prototype contains only some of the proposed models (for simplicity reasons) which are:

- cities
- countries
- points_of_interest
- tags
- user_statuses