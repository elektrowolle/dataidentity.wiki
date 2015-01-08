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

optional arguments:
* `position` which can be either a geolocation code or an address


## `kiosk`
### `kioskUpdates`
required arguments:
* `name` name of kiosk 

optional arguments
* `key` can be either one or more keys of options. Standard keys are:
  * integer in degrees: `rotation` rotation of screen
  * json: `style` 
    * array of css styles. The key is the identifier and the value the css code.
  * boolean: `refresh` holds a value if the kiosk should refresh in the next turn.
  * mixed: it is also possible to ask for any other key. Even if it's rather unlikely to get a result.

### `remoteControl`
This one sets values for a different kiosk. They'll be only valid till they are changed again.

required arguments:
* `name` name of kiosk
* `key` key of the option (as refered at the kioskUpdates request)
* `value` the value to set

Please notice that `rotation ` as in kioskUpdates will dilever an integer

## Format of result
### `dataset`
* `id` id of dataset
* `entity` [`entity`](#entity) result
* `data` [data](#data) result