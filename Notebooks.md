# Notebooks

> :warning::warning::warning: **NOTICE:** This is a feature, which is currently [under development](https://github.com/egomobile/vscode-powertools/tree/feature/notebooks)! :warning::warning::warning:

Since version [1.57](https://code.visualstudio.com/updates/v1_57#_notebook-api), [Visual Studio Code](https://code.visualstudio.com/) supports an [API for custom notebooks](https://code.visualstudio.com/).

_Power Tools_ uses the `.egobook` extension for its own notebook files.

## Supported languages

* [JavaScript](https://nodejs.org/) (default)
* [CoffeeScript]()

## Functions

### $request( method, url, ...args )

Does a HTTP request returns an [AxiosResponse](https://github.com/axios/axios#response-schema).

```javascript
// headers are optional
const response1 = await $request('GET', {
    'x-my-header1': 'tm+mk'
});

// headers and body are optional
const response2 = await $request('POST', {
    'bodyProp1': 5979,
    'bodyProp2': '23979'
}, {
    'x-my-header1': 'tm+mk'
});
```

### $str( val )

Converts any value to a string, that is not `(null)` and not `(undefined)`.

```javascript
$str(0);  // '0'
$str(null);  // ''
$str(undefined);  // ''
```

## Modules

| Name | Description |
| ---- | ---- |
| `_` | [lodash](https://lodash.com/) |
| `$axios` | [axios](https://www.npmjs.com/package/axios) |
| `$helpers` | [vscode-helpers](https://github.com/mkloubert/vscode-helpers) |
| `$moment` | [Moment.js](https://momentjs.com) |
| `$vscode` | [Visual Studio Code API](https://code.visualstudio.com/api/references/vscode-api) |
