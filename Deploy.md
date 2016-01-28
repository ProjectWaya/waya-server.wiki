# Deploying Waya Server

The heroku server hosting waya project is directly connected with the github account.
To deploy a new version, you have to just create a new commit.

There are two parts of the source code.

1. [Waya Server](https://github.com/ProjectWaya/waya-server)
  * Stores the Points of Interest (POI).
  * Stores the translated files.
  * Provides the data via JSON API.
2. [Waya FrontEnd](https://github.com/ProjectWaya/frontend)
  * Ember App
  * Contains maps
  * The design of the website
  * The overall frontend

Only *Waya Server* is deployed. So any changes done to *Waya Frontend* needs to
be copied over to *Waya Server*.

