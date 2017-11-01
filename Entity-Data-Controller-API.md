# Entity Data Controller

    /entity/<key>[.<format>]

| Method | Action | Status Code | Formats | Default Format | 
| --- | --- | --- | --- | --- |
| GET | Retrieves an entity in the specified format. | 200 | XML, JSON | JSON | 
| PUT | Create a new entity | 200 | XML, JSON | JSON | 
| POST | Updates an existing entity | 200 | XML, JSON | JSON | 
| DELETE | Marks the entity as deleted | 200 | | | 

    /entity/<key>/section/<key>

    /entity/<key>/recordset/<key>

    /entity/<key>/record/<key>

    /entity/<key>/field/<key>
