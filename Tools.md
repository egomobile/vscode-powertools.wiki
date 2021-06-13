A set of useful and handy helpers.

## Code Execution

Executes a line of (JavaScript) code.

![demo-tools1.gif](https://raw.githubusercontent.com/egodigital/vscode-powertools/master/img/demo-tools1.gif)

Enter `$help` to open the list of available functions and modules.

### Constants

#### $cancel

The [CancellationToken](https://code.visualstudio.com/api/references/vscode-api#CancellationToken) object, to check the current progress state.

```javascript
$cancel.isCancellationRequested
```

#### $e

Stores the content of the active text editor, if available.

```javascript
$alert( $e )
```

#### $progress

The [Progress](https://code.visualstudio.com/api/references/vscode-api#Progress) object, to control the current progress state ... s. [withProgress()](https://code.visualstudio.com/api/references/vscode-api).

```javascript
$progress.report({ message: 'Hello, TM!' })
```

### Functions

#### $alert(msg)

Shows a (warning) popup.

```javascript
$alert("Hello, TM!")
```

#### $asc(str)

Handles a value as string and returns the ASCII (codes).

```javascript
$asc("T")
```

#### $base64(val, enc?)

Converts a value to a Base64 string.

```javascript
$base64("mkloubert:P@ssword123!")
```

#### $bcrypt(val, saltOrRounds?)

Handles a value as string and hashes with [bcrypt](https://en.wikipedia.org/wiki/Bcrypt).

```javascript
$bcrypt("MyP@ssword123!", 10)
```

#### $bcryptcomp(val, hash)

Handles a value and a hash as strings and checks, with [bcrypt](https://en.wikipedia.org/wiki/Bcrypt), if they match.

```javascript
$bcryptcomp("MyP@ssword123!", "$2a$10$JemKONAF8YtWJR88jIh52O7a2011ntsCJCzUwMC.hMIbQb1jylLs.")
```

#### $beautify()

Beautifies the code in the active editor and opens the result in a new one.

The following languages are supported:

* CSS
* HTML
* JavaScript
* JSON
* XML

```javascript
$beautify
```

#### $buff(val, enc?)

Converts a value to a [Buffer](https://nodejs.org/api/buffer.html), if needed.

```javascript
$buff('Hello, TM!', 'utf8')
```

#### $cb(val?)

Copies a value to clipboard or returns the current (text) value, if no argument is defined.

```javascript
$cb("TM+MK")
```

#### $cmd(id, ...args)

Executes a [Visual Studio Code command](https://code.visualstudio.com/api/references/commands).

```javascript
$cmd("editor.action.selectAll")
```

#### $cmyk(cOrHex, m?, y?, k?)

Converts CMYK color from or to hex.

```javascript
$cmyk(167, 255, 4)
```

#### $code(val, lang?)

Handles a value as string to display it in a webview with syntax highlight.

```javascript
$code("const TM = \'1979-09-05\';\\n\\nalert(TM);", "javascript")
```

#### $compile()

Compiles the code in the active editor and opens the result in a new one.

The following languages are supported:

* CoffeeScript
* LESS
* Pug

```javascript
$compile
```

#### $csv(data)

Handles data as string in CSV format and displays them.

```javascript
$csv( $GET('https://example.com/file.csv') )
```

#### $DELETE(url, body?, headers?)

Starts a HTTP DELETE request.

```javascript
$DELETE("https://example.com/users/19861222")
```

#### $emojis(search?)

Returns a list of [emojis](https://www.npmjs.com/package/node-emoji), by using an optional filter.

```javascript
$emojis("heart")
```

#### $excel()

Handles data as Excel workbook and displays its data.

```javascript
$excel("https://example.com/myWorkbook.xlsx")
```

#### $exec()

Executes the code in the currently running editor.

```javascript
$exec
```

#### $full(path)

Returns a full path.

```javascript
$full("dir1/subDir1_1/myFile.txt")
```

#### $GET(url, headers?)

Starts a HTTP GET request.

```javascript
$GET("https://example.com/users/19790905")
```

#### $guid(version?)

Generates a GUID.

```javascript
$guid
```

#### $hash(algo, val, asBlob?)

Hashes a value.

```javascript
$hash("sha1", "TM+MK")
```

#### $hsl(hOrHex, s?, l?)

Converts HSL color from or to hex.

```javascript
$hsl(1, 2, 3)
```

#### $htmldec(val)

Handles a value as string, and decodes the HTML entities.

```javascript
$htmldec("5979 &gt; 23979")
```

#### $htmlenc(val)

Handles a value as string, and encodes the HTML entities.

```javascript
$htmlenc("<tm>")
```

#### $img(dataOrUrl)

Handles a value as image (or image url) and displays it.

```javascript
$img( "https://www.e-go-mobile.com/site/assets/files/1965/batch_ego_life_website_weiss-1600x550px.jpg" )
```

#### $insert(val)

Handles a value as string and inserts it into the selected text (or cursor) of the currently opened text editor.

```javascript
$insert( $uuid )
```

#### $ip(version6?, timeout?)

Tries to detect the public IP address.

```javascript
$ip(true)
```

#### $ip4(timeout?)

Tries to detect the public IP address (version 4).

```javascript
$ip4
```

#### $ip6(timeout?)

Tries to detect the public IP address (version 6).

```javascript
$ip6
```

#### $load(uri, headers?)

Loads data from an URI.

```javascript
$load("https://www.e-go-mobile.com/site/assets/files/1965/batch_ego_life_website_weiss-1600x550px.jpg")
```

#### $ltrim(val)

Handles data as string and trims from leading whitespaces.

```javascript
$ltrim('  TM + MK   ')
```

#### $lower(val)

Handles data as string and converts to lower case characters.

```javascript
$lower('tm + MK')
```

#### $map(...locs)

Handles geo locations and displays markers on a map.

```javascript
$map("ik}tH{a|c@pg@gvO")
$map([50.782131, 6.047182], [50.775635, 6.132818])
$map({ lat: 50.782131, lng: 6.047182 }, { lat: 50.775635, lng: 6.132818 })
$map({ lat: 51.782131, lng: 7.047182 }, [51.775635, 7.132818], "ik}tH{a|c@pg@gvO")
```

#### $md(markdown)

Handles a value as [Markdown](https://github.com/showdownjs/showdown) string.

```javascript
$md("# Header 1\\n\\nHello, TM!")
```

#### $md5(val, asBlob?)

Hashes a value with MD5.

```javascript
$md5("TM+MK")
```

#### $now(timezone?)

Returns the current [time](https://momentjs.com/) with an optional [timezone](https://momentjs.com/timezone/).

```javascript
$now("Europe/Berlin")
```

#### $PATCH(url, body?, headers?)

Starts a HTTP PATCH request.

```javascript
$PATCH("https://example.com/users/19790905")
```

#### $polyline(val)

Converts from and to [polyline](https://developers.google.com/maps/documentation/utilities/polylinealgorithm).

```javascript
$polyline("_p~iF~ps|U_ulLnnqC_mqNvxq`@")
```

#### $POST(url, body?, headers?)

Starts a HTTP POST request.

```javascript
$POST("https://example.com/users/19790905")
```

#### $PUT(url, body?, headers?)

Starts a HTTP PUT request.

```javascript
$PUT("https://example.com/users/19790905")
```

#### $pwd(length?, allowedChars?)

Generates a password.

```javascript
$pwd(64)
```

#### $r(id)

Extended [require() function](https://nodejs.org/api/modules.html#modules_require), which also allows to access the [modules of that extension](https://github.com/egodigital/vscode-powertools/blob/master/package.json).

```javascript
$r("moment").utc()
```

#### $read(file, enc?)

Reads data from a file. Relative paths will be mapped to the directory of the currently opened editor or the `.vscode-powertools` sub folder inside the user's home directory.

```javascript
$read("myFile.txt")
```

#### $rgb(rOrHex, g?, b?)

Converts RGB color from or to hex.

```javascript
$rgb(5, 9, 79)
```

#### $res(val, mapper?)

Resolves a value.

```javascript
$res( Promise.resolve("TM"), s => s.toLowerCase() )
```

#### $rtrim(val)

Handles data as string and trims from ending whitespaces.

```javascript
$rtrim('  TM + MK   ')
```

#### $sha1(val, asBlob?)

Hashes a value with SHA-1.

```javascript
$sha1("TM+MK")
```

#### $sha256(val, asBlob?)

Hashes a value with SHA-256.

```javascript
$sha256("TM+MK")
```

#### $sha384(val, asBlob?)

Hashes a value with SHA-384.

```javascript
$sha384("TM+MK")
```

#### $sha512(val, asBlob?)

Hashes a value with SHA-512.

```javascript
$sha512("TM+MK")
```

#### $str(val, enc?)

Returns a value or object as string that is NOT `(null)` and NOT `(undefined)`.

```javascript
$str(5979 + 23979)
```

#### $tab(val)

Opens a value as text in a new editor tab.

```javascript
$tab("TM+MK")
```

#### $trim(val)

Handles data as string and trims from leading and ending whitespaces.

```javascript
$trim('  TM + MK   ')
```

#### $uglify()

Uglifies the code in the active editor and opens the result in a new one.

The following languages are supported:

* CoffeeScript
* CSS
* HTML
* JavaScript
* JSON
* LESS
* XML

```javascript
$uglify
```

#### $unwrap(val, maxLevel?, level?)

Unwraps a value from being a function.

```javascript
$unwrap(() => 5979)
```

#### $upper(val)

Handles data as string and converts to upper case characters.

```javascript
$upper('tm + MK')
```

#### $utc()

Returns the current [time](https://momentjs.com/) in [UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time).

```javascript
$utc
```

#### $uuid(version?)

Alias for `$guid`.

```javascript
$uuid
```

#### $write(file, data, enc?)

Writes data to a file. Relative paths will be mapped to the directory of the currently opened editor or the `.vscode-powertools` sub folder inside the user's home directory.

```javascript
$write("myFile.txt", "Data to write. Can be a string, stream or buffer")
```

#### $yaml(val)

Handles a value as [YAML string](https://en.wikipedia.org/wiki/YAML) and returns it as object.

```javascript
$yaml( $load("https://raw.githubusercontent.com/swagger-api/swagger-samples/master/java/inflector-dropwizard-guice/src/main/swagger/swagger.yaml") )
```

### Modules

Name | Description | Example
---- | ----------- | -------
`_` | [lodash](https://lodash.com/) | `_.isString(5979)`
`$fs` | [fs-extra](https://github.com/jprichardson/node-fs-extra) | `$fs.existsSync("/path/to/something")`
`$h` | [helpers](https://github.com/egodigital/vscode-powertools/blob/master/src/helpers.ts) | `$h.normalizeString("TM+MK")`
`$m` | [Moment.js](https://momentjs.com/) | `$m()`
`$o` | [opn](https://www.npmjs.com/package/opn) | `$o("https://e-go-digital.com")`
`$vs` | [Visual Studio Code API](https://code.visualstudio.com/api/references/vscode-api) | `$vs.commands.getCommands`

### Key bindings

If you would like to define [key bindings](https://code.visualstudio.com/docs/getstarted/keybindings) for quick access, you can use the following command:

| Name | Description |
| ---- | ----------- |
| `ego.power-tools.codeExecution` | Opens the input box for executing JavaScript code. |

## Generate TypeScript Code

Generates [TypeScript](https://www.typescriptlang.org/) code from JSON/JavaScript, TOML, XML/XSL or YAML (this command is only available, if you have an active, opened JSON/JavaScript, TOML, XML/XSL or YAML editor).

![demo-tools3.gif](https://raw.githubusercontent.com/egodigital/vscode-powertools/master/img/demo-tools3.gif)

**Keep in mind: JavaScript code will be executed and NOT parsed as JSON documents!**

## Send To

Sends the file of the currently, active editor to a destination.

Currently supported are:

* [Slack](https://slack.com)

### Key bindings

If you would like to define [key bindings](https://code.visualstudio.com/docs/getstarted/keybindings) for quick access, you can use the following command:

| Name | Description |
| ---- | ----------- |
| `ego.power-tools.sendTo` | Opens the list of sub commands for send the current file to a destination. |

## TCP proxies

Manages TCP proxies.

![demo-tools2.gif](https://raw.githubusercontent.com/egodigital/vscode-powertools/master/img/demo-tools2.gif)

### Key bindings

If you would like to define [key bindings](https://code.visualstudio.com/docs/getstarted/keybindings) for quick access, you can use the following command:

| Name | Description |
| ---- | ----------- |
| `ego.power-tools.tcpProxies` | Opens the list of sub commands for handling TCP proxies. |
