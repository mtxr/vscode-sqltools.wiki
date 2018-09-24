In your settings file (user or workspace) you can add the following options:

## General Options

| Option | Description | Type | Options | Default | 
|---|---|---|---|---|
| `sqltools.autoConnectTo` | Name of the connection to auto connect on start | `string`| | `null` |
| `sqltools.logging` | Show debugging messages on console. | `boolean` | `[true, false]` | `true` |
| `sqltools.showStatusbar` | Toggle statusbar visibility. | `boolean` | `[true, false]` | `true` | 
| `sqltools.logLevel` | Show debugging messages on console. | `string` | `["DEBUG","INFO","WARN","ERROR"]` | `DEBUG` |
| `sqltools.queryTimeout` | Timeout in seconds for killing query process after the timeout. | `number` | | `300000` |
| `sqltools.historySize` | Number of queries to keep on History. | `number` | | `100` |
| `sqltools.showResultOnTab` | Show results using new tab. | `boolean` | `[true,false]` | `false` | 
| `sqltools.clearOutput` | Clear output for new commands. | `boolean` | `[true,false]` | `false` | 
| `sqltools.previewLimit` | Global show records limit. | `number` | | `10` | 


## Format Options

| Option | Description | Type | Options | Default | 
|---|---|---|---|---|
| `sqltools.format.indent_size` | Indent size | `number` | | `2` |


## Connections Options

Read [connection page here](wiki/Connections).
