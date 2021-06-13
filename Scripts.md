Scripts can be used to realize any kind of custom logic for a workspace, based on [Node.js](https://nodejs.org/).

Press `F1`, select `Power Tools: Scripts` and choose one of the following commands:

| Name | Description |
| ---- | ----------- |
| `New Script ...` | Opens an editor with a new script. |
| `Open Script ...` | Opens an existing script file in an editor. |
| `Run Script ...` | Runs a script for the currently opened text editor. |

## Demo

![demo-scripts.gif](https://raw.githubusercontent.com/egodigital/vscode-powertools/master/img/demo-scripts.gif)

## Other languages

Instead of executing JavaScript code, you are also able to compile from:

* [CoffeeScript](https://coffeescript.org)

## Constants

### $cancel

Stores the current [CancellationToken](https://code.visualstudio.com/api/references/vscode-api#CancellationToken) object, to check if the user wants to cancel the script.

```javascript
if ($cancel.isCancellationRequested) {
    // user wants to cancel
}
```

### $html

An instance of `AllHtmlEntities` class of [html-entities module](https://www.npmjs.com/package/html-entities).

```javascript
$writeHtml(`
This <span style="color: red;">text is unparsed</span>
and the following one is ${ $html.encode('<span style="color: yellow;">parsed</span>') }.
`);
```

### $workspaces

Provides a grouped list of `WorkspaceInfo` objects.

```javascript
for (let workspaceName in $workspaces) {
    const WS = $workspaces[ workspaceName ];

    // 'WS' is a 'WorkspaceInfo' instance
    // or an array of it, if there are at least 2
    // workspaces with the same name
    // 
    // s. https://egodigital.github.io/vscode-powertools/api/interfaces/_contracts_.workspaceinfo.html
}
```

## Functions

### $alert( msg )

Shows a (warning) popup.

```javascript
await $alert('Hello, TM!');
```

### $clear( )

Clears the console.

```javascript
$clear();

$writeLine('Hello, TM!');
```

### $dump( val )

Dumps a value or object and writes it to the console.

```javascript
$dump({
    'TM': '1979-09-05',
    'MK': 19790923
});
```

### $getWorkspaces( )

Returns a sorted list of all known workspaces.

```javascript
for (let ws of $getWorkspaces()) {
    // for 'ws', s. $workspaces constant
}
```

### $require( module )

Includes a module from the extension context, what means, that you can use any module, which is shipped with the extension.

```javascript
const moment = $require('moment');

const UTC_NOW = moment.utc();
```

### $sleep( sec )

Waits for a specific number of seconds.

```javascript
// waits 5 seconds
await $sleep(5);
// you also can use floating numbers
await $sleep(23.979);
```

### $withProgress( task )

Short version of [withProgress() function](https://code.visualstudio.com/api/references/vscode-api#window).

```javascript
const RESULT = await $withProgress(async (progress, cancelToken) => {
    let sum = 0;
    for (let i = 0; i < 20; i++) {
        if (cancelToken.isCancellationRequested) {
            return false;
        }

        progress.report({
            message: `Processing item ${ i + 1 } ...`,
            increment: 1 / 20 * 100.0,
        });

        sum += i;

        await $sleep(1);
    }

    return sum;
});
```

### $write( val )

Writes something as text to the console without adding a line break.

```javascript
$write('Hello, ');
$write(' TM!');
```

### $writeHtml( html )

Writes something as unparsed HTML code to the console.

```javascript
$writeHtml(`
This is a <strong style="text-decoration: underline;">HTML message</strong>
with some <span style="color: red;">red text</span> and an image:<br /><br />
<img src="https://www.e-go-mobile.com/site/assets/files/1040/ego_life_website_rot-880x550.jpg">
`);
```

### $writeLine( val )

Writes something as text to the console and adds a line break.

```javascript
$writeLine('Hello, TM!');
```

### $writeMarkdown( markdown )

Writes [Markdown](https://github.com/showdownjs/showdown) to the console.

```javascript
$writeMarkdown(`
# Header 1

## Header 2

![e.GO Life](https://www.e-go-mobile.com/site/assets/files/1040/ego_life_website_rot-880x550.jpg)
`);
```

## Modules

| Name | Description |
| ---- | ---- |
| `_` | [lodash](https://lodash.com/) |
| `$fs` | [fs-extra](https://github.com/jprichardson/node-fs-extra) |
| `$helpers` | [vscode-helpers](https://github.com/mkloubert/vscode-helpers) |
| `$moment` | [Moment.js](https://momentjs.com) |
| `$path` | [Node.js path module](https://nodejs.org/api/path.html) |
| `$vscode` | [Visual Studio Code API](https://code.visualstudio.com/api/references/vscode-api) |
