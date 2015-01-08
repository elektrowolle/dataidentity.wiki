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
###`all` 

Results:
* `datasets` Array of `dataset`s.

Example: [http://dataidentitity.brainisoff.com/api/v0/datasets/all.json](http://dataidentitity.brainisoff.com/api/v0/datasets/all.json)

### `add ` 
required arguments: 
* `entity` id of [`entity`](#entity) as model for new dataset

Example: [http://dataidentitity.brainisoff.com/api/v0/datasets/add.json?entity=142](http://dataidentitity.brainisoff.com/api/v0/datasets/add.json?entity=4913)

Results:
* `dataset` new [`dataset`](#dataset)

### `changeName ` 
required arguments: 
* `id` id of `dataset` to change name of
* `name` new name for `dataset`

Example: [http://dataidentitity.brainisoff.com/api/v0/datasets/changeName.json?id=142&name=bigCat](http://dataidentitity.brainisoff.com/api/v0/datasets/changeName.json?id=142&name=bigCat)

Results:
* `dataset` changed [`dataset`](#dataset)

### `changeValue ` 
required arguments: 
* `id` id of `dataset`
* `data` id of `data` to change
* `value` new value for `data`

Example: [http://dataidentitity.brainisoff.com/api/v0/datasets/changeName.json?id=142&data=219&value=180](ttp://dataidentitity.brainisoff.com/api/v0/datasets/changeName.json?id=142&data=219&value=180)

Results:
* `data` changed [`data`](#data)

### `delete ` 
required arguments: 
* `id` id of `dataset` to change name of

Example: [http://dataidentitity.brainisoff.com/api/v0/datasets/delete.json?id=143](http://dataidentitity.brainisoff.com/api/v0/datasets/changeName.json?id=143)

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