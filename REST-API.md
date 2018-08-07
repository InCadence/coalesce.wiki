All of these endpoints are hosted behind the server bean which defaults to the following path. 

    /cxf/data

# Entity Data Controller

## Endpoints

    /entity/<key>[.<format>]

| Method | Action | Status Code | Formats | Default Format | 
| --- | --- | --- | --- | --- |
| GET | Retrieves an entity in the specified format. | 200 | XML, JSON | JSON | 
| PUT | Create a new entity | 200 | XML, JSON | JSON | 
| POST | Updates an existing entity | 200 | XML, JSON | JSON | 
| DELETE | Marks the entity as deleted | 200 | | | 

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

## Configuration

    <bean class="com.incadencecorp.coalesce.services.search.service.data.jaxrs.TemplateDataControllerJaxRS">
        <argument>
            <bean class="com.incadencecorp.coalesce.framework.CoalesceFramework">
                <property name="authoritativePersistor" ref="persister" />
            </bean>
        </argument>
    </bean>

# Property Controller

## Endpoints

    /property

| Method | Action | Status Code | Formats | Default Format | 
| --- | --- | --- | --- | --- |
| GET | Gets all the properties and their values | 200 | JSON | JSON| 
| POST| Gets multiple (Passed in as an array) property's values | 200 | JSON | JSON| 
| PUT| Sets multiple properties | 200 | JSON | JSON| 

    /property/<name>

| Method | Action | Status Code | Formats | Default Format | 
| --- | --- | --- | --- | --- |
| GET | Gets the property value | 200 | Text | Text | 
| PUT| Sets the property value | 200 | Text | Text | 

    /property/<name>.json

| Method | Action | Status Code | Formats | Default Format | 
| --- | --- | --- | --- | --- |
| GET | Gets the json document | 200 | JSON | JSON | 
| PUT| Saves the json document | 200 | JSON | JSON | 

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

# Search Operators

## Endpoints
All requests for a search can be made to this endpoint (the "simple" search endpoint is deprecated).

    /cxf/data/search/complex

| Method | Action | Status Code | Formats | Default Format | 
|--------|--------|-------------|---------|----------------|
| POST | Sends data containing request to the server | 200 | JSON | JSON |

## Data Configuration

    {
        "pageSize":200,
        "pageNumber":1,
        "propertyNames":[
            "CoalesceEntity.name"
        ],
        "group":{
            "operator":"AND",
            "criteria":[
                {
                    "key":0,
                    "recordset":"coalesceentity",
                    "field":"objectkey",
                    "operator":"EqualTo",
                    "value":"",
                    "matchCase":false
                },
                {
                    "key":0,
                    "recordset":"coalesceentity",
                    "field":"name",
                    "operator":"EqualTo",
                    "value":"",
                    "matchCase":false
                }
            ]
        }
    }

***

## Complex Search Functions

| Operators | Function | 
|------|------|
|Group Operators| | 
| AND | Finds equal results in separate queries | 
| OR | Finds values that are in either query | 
|Criteria Operators| | 
| Like | Finds a similar property | 
| Between | Checks in a certain range between two values, specified/separated by a space in the string | 
| EqualTo | Finds an identical value | 
| NotEqualTo | Finds values not equal to the one specified |
| GreaterThan | Checks if first sub-expression is greater than the second, separated by a space | 
| LessThan | Checks if first sub-expression is less than the second, separated by a space | 

URL for all OGC types: http://docs.geotools.org/latest/javadocs/org/opengis/filter/FilterFactory2.html
