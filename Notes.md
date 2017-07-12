# Pushing
* it seems natural that the simulation should push information to the web app, since the user will wish to know the status of the process
* this would need some kind of web-socket
* Channels could possibly be used http://channels.readthedocs.io/en/stable/inshort.html#what-is-channels

# csvReader refactor
## issues:
* the way csv files are defined could be greatly improved by a re-factor
* current approach (labels, delimiters, data types) mixes up technical details of the formatting of the csv, with the field definitions. It also omits some details, (markers) which are stored elsewhere (in the strip markers function).
* it could be made more similar to the way data models are defined in django.
## proposal:
* definition of csv files in three classes:
  * metadata: describing the formatting of the file
  * field types, a dictionary of functions describing the types of field avaliable
  * fields, consisting of a name, a field type, and an optional description
* this separates the definition of the data from the technical details of the file format
## linking with django models:
* the fields class could work with django models by creating a dynamic model https://code.djangoproject.com/wiki/DynamicModels
## using django form fields for validation
* Django form fields could be be used in place of the current types for validation
# Data ownership
* each run of the simulation should have it's own data, and an owner