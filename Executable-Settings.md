Settings, like [if](Conditional%20Settings), execute JavaScript code, the time, when they are handled.

The following example, runs a `npm install` on [startup](https://github.com/egodigital/vscode-powertools/wiki/Startups), only if `node_modules` folder does not exist.

```json
{
    "ego.power-tools": {
        "startup": [
            {
                "command": "npm install",

                "if": " !$fs.existsSync( $v['workspaceRoot'] + '/node_modules' ) "
            }
        ]
    }
}
```

Keep in mind: Any code needs to be executed synchronously and does NOT support async patterns, like [Promises](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Promise)!

## onCreated and onDestroyed

For settings like [apps](https://github.com/egodigital/vscode-powertools/wiki/Apps), [buttons](https://github.com/egodigital/vscode-powertools/wiki/Buttons), [commands](https://github.com/egodigital/vscode-powertools/wiki/Commands), [events](https://github.com/egodigital/vscode-powertools/wiki/Events) and [jobs](https://github.com/egodigital/vscode-powertools/wiki/Jobs), you can define the `onCreated` and/or `onDestroyed` settings, which execute code, after an item has been created or destroyed:

```json
{
    "ego.power-tools": {
        "buttons": [
            {
                "text": "Button 1",
                "action": {
                    "type": "script",
                    "script": "mybutton.js"
                },

                "if": " !$s['mybutton'] ",
                "onCreated": " $s['mybutton'] = true ",
                "onDestroyed": " delete $s['mybutton'] "
            },

            {
                "text": "Button 2 (will not be created)",
                "action": {
                    "type": "script",
                    "script": "mybutton.js"
                },

                "if": " !$s['mybutton'] ",
                "onCreated": " $s['mybutton'] = true ",
                "onDestroyed": " delete $s['mybutton'] "
            }
        ]
    }
}
```

## onEditorChanged

The (JavaScript) code to executed after active editor has changed.

That event is available for [buttons](Buttons) and [command buttons](Commands#button).

```json
{
    "ego.power-tools": {
        "buttons": [
            {
                "text": "Button: ${activeFile}",
                "action": {
                    "type": "script",
                    "script": "mybutton.js"
                },

                "onEditorChanged": " $v['button'].update() "
            }
        ]
    }
}
```

The event provides an additional [value](Values), called `button`, which can be accessed via [$v](#v) and implements the [CodeButton](https://egodigital.github.io/vscode-powertools/api/interfaces/_contracts_.codebutton.html) interface.

## Documentation

### Constants

#### $s

The current [session storage](https://github.com/mkloubert/vscode-helpers#session-), which is available while the extension is running.

#### $v

All available [values](Values) as key/value pair.

```javascript
!$fs.existsSync( $v['workspaceRoot'] + '/node_modules' )
```

### Functions

#### $r( moduleId )

Can (also) access any [module of that extension](https://github.com/egodigital/vscode-powertools/blob/master/package.json).

```javascript
$r('moment')().format('YYYY-MM-DD') === '1979-09-05'
```

### Modules

| Name | Description |
| ---- | ---- |
| `_` | [lodash](https://lodash.com/) |
| `$fs` | [fs-extra](https://github.com/jprichardson/node-fs-extra) |
| `$h` | [vscode-helpers](https://github.com/mkloubert/vscode-helpers) |
| `$m` | [Moment.js](https://momentjs.com) with [timezone support](https://momentjs.com/timezone/) |
| `$p` | [Node.js path module](https://nodejs.org/api/path.html) |
| `$vs` | [Visual Studio Code API](https://code.visualstudio.com/api/references/vscode-api) |
