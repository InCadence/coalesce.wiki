# Entity Data Controller

    /entity/<key>[.<format>]

| Method | Action | Status Code | Formats | Default Format | 
| --- | --- | --- | --- | --- |
| GET | Retrieves an entity in the specified format. | 200 | XML, JSON | JSON | 
| PUT | Create a new entity | 200 | XML, JSON | JSON | 
| POST | Updates an existing entity | 200 | XML, JSON | JSON | 
| DELETE | Marks the entity as deleted | 200 | | | 

# Template Data Controller

    /templates

| Method | Action | Status Code | Formats | Default Format | 
| --- | --- | --- | --- | --- |
| GET | Retrieves a list of registered templates | 200 | JSON | JSON | 

    /templates/<key>[.<format>]

| Method | Action | Status Code | Formats | Default Format | 
| --- | --- | --- | --- | --- |
| GET | Retrieves Entity template | 200 | XML, JSON | JSON | 
| PUT | Registers Entity template that has already been saved | 200 | | | 
| POST | Saves Entity template | 200 | XML, JSON | JSON | 

    /templates/<name>/<source>/<version>[.<format>]

| Method | Action | Status Code | Formats | Default Format | 
| --- | --- | --- | --- | --- |
| GET | Retrieves Entity template | 200 | XML, JSON | JSON | 

    /templates/<key>/new[.<format>]

| Method | Action | Status Code | Formats | Default Format | 
| --- | --- | --- | --- | --- |
| GET | Returns a newly created entity for the provided template | 200 | XML, JSON | JSON | 

    /templates/<key>/recordsets

| Method | Action | Status Code | Formats | Default Format | 
| --- | --- | --- | --- | --- |
| GET | Returns the template's recordsets | 200 | JSON | JSON | 

    /templates/<key>/recordsets/<recordset key>/fields

| Method | Action | Status Code | Formats | Default Format | 
| --- | --- | --- | --- | --- |
| GET | Returns the recordset's fields | 200 | JSON | JSON | 
