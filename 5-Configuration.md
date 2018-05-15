Synapps can be configured by using the function `set(paramName, value)`

# Sample
```
var synapps = require('@synapps/core');
var app = synapps();
app.set('name', 'myApp');
```

# Parameters

| paramName     | value type    | default       | description   |
| ------------- | ------------- | ------------- | ------------- |
| name          | String        | 'synapps'     | name of the application  |
| defaultPolicy | String        | undefined     | default policy for routes |
| staticDir     | String        | undefined     | absolute path of the static folder serving  |
| apiDir        | String        | undefined     | scale all router paths in a subdirectory |
| debug         | String        | 'error'       | debug level to log |
| maxWorker     | Integer       | cpu count     | max worker count |
| ipcLocalPort  | Integer       | 8000          | tcp port used for communication beetween worker and master |
| logFile       | String        | app folder / synapps.log | log file path |
| tls           | Object        | undefined     | cluster tls parameters |
