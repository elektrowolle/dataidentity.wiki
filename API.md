Requests can be send to `api/v0/{requestedapi}/{request}.{output}[?args={args}]` as get or post. Sorry not to use more verbs yet.
If you can't use the rewrite rules in `.htaccess` for any reason, the api request changes to `api.php?version=0&requestedapi={api}&request={request}&output={output}&[args={args}]`

# Parameters
* `requestedApi` One of the following Apis
* `request` what kind of request you like to do
* `args` arguments. as json or a single value (single values are unlikely)
* `output` either 
  * `html` templated html output
  * `json` data as json
  * ~~`js` an example javascript to handle the data (Needs jquery)~~ Not supported at this moment.

# Apis
## `datsets`

### get an individual [`dataset`](#dataset)

Example GET: [http://dataidentitity.brainisoff.com/api/v0/datasets/241.json](http://dataidentitity.brainisoff.com/api/v0/datasets/241.json)

Example apirequest:

    apiRequest('datasets', '241', 'json').done(function(data){
      var dataset = data.dataset;
    });

###`all` 

Example GET: [http://dataidentitity.brainisoff.com/api/v0/datasets/all.json](http://dataidentitity.brainisoff.com/api/v0/datasets/all.json)

Example apirequest:

    apiRequest('datasets', 'all', 'json').done(function(data){
      for(var _datasetI in data.datasets){
        var dataset = data.datasets[_datasetI];
      }
    });

Results:
* `datasets` Array of [`dataset`](#dataset)s.

### `add ` 
required arguments: 
* `entity` id of [`entity`](#entity) as model for new dataset

Example: GET [http://dataidentitity.brainisoff.com/api/v0/datasets/add.json?entity=142](http://dataidentitity.brainisoff.com/api/v0/datasets/add.json?entity=4913)

Example apirequest:
    
    var args = {
      "entity": 4913
    };

    apiRequest('datasets', 'add', 'json', args).done(function(data){
        var dataset = data.dataset;
    });

Results:
* `dataset` new [`dataset`](#dataset)

### `changeValue ` 
required arguments: 
* `id` id of `dataset`
* `data` id of `data` to change
* `value` new value for `data`

Example: GET [http://dataidentitity.brainisoff.com/api/v0/datasets/changeValue.json?id=142&data=219&value=180](http://dataidentitity.brainisoff.com/api/v0/datasets/changeValue.json?id=142&data=219&value=180)

Example apirequest:   

    var args = {
      "id"   : 142,
      "data" : 219,
      "value": 180
    };

    apiRequest('datasets', 'changeValue', 'json', args).done(function(data){
        var data = data.dataset;
    });

Results:
* `data` changed [`data`](#data)

### `getValue ` 
required arguments: 
* `id` id of `dataset`
* `data` id of `data` to get

Example: GET [http://dataidentitity.brainisoff.com/api/v0/datasets/getValue.json?id=142&data=219](http://dataidentitity.brainisoff.com/api/v0/datasets/getValue.json?id=142&data=219)

Example apirequest:   

    var args = {
      "id"   : 142,
      "data" : 219
    };

    apiRequest('datasets', 'changeValue', 'json', args).done(function(data){
        var data = data.dataset;
    });

Results:
* `data` changed [`data`](#data)

### `delete ` 
required arguments: 
* `id` id of `dataset` to change name of

Example: GET [http://dataidentitity.brainisoff.com/api/v0/datasets/delete.json?id=143](http://dataidentitity.brainisoff.com/api/v0/datasets/changeName.json?id=143)

Example apirequest:   

    var args = {
      "id": 142,
    };

    apiRequest('datasets', 'delete', 'json', args);

Results:
* `empty` with content `empty`

## `attributes`

### get an individual [`attribute`](#attribute)

Example GET: [http://dataidentitity.brainisoff.com/api/v0/attribute/138.json](http://dataidentitity.brainisoff.com/api/v0/attribute/138.json)

Example apirequest:

    apiRequest('attribute', '138', 'json').done(function(data){
      var attribute = data.attribute;
    });

###`all` 

Example: GET [http://dataidentitity.brainisoff.com/api/v0/attributes/all.json](http://dataidentitity.brainisoff.com/api/v0/attributes/all.json)

Example apirequest:   

    apiRequest('attributes', 'all', 'json').done(function(data){
      for(var _attributeI in data.attributes){
        var attribute = data.attributes[_attributeI];
      }
    });

Results:
* `attributes` Array of [`attribute`](#attribute)s

### `add ` 
required arguments: 
* `name` name for new dataset

Example: GET [http://dataidentitity.brainisoff.com/api/v0/attributes/add.json?entity=bigness](http://dataidentitity.brainisoff.com/api/v0/attributes/add.json?name=bigness)

Example apirequest:
    
    var args = {
      "name": bigness
    };

    apiRequest('attributes', 'add', 'json', args).done(function(data){
        var attribute = data.attribute;
    });

Results:
* `attribute` new [`attribute`](#attribute)

### `changeName ` 
required arguments: 
* `id` id of [`attribute`](#attribute) to change name of
* `name` new name for `attribute`

Example: GET [http://dataidentitity.brainisoff.com/api/v0/attribute/changeName.json?id=147&name=location](http://dataidentitity.brainisoff.com/api/v0/attribute/changeName.json?id=147&name=location)

    var args = {
      "id"  : 147,
      "name": "location",
    };

    apiRequest('attributes', 'changeName', 'json', args).done(function(data){
        var data = data.dataset;
    });

Results:
* `attribute` changed [`attribute`](#attribute)

### `delete ` 
required arguments: 
* `id` id of `attribute` to change name of

Example: GET [http://dataidentitity.brainisoff.com/api/v0/datasets/attribute.json?id=150](http://dataidentitity.brainisoff.com/api/v0/attribute/changeName.json?id=150)

Example apirequest:   

    var args = {
      "id": 150,
    };

    apiRequest('attributes', 'delete', 'json', args);

Results:
* `empty` with content `empty`

## `entities`

### get an individual [`entity`](#entity)

Example GET: [http://dataidentitity.brainisoff.com/api/v0/entity/4924.json](http://dataidentitity.brainisoff.com/api/v0/entity/138.json)

Example apirequest:

    apiRequest('entity', '4924', 'json').done(function(data){
      var entity = data.entity;
    });

###`all` 

Results:
* `entities` Array of [`entity`](#entity)/ies.

Example: GET [http://dataidentitity.brainisoff.com/api/v0/entities/all.json](http://dataidentitity.brainisoff.com/api/v0/entities/all.json)

Example apirequest:

    apiRequest('entities', 'all', 'json').done(function(data){
      for(var _entityI in data.entities){
        var entity = data.entity[_entityI];
      }
    });

### `add ` 
required arguments: 
* `name` name for new (`entity`) as model for new dataset

Example: GET [http://dataidentitity.brainisoff.com/api/v0/entities/add.json?entity=142](http://dataidentitity.brainisoff.com/api/v0/entities/add.json?name=BigCats)

    var args = {
      "name": BigCats
    };

    apiRequest('entities', 'add', 'json', args).done(function(data){
        var entity = data.entity;
    });

Results:
* `dataset` new [`entity`](#entity)

### `changeName ` 
required arguments: 
* `id` id of `entity` to change name of
* `name` new name for `entity`

Example: GET [http://dataidentitity.brainisoff.com/api/v0/entities/changeName.json?id=142&name=bigCat](http://dataidentitity.brainisoff.com/api/v0/entities/changeName.json?id=4913&name=bigCat)

Example apirequest:   

    var args = {
      "id"   : 4913,
      "name" : "bigCat",
    };

    apiRequest('entities', 'changeName', 'json', args).done(function(data){
        var entity = data.entity;
    });

Results:
* `entity` changed [`entity`](#entity)

### `attribute ` 
required arguments: 
* `id` id of `entity`
* `attribute` id of `attribute` to change
* `operation` either:
  * `addAttribute` 
  * `attributeDefaultValue` additionally requires `value`
  * `deleteAttribute`

Example: GET [http://dataidentitity.brainisoff.com/api/v0/entities/attribute.json?id=4913&attribute=145&value=operation=addAtribute](http://dataidentitity.brainisoff.com/api/v0/entities/attribute.json?id=4913&attribute=145&value=operation=addAtribute)

Example apirequest:   

    var args = {
      "id"        : 4913,
      "attribute" : 145,
      "operation" : "addAtribute"
    };

    apiRequest('entities', 'attribute', 'json', args).done(function(data){
        var entity    = data.entity;
        var attribute = data.attribute;

        var newArgs = {
          "id"        : entity.id,
          "attribute" : attribute.id,
          "value"     : "pretty cool Attribute",
          "operation" : "attributeDefaultValue"
        };

        apiRequest('entities', 'attribute', 'json', newArgs).done(function(data){
          var entity    = data.entity;
          var attribute = data.attribute;
        })
    });


Results:
* `entity` changed [`entity`](#entity)

Additional for `operation`: `addAttribute` and `attributeDefaultValue`:
* `attribute` used [`attribute`](#attribute)

### `delete ` 
required arguments: 
* `id` id of `dataset` to change name of

Example: GET [http://dataidentitity.brainisoff.com/api/v0/entities/delete.json?id=4914](http://dataidentitity.brainisoff.com/api/v0/datasets/changeName.json?id=4914)

Example apirequest:   

    var args = {
      "id": 4914,
    };

    apiRequest('entities', 'delete', 'json', args);

Results:
* `empty` with content `empty`

## Format of result
### `dataset`
* `id` id of `dataset`
* `entity` [`entity`](#entity) result
* `data` array of [`data`](#data)

### `data`
* `id` id of `data`
* `dataset` id of [`dataset`](#dataset)
* `value` value of this `data`
* `name` of [`attribute`](#attribute) model for this `data`
* `attribute` id of [`attribute`](#attribute) model for this `data`

### `entity`
* `id` id of `entity`
* `name` name of `entity`
* `attributes` array of [`attribute`](#attribute) with added value `defaultValue`

### `attribute`
* `id` id of `attribute`
* `name` name of `attribute`