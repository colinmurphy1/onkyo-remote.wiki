Onkyo Remote uses environment variables to configure the software. These are the environment variables that can be configured, and their default values:

| Variable        | Required  | Description | Default Value  |
| --------------- | --------- | ----------- | -------------- |
| `RECEIVER_IP`   | Yes       | The IPv4 address of your Onkyo receiver. | `0.0.0.0` |
| `HTTP_PORT`     | No        | The port the HTTP service runs on. | `8080` |
| `ISCP_LOGGING`  | No        | Enables or disables logging of ISCP commands. | `true` |
| `ENABLE_REMOTE` | No        | Enables or disables the web-based remote (not yet implemented) | `true` |
| `GIN_MODE`      | No        | Enables or disables Gin logging. Set to `production` to disable logging. | (not set) |

At the bare minimum, `RECEIVER_IP` must be set.