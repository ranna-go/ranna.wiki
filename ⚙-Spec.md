ranna is using so called `Spec`s. These are the sepcifications used to define the environment in which the provided code will be executed inside a sandbox.
<!--
## Spec Model

| Key | Value Type | Example | Description |
|-----|------------|---------|-------------|
| `image` | `string` | `golang:alpine` | An image used as base environment for the sandbox including necessary toolchains. |
| `entrypoint` | `string` | `go run` | Specifies the command used to invoke the code execution. The command is getting appended by the `filename` and assembled `arguments`. |
-->