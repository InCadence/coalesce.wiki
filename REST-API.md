All of these endpoints are hosted behind the server bean, which defaults to the following path:

    /cxf/data

Secondary persistors can be addressed directly by substituting an appropriate fragment for "data" in the endpoint:  e.g., "cxf/elastic" for an Elasticsearch persistor.

Where a response format (JSON or XML) is supplied as part of the endpoint, it must be supplied in lowercase:  "/json" or "/xml".

# Search

## Endpoint
    /cxf/data/search/complex

All requests for a search can be made to this endpoint (the "simple" search endpoint is deprecated).  The search query itself consists of one or more sets of "criteria", each with a target field, search operator ("EqualTo", "Like", "Between", etc.), and search value or values.  To negate the search operator in a given criteria set (and retrieve results that do _not_ match the search criteria), add the attribute "not" with a value of true.  Criteria sets are combined into "groups" joined by group operators ("AND", "OR"); search groups may be nested.

Numerical and boolean values can be entered as either the appropriate type or as strings; this applies to all fields in the request object.  However, multiple search values (for example, as required by the "Between" operator) _must_ be entered as a single string, and separated by a space.  The default value of "matchCase" is true, but searches on some fields may not be case-sensitive, depending on the persistor and field type, and searches on such fields will ignore the "matchCase" flag.  Note that "matchCase" applies only to the search value(s).

Search operators must always be written in upper camelcase, while group operators are case-insensitive.  Recordset and field/property names are passed through to the underlying persistor(s) without parsing; for most persistors, these values will be case-insensitive.


| Method | Action | Status Code | Format | 
|--------|--------|-------------|----------------|
| POST | Sends data containing request to the server | 200 | JSON |

## Search Data Format

    {
        "pageSize":200,
        "pageNumber":1,
        "propertyNames":[
            "CoalesceEntity.name"
        ],
        "group":{
            "operator":"OR",
            "criteria":[
                {
                    "recordset": "coalesceentity",
                    "field": "name",
                    "operator": "EqualTo",
                    "value": "article",
                    "matchCase": false
                }
            ],
            "groups":[
                {
                    "operator": "AND", 
                    "criteria":[
                        {
                            "recordset": "documentdb",
                            "field": "documentttitle",
                            "operator": "EqualTo",
                            "value": "great expectations",
                            "matchCase": false,
                            "not": true
                        },
                        {
                            "recordset": "documentdb",
                            "field": "pagecount",
                            "operator": "Between",
                            "value": "100 200",
                            "matchCase": false
                        }
                    ]
                }
            ]
        }
    }

***

## Search Group Operators

| Operator | Function | 
| --- | --- |
| AND | Finds equal results in separate queries | 
| OR | Finds values that are in either query | 

## Search Criteria Operators

| Operator | Function | Number of Values
| --- | --- | --- |
| EqualTo | Finds an identical value | 1
| GreaterThan | Checks if search value is greater than field value | 1
| GreaterThanOrEqualTo | Checks if search value is greater or equal to field value | 1
| LessThan | Checks if search value is less than field value | 1
| LessThanOrEqualTo | Checks if search value is less or equal to field value | 1
| NotEqualTo | Finds field values not equal to the search value | 1
| Like | Finds field values similar to the search value | 1 
| Between | Checks for field values in the range between two space-separated search values | 2
| During | Checks for field values between two space-separated date-time values | 2
| After | Checks for a field value after the specified date-time value | 1
| Before | Checks for a field value before the specified date-time value | 1
| BBOX | Checks for a field value within the bounding box specified as the search value | 1
| NullCheck | Checks for null field values | 0

These operators are a subset of the most commonly used [OGC search operators](http://docs.geotools.org/latest/javadocs/org/opengis/filter/FilterFactory2.html).  Some operators may not work with some persisters and/or field types.

# Entity Data Controller

## Endpoints

    /entity/<key>[.<format>]

For both the PUT (create) and POST (update) operations, the data block should consist of a JSON or XML representation of the entity in question.  If a partial entity is uploaded (for example, an entity with records missing some fields, or with a recordset missing some records), the server will fill in empty attributes with default or null values (for a create) or with the values of the existing entity (for update).  The entity key (UUID) may be omitted from the JSON or XML object submitted to the server, but if the object includes a key, that key must match the key in the endpoint.  In a PUT operation, if an entity with the same key already exists, the server replaces the old data with the newly uploaded data.

| Method | Action | Status Code | Format Endpoints | Default Format | 
| --- | --- | --- | --- | --- |
| PUT | Creates a new entity | 204 | xml, json  | JSON | 
| GET | Retrieves an entity in the specified format. | 200 | /xml, /json | JSON | 
| POST | Updates an existing entity | 204 | xml, json  | JSON | 
| DELETE | Marks an entity as deleted | 204 | | | 

    /entity/

| Method | Action | Status Code | Format | 
| --- | --- | --- | --- |
| DELETE | Marks the list of entity keys as deleted | 204 | JSON | 


## Configuration

    <bean class="com.incadencecorp.coalesce.services.crud.service.data.jaxrs.EntityDataControllerJaxRS">
        <argument>
            <bean class="com.incadencecorp.coalesce.services.crud.service.client.CrudFrameworkClientImpl">
                <argument ref="framework" />
            </bean>
        </argument>
        <argument ref="persister" />
    </bean>

# Template Data Controller

## Endpoints

    /templates/<key>[.<format>]

The POST operation for this endpoint should be used for updating existing templates:  the endpoint key must match the key generated by the server, which is a hash of the template's name, source, and version attributes.  For new templates, use the special endpoint below ("/new"). 

| Method | Action | Status Code | Format Endpoints | Default Format | 
| --- | --- | --- | --- | --- |
| PUT | Registers an entity template that has already been saved | 200 | | | 
| GET | Retrieves an entity template | 200 | xml, json | JSON | 
| POST | Saves an entity template | 200 | xml, json  | JSON | 
| DELETE | Marks an entity template as deleted | 204 | xml, json  | JSON | 

    /templates/new[.<format>]

This endpoint is intended for new templates, with no key yet assigned.  It will work for updated templates, but the server will overwrite any key contained in a submitted template, and so updating templates via this endpoint should be avoided, to prevent confusion.  POST operations for both this endpoint and the endpoint above return generated keys for submitted templates.

| Method | Action | Status Code | Format Endpoints | Default Format | 
| --- | --- | --- | --- | --- |
| POST | Saves an entity template | 200 | xml, json  | JSON | 

    /templates

| Method | Action | Status Code | Format | 
| --- | --- | --- | --- | 
| GET | Retrieves a list of registered templates | 200 | JSON | 

    /templates/<name>/<source>/<version>[.<format>]

| Method | Action | Status Code | Format Endpoints | Default Format | 
| --- | --- | --- | --- | --- |
| GET | Retrieves Entity template | 200 | xml, json  | JSON | 

    /templates/<key>/new[.<format>]

| Method | Action | Status Code | Format Endpoints | Default Format | 
| --- | --- | --- | --- | --- |
| GET | Returns a newly created entity for the provided template | 200 | xml, json  | JSON | 

    /templates/<key>/recordsets

| Method | Action | Status Code | Format | 
| --- | --- | --- | --- |
| GET | Returns the template's recordsets | 200 | JSON | 

    /templates/<key>/recordsets/<recordset key>/fields

| Method | Action | Status Code | Format | 
| --- | --- | --- | --- |
| GET | Returns the recordset's fields | 200 | JSON | 

## Configuration

    <bean class="com.incadencecorp.coalesce.services.search.service.data.jaxrs.TemplateDataControllerJaxRS">
        <argument>
            <bean class="com.incadencecorp.coalesce.framework.CoalesceFramework">
                <property name="authoritativePersistor" ref="persister" />
            </bean>
        </argument>
    </bean>

# Linkage Data Controller

## Endpoints

    /linkage

| Method | Action | Status Code | Format | 
| --- | --- | --- | --- |
| PUT| Sets multiple linkages | 204 | JSON| 
| DELETE| marks multiple linkages for deletion | 204 | JSON | 

    /linkage/<key>

| Method | Action | Status Code | Format | 
| --- | --- | --- | --- |
| GET | Gets all linkages for an entity | 200 | JSON | 

The first endpoint makes it possible to submit linkages in bulk jobs, and also allows the submission of bi-directional links (which Coalesce instantiates by creating links in each of the corresponding entities).  Both of the endpoints use a special format based on the Coalesce GraphLink class, which includes only a subset of the attributes in the linkage data model, with somewhat different names.  The PUT and DELETE methods accept an array of these linkages (which need not all have the same source entity), and the GET method returns a similar array.

## Linkage Array Format

    [
        {
             "source": <entity1 key>,
             "target": <entity2 key>,
             "label": "IsChildOf",
             "type": "IS_CHILD_OF",
             "isBiDirectional": false
        },
        {
             "source": <entity3 key>,
             "target": <entity4 key>,
             "label": null,
             "type": "UNDEFINED",
             "isBiDirectional": true
        }
    ]

# Property Data Controller

## Endpoints

    /property

| Method | Action | Status Code | Format | 
| --- | --- | --- | --- |
| GET | Gets all the properties and their values | 200 | JSON| 
| POST| Gets multiple (Passed in as an array) property's values | 200 | JSON| 
| PUT| Sets multiple properties | 204 | JSON| 

    /property/<name>

| Method | Action | Status Code | Format | 
| --- | --- | --- | --- |
| GET | Gets the property value | 200 | Text | 
| PUT| Sets the property value | 204 | Text | 

    /property/<name>.json

| Method | Action | Status Code | Format | 
| --- | --- | --- | --- |
| GET | Gets the json document | 200 | JSON | 
| PUT| Saves the json document | 204 | JSON | 

## Configuration

By default client side properties are stored in config/client.properties and you don't need to specify any properties when defining the bean. The following shows how you can override this behavior. You can switch the connector to any connector to pull settings from memory or any other implementation.

    <bean class="com.incadencecorp.coalesce.services.common.jaxrs.BlueprintControllerJaxRS">
        <property name="key" value="client.properties" />
        <property name="connector">
            <bean class="com.incadencecorp.unity.common.connectors.FilePropertyConnector" >
                <argument value="config" />
            </bean>
        </property>
    </bean>