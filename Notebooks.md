# Notebooks

> :warning::warning::warning: **NOTICE:** This is a feature, which is currently [under development](https://github.com/egomobile/vscode-powertools/tree/feature/notebooks)! :warning::warning::warning:

Since version [1.57](https://code.visualstudio.com/updates/v1_57#_notebook-api), [Visual Studio Code](https://code.visualstudio.com/) supports an [API for custom notebooks](https://code.visualstudio.com/).

_Power Tools_ uses the `.egobook` extension for its own notebook files.

To create a new notebook, simple create a blank file with a `.egobook` extension.

## Supported languages

* [JavaScript](https://nodejs.org/) (default)
* [CoffeeScript]()

## Functions

### $csv( csvData, delimiter = ';', newLine = '\n' )

Handles data as string and add a HTML tables of the data, if it returned.

```javascript
// https://support.staffbase.com/hc/de/articles/360007108391-Beispiele-f%C3%BCr-CSV-Dateien
const csvData = `Username; Identifier;First name;Last name
booker12;9012;Rachel;Booker
grey07;2070;Laura;Grey
johnson81;4081;Craig;Johnson
jenkins46;9346;Mary;Jenkins
smith79;5079;Jamie;Smith`;

return $csv(csvData);  // must be returned, if it should be displayed
```

### $delete( url, data?, headers? )

Does a HTTP `DELETE` request and returns the data directly, if status code is less than 400.

```javascript
// body and headers are optional
const responseData = await $delete('https://api.example.com/getFoo', 'This is a string body', {
    'x-my-header1': 'tm+mk'
});
```

### $get( url, headers? )

Does a HTTP `GET` request and returns the data directly, if status code is less than 400.

```javascript
// headers are optional
const responseData = await $get('https://api.example.com/getFoo', {
    'x-my-header1': 'tm+mk'
});
```

### $patch( url, data?, headers? )

Does a HTTP `PATCH` request and returns the data directly, if status code is less than 400.

```javascript
// body and headers are optional
const responseData = await $patch('https://api.example.com/getFoo', 'This is a string body', {
    'x-my-header1': 'tm+mk'
});
```

### $post( url, data?, headers? )

Does a HTTP `POST` request and returns the data directly, if status code is less than 400.

```javascript
// body and headers are optional
const responseData = await $post('https://api.example.com/getFoo',
    Buffer.from('This is a binary body', 'utf8')
, {
    'x-my-header1': 'tm+mk'
});
```

### $put( url, data?, headers? )

Does a HTTP `PUT` request and returns the data directly, if status code is less than 400.

```javascript
// body and headers are optional
const responseData = await $put('https://api.example.com/getFoo',
    Buffer.from('This is a binary body', 'utf8')
, {
    'x-my-header1': 'tm+mk'
});
```

### $request( method, url, ...args )

Does a HTTP request and returns an [AxiosResponse](https://github.com/axios/axios#response-schema).

```javascript
// headers are optional
const response1 = await $request('GET', 'https://api.example.com/getFoo', {
    'x-my-header1': 'tm+mk'
});

// headers and body are optional
const response2 = await $request('POST', 'https://api.example.com/postBar', {
    'bodyProp1': 5979,
    'bodyProp2': '23979'
}, {
    'x-my-header1': 'tm+mk'
});
```

### $require( module )

Includes a module from the extension context, what means, that you can use any module, which is shipped with the extension.

```javascript
const moment = $require('moment');

const now = moment();
```

### $setMarkdown( md )

Sets [Markdown](https://github.com/showdownjs/showdown) content, by converting it to HTML output.

```javascript
$setMarkdown(`# My output

As GitHub markdown`);
```

### $setHTML( html )

Sets HTML output.

```javascript
$setHtml('My output as <em><strong>HTML</strong></em>');
```

### $setText( text )

Sets text output.

```javascript
$setText('My output as text');
```

### $str( val )

Converts any value to a string, that is not `(null)` and not `(undefined)`.

```javascript
$str(0);  // '0'
$str(null);  // ''
$str(undefined);  // ''
```

### $unset( name )

Unsets a value, which is stored as metadata in the notebook.

```javascript
$unset('myValue');
```

### $val( name, newValue? )

Gets or sets a value, which should be stored as metadata in the notebook.

```javascript
// get value
const myValue = $val('myValue');

// set value
//
// (undefined) would unset the value
await $val('myValue', 5979);
```

## Modules

| Name | Description |
| ---- | ---- |
| `_` | [lodash](https://lodash.com/) |
| `$axios` | [axios](https://www.npmjs.com/package/axios) |
| `$fs` | [fs-extra](https://github.com/jprichardson/node-fs-extra) |
| `$helpers` | [vscode-helpers](https://github.com/mkloubert/vscode-helpers) |
| `$moment` | [Moment.js](https://momentjs.com) |
| `$vscode` | [Visual Studio Code API](https://code.visualstudio.com/api/references/vscode-api) |
