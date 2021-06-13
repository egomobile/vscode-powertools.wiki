Buttons can be used to run tasks, like scripts or shell commands, by user's click.

Create a `buttons` section to the `settings.json` file in the `.vscode` sub folder of your workspace and add one or more entry:

```json
{
    "ego.power-tools": {
        "buttons": [
            {
                "text": "Click me!",
                "tooltip": "You run an awesome script by clicking that button!",
                "action": {
                    "type": "script",
                    "script": "my_button.js"
                }
            }
        ]
    }
}
```

For that example, create a `my_button.js` file in your `.vscode` folder and use the following skeleton:

```javascript
exports.execute = async (args) => {
    // args => https://egodigital.github.io/vscode-powertools/api/interfaces/_contracts_.buttonactionscriptarguments.html

    // s. https://code.visualstudio.com/api/references/vscode-api
    const vscode = args.require('vscode');

    vscode.window.showInformationMessage(
        'Hey, you clicked me!'
    );
};
```

![demo-button.gif](https://raw.githubusercontent.com/egodigital/vscode-powertools/master/img/demo-buttons.gif)

## Settings

| Name | Description | Required? | 
| ---- | ----------- | :-------: |
| `action` | The action to invoke. | yes |
| `color`<sup>1</sup> | The RGB text color. | no |
| `if` | (JavaScript) Code that checks if button is available or not. s. [Conditional Settings](Conditional%20Settings) | no |
| `ifFile` | The regular expression, that checks if that button should be visible for an active editor or not. [Path separators](https://nodejs.org/api/path.html#path_path_sep) will always be converted to `/`, even in Windows. | no |
| `importValues` | Defines a list of properties, which uses [(external) values](Values) for itself. s. [Import Settings](Import%20Settings) | no |
| `isRight` | Display button one the right side or not. Default: `(false)` | no |
| `onCreated` | The (JavaScript) code to executed after button has been created. s. [Executable Settings](https://github.com/egodigital/vscode-powertools/wiki/Executable-Settings#oncreated-and-ondestroyed) | no |
| `onDestroyed` | The (JavaScript) code to executed after button has been destroyed. s. [Executable Settings](https://github.com/egodigital/vscode-powertools/wiki/Executable-Settings#oncreated-and-ondestroyed) | no |
| `onEditorChanged` | The (JavaScript) code to executed after active editor has changed. s. [Executable Settings](https://github.com/egodigital/vscode-powertools/wiki/Executable-Settings#oneditorchanged) | no |
| `platforms` | A list of one or more platform IDs, where the button should be available on. s. [process.platform](https://nodejs.org/api/process.html#process_process_platform) | no |
| `priority` | A (numeric) value that defines the priority, the button should be displayed with. | no |
| `text`<sup>1</sup> <sup>2</sup> | The (display) text. | no |
| `tooltip`<sup>1</sup> | The tooltip text. | no |

<sup>1 supports [placeholders](Values)</sup><br />
<sup>2 supports [icons](Icons)</sup>

### action

| Name | Description | Required? | 
| ---- | ----------- | :-------: |
| `type` | The type. Current supports: `command`, `script` and `shell`. Default: `shell` | no |

#### Scripts

Runs a [Node.js](https://nodejs.org/) based script file.

```javascript
{
    "ego.power-tools": {
        "buttons": [
            {
                "text": "Click me!",
                "tooltip": "You run an awesome script by clicking that button!",
                "action": {
                    "type": "script",
                    "script": "my_button.js"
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

#### Shell commands

Runs a shell command.

```javascript
{
    "ego.power-tools": {
        "buttons": [
            {
                "text": "Run 'npm install'",
                "tooltip": "Runs 'npm install' from '${workspaceRoot}'",
                "action": {
                    "type": "shell",
                    "command": "npm install"
                }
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

#### Visual Studio Code commands

Runs a [Visual Studio Code command](https://code.visualstudio.com/api/references/commands).

```javascript
{
    "ego.power-tools": {
        "buttons": [
            {
                "text": "Toggle Zen Mode",
                "action": {
                    "type": "command",
                    "command": "workbench.action.toggleZenMode"
                }
            }
        ]
    }
}
```

| Name | Description | Required? | 
| ---- | ----------- | :-------: |
| `arguments` | A list of optional arguments to parse. | no |
| `command` | The ID of the [command](https://code.visualstudio.com/api/references/commands). | yes |
