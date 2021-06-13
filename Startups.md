*Startups* are similar to *Autostart* in Windows.

They make it possible to define tasks, as scripts or shell commands, which are executed after a (new) workspace has been loaded (or its configuration has been changed).

Create a `startup` section to the `settings.json` file in the `.vscode` sub folder of your workspace and add one or more entry:

```json
{
    "ego.power-tools": {
        "startup": [
            {
                "type": "script",
                "script": "my_startup.js"
            }
        ]
    }
}
```

For that example, create a `my_startup.js` file in your `.vscode` folder and use the following skeleton:

```javascript
exports.execute = async (args) => {
    // args => https://egodigital.github.io/vscode-powertools/api/interfaces/_contracts_.scriptcommandstartuparguments.html

    // s. https://code.visualstudio.com/api/references/vscode-api
    const vscode = args.require('vscode');

    vscode.window.showInformationMessage(
        'Hello, new workspace!'
    );
};
```

## Settings

| Name | Description | Required? | 
| ---- | ----------- | :-------: |
| `if` | (JavaScript) Code that checks if startup is available or not. s. [Conditional Settings](Conditional%20Settings) | no |
| `importValues` | Defines a list of properties, which uses [(external) values](Values) for itself. s. [Import Settings](Import%20Settings) | no |
| `platforms` | A list of one or more platform IDs, where the startup should be run on. s. [process.platform](https://nodejs.org/api/process.html#process_process_platform) | no |
| `type` | The type. Currently supports: `script` and `shell`. Default: `shell` | no |

### Scripts

Runs a [Node.js](https://nodejs.org/) based script file.

```json
{
    "ego.power-tools": {
        "startup": [
            {
                "type": "script",
                "script": "my_startup.js"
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

### Shell commands

Runs a shell command.

```json
{
    "ego.power-tools": {
        "startup": [
            {
                "type": "shell",
                "command": "git fetch"
            }
        ]
    }
}
```

| Name | Description | Required? | 
| ---- | ----------- | :-------: |
| `command`<sup>1</sup> | The command that should be run. | no |
| `cwd`<sup>1</sup> | The working directory. Relative paths will be mapped to the workspace root folder. Default: (workspace root folder) | no |
| `silent` | Do not write result to output. Default: `(true)` | no |
| `wait` | Wait until command has been executed or not. Default: `(true)` | no |

<sup>1 supports [placeholders](Values)</sup>
