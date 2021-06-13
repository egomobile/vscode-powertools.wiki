The extension makes it possible to run tasks, like scripts, on specific events.

Create an `events` section to the `settings.json` file in the `.vscode` sub folder of your workspace and add one or more entry:

```json
{
    "ego.power-tools": {
        "events": [
            {
                "type": "file.changed",
                "files": [ "**/*.txt" ],
                "exclude": [ "/test2.txt" ],
                "action": {
                    "script": "my_event.js",
                    "type": "script"
                }
            }
        ]
    }
}
```

For that example, create a `my_event.js` file in your `.vscode` folder and use the following skeleton:

```javascript
exports.execute = async (args) => {
    // args => https://egodigital.github.io/vscode-powertools/api/interfaces/_contracts_.filechangeeventactionscriptarguments.html

    const path = require('path');

    // s. https://code.visualstudio.com/api/references/vscode-api
    const vscode = args.require('vscode');

    vscode.window.showInformationMessage(
        `The following file has changed: ${ 
            path.relative(
                __dirname + '/..',
                args.file.fsPath
            )
         }`
    );
};
```

![demo-events.gif](https://raw.githubusercontent.com/egodigital/vscode-powertools/master/img/demo-events.gif)

### Settings

| Name | Description | Required? | 
| ---- | ----------- | :-------: |
| `if` | (JavaScript) Code that checks if event is available or not. s. [Conditional Settings](Conditional%20Settings) | no |
| `importValues` | Defines a list of properties, which uses [(external) values](Values) for itself. s. [Import Settings](Import%20Settings) | no |
| `onCreated` | The (JavaScript) code to executed after event has been created. s. [Executable Settings](https://github.com/egodigital/vscode-powertools/wiki/Executable-Settings#oncreated-and-ondestroyed) | no |
| `onDestroyed` | The (JavaScript) code to executed after event has been destroyed. s. [Executable Settings](https://github.com/egodigital/vscode-powertools/wiki/Executable-Settings#oncreated-and-ondestroyed) | no |
| `platforms` | A list of one or more platform IDs, where the event should be available on. s. [process.platform](https://nodejs.org/api/process.html#process_process_platform) | no |
| `type` | The [type](#type). Current supports: `document.opened`, `file.changed`, `file.created`, `file.deleted`, `file.saved` and `file.willsave`. Default: all | no |

#### type

##### document.opened

A document has been opened in the editor.

```javascript
{
    "ego.power-tools": {
        "events": [
            {
                "type": "document.opened",
                "action": {
                    "script": "my_event.js",
                    "type": "script"
                }
            }
        ]
    }
}
```

```javascript
exports.execute = async (args) => {
    // args => https://egodigital.github.io/vscode-powertools/api/interfaces/_contracts_.documentopenedeventactionscriptarguments.html

    const path = require('path');

    // s. https://code.visualstudio.com/api/references/vscode-api
    const vscode = args.require('vscode');

    vscode.window.showInformationMessage(
        `The following file has been opened: ${ 
            path.relative(
                __dirname + '/..',
                args.file.fsPath
            )
         }`
    );
};
```

##### file.changed

A file has been changed.

```javascript
{
    "ego.power-tools": {
        "events": [
            {
                "type": "file.changed",
                "files": [ "**/*.txt" ],
                "exclude": [ "/test2.txt" ],
                "action": {
                    "script": "my_event.js",
                    "type": "script"
                }
            }
        ]
    }
}
```

| Name | Description | Required? | 
| ---- | ----------- | :-------: |
| `exclude`<sup>1</sup> | One or more [glob patterns](https://github.com/isaacs/minimatch), that define what files are excluded. | no |
| `files`<sup>1</sup> | One or more [glob patterns](https://github.com/isaacs/minimatch), that define what files are included. Default: `**` | no |

<sup>1 supports [placeholders](Values)</sup>

##### file.created

A file has been created.

```javascript
{
    "ego.power-tools": {
        "events": [
            {
                "type": "file.created",
                "files": [ "**/*.txt" ],
                "exclude": [ "/test2.txt" ],
                "action": {
                    "script": "my_event.js",
                    "type": "script"
                }
            }
        ]
    }
}
```

| Name | Description | Required? | 
| ---- | ----------- | :-------: |
| `exclude`<sup>1</sup> | One or more [glob patterns](https://github.com/isaacs/minimatch), that define what files are excluded. | no |
| `files`<sup>1</sup> | One or more [glob patterns](https://github.com/isaacs/minimatch), that define what files are included. Default: `**` | no |

<sup>1 supports [placeholders](Values)</sup>

##### file.deleted

A file has been deleted.

```javascript
{
    "ego.power-tools": {
        "events": [
            {
                "type": "file.deleted",
                "files": [ "**/*.txt" ],
                "exclude": [ "/test2.txt" ],
                "action": {
                    "script": "my_event.js",
                    "type": "script"
                }
            }
        ]
    }
}
```

| Name | Description | Required? | 
| ---- | ----------- | :-------: |
| `exclude`<sup>1</sup> | One or more [glob patterns](https://github.com/isaacs/minimatch), that define what files are excluded. | no |
| `files`<sup>1</sup> | One or more [glob patterns](https://github.com/isaacs/minimatch), that define what files are included. Default: `**` | no |

<sup>1 supports [placeholders](Values)</sup>

##### file.saved

A file has been saved from the editor by user.

```javascript
{
    "ego.power-tools": {
        "events": [
            {
                "type": "file.saved",
                "files": [ "**/*.txt" ],
                "exclude": [ "/test2.txt" ],
                "action": {
                    "script": "my_event.js",
                    "type": "script"
                }
            }
        ]
    }
}
```

| Name | Description | Required? | 
| ---- | ----------- | :-------: |
| `exclude`<sup>1</sup> | One or more [glob patterns](https://github.com/isaacs/minimatch), that define what files are excluded. | no |
| `files`<sup>1</sup> | One or more [glob patterns](https://github.com/isaacs/minimatch), that define what files are included. Default: `**` | no |

<sup>1 supports [placeholders](Values)</sup>

##### file.willsave

A file is going to be saved.

```javascript
{
    "ego.power-tools": {
        "events": [
            {
                "type": "file.willsave",
                "action": {
                    "script": "my_event.js",
                    "type": "script"
                }
            }
        ]
    }
}
```

```javascript
exports.execute = async (args) => {
    // args => https://egodigital.github.io/vscode-powertools/api/interfaces/_contracts_.filewillsaveeventactionscriptarguments.html

    const path = require('path');

    // s. https://code.visualstudio.com/api/references/vscode-api
    const vscode = args.require('vscode');

    await vscode.window.showInformationMessage(
        `The following file is going to be saved: ${ 
            path.relative(
                __dirname + '/..',
                args.file.fsPath
            )
         }`
    );
};
```

The result of the script will work the same way, as [waitUntil()](https://code.visualstudio.com/api/references/vscode-api#TextDocumentWillSaveEvent.waitUntil) method.

#### action

| Name | Description | Required? | 
| ---- | ----------- | :-------: |
| `type` | The type. Current supports: `script`. Default: `script` | no |

##### Scripts

Runs a [Node.js](https://nodejs.org/) based script file.

```javascript
{
    "ego.power-tools": {
        "events": [
            {
                "type": "file.changed",
                "files": [ "**/*.txt" ],
                "exclude": [ "/test2.txt" ],
                "action": {
                    "script": "my_event.js",
                    "type": "script"
                }
            }
        ]
    }
}
```

| Name | Description | Required? | 
| ---- | ----------- | :-------: |
| `options` | Options for the script. | no |
| `script`<sup>1</sup> | The path to the script that should be invoked. Relative paths will be mapped to the `.vscode` sub folder of the workspace or the `.vscode-powertools` sub folder inside the current user's home directory. | yes |

<sup>1 supports [placeholders](Values)</sup>
