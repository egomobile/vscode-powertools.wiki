Jobs can be used to run tasks, like scripts or shell commands, periodically.

Create a `jobs` section to the `settings.json` file in the `.vscode` sub folder of your workspace and add one or more entry:

```json
{
    "ego.power-tools": {
        "jobs": [
            {
                "name": "My job",
                "description": "A job that runs all 30 seconds.",
                "time": "*/30 * * * * *",
                "action": {
                    "type": "script",
                    "script": "my_job.js"
                }
            }
        ]
    }
}
```

For that example, create a `my_job.js` file in your `.vscode` folder and use the following skeleton:

```javascript
exports.execute = async (args) => {
    // args => https://egodigital.github.io/vscode-powertools/api/interfaces/_contracts_.jobitemscriptactionarguments.html

    // s. https://code.visualstudio.com/api/references/vscode-api
    const vscode = args.require('vscode');

    vscode.window.showInformationMessage(
        'Hello, it is: ' + (new Date())
    );
};
```

To start or stop jobs, press `F1`, select `Power Tools: Jobs` and choose the one, you would like to change its running state for.

![demo-jobs.gif](https://raw.githubusercontent.com/egodigital/vscode-powertools/master/img/demo-jobs.gif)

## Settings

| Name | Description | Required? | 
| ---- | ----------- | :-------: |
| `action` | The action to invoke. | yes |
| `autoStart` | Run job on startup or not. Default: `(true)` | no |
| `button` | Settings for an optional [button](#button) to start or stop the job. | no |
| `description`<sup>1</sup> | A description for the job. | no |
| `format`<sup>1</sup> | The format of `time` setting. Current supports: `crontab`. Default: `crontab` | no |
| `if` | (JavaScript) Code that checks if job is available or not. s. [Conditional Settings](Conditional%20Settings) | no |
| `importValues` | Defines a list of properties, which uses [(external) values](Values) for itself. s. [Import Settings](Import%20Settings) | no |
| `name`<sup>1</sup> | The (display) name of the job. | no |
| `onCreated` | The (JavaScript) code to executed after job has been created. s. [Executable Settings](https://github.com/egodigital/vscode-powertools/wiki/Executable-Settings#oncreated-and-ondestroyed) | no |
| `onDestroyed` | The (JavaScript) code to executed after job has been destroyed. s. [Executable Settings](https://github.com/egodigital/vscode-powertools/wiki/Executable-Settings#oncreated-and-ondestroyed) | no |
| `platforms` | A list of one or more platform IDs, where the job should be available on. s. [process.platform](https://nodejs.org/api/process.html#process_process_platform) | no |
| `time`<sup>1</sup> | The (crontab) time. Default: `0 * * * * *` | no |

<sup>1 supports [placeholders](Values)</sup>

### action

| Name | Description | Required? | 
| ---- | ----------- | :-------: |
| `type` | The type. Current supports: `script` and `shell`. Default: `shell` | no |

#### Scripts

Runs a [Node.js](https://nodejs.org/) based script file.

```javascript
{
    "ego.power-tools": {
        "jobs": [
            {
                "name": "My job",
                "description": "A job that runs all 30 seconds.",
                "time": "*/30 * * * * *",
                "action": {
                    "type": "script",
                    "script": "my_job.js",
                    "options": "<Any JavaScript object / value can be used>"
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
        "jobs": [
            {
                "name": "My job",
                "description": "A job that runs a 'git fetch' all 30 minutes.",
                "time": "0 */30 * * * *",
                "action": {
                    "type": "shell",
                    "command": "git fetch"
                }
            }
        ]
    }
}
```

| Name | Description | Required? | 
| ---- | ----------- | :-------: |
| `command`<sup>1</sup> | The command that should be run. | yes |
| `cwd`<sup>1</sup> | The working directory. Relative paths will be mapped to the workspace root folder. Default: (workspace root folder) | no |
| `silent` | Do not write result to output. Default: `(true)` | no |
| `wait` | Wait until command has been executed or not. Default: `(true)` | no |

<sup>1 supports [placeholders](Values)</sup>

### button

| Name | Description | Required? | 
| ---- | ----------- | :-------: |
| `color`<sup>1</sup> | The RGB text color. | no |
| `isRight` | Display button one the right side or not. Default: `(false)` | no |
| `priority` | A (numeric) value that defines the priority, the button should be displayed with. | no |
| `text`<sup>1</sup> <sup>2</sup> | The (display) text. | no |
| `tooltip`<sup>1</sup> | The tooltip text. | no |

<sup>1 supports [placeholders](Values)</sup><br />
<sup>2 supports [icons](Icons)</sup>
