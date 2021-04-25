ranna is using so called `Spec`s. These are the sepcifications used to define the environment in which the provided code will be executed inside a sandbox.

## Spec Model

| Key | Value Type | Example | Description |
|-----|------------|---------|-------------|
| `image` | `string` | `golang:alpine` | An image used as base environment for the sandbox including necessary toolchains. |
| `entrypoint` | `string` | `go run` | Specifies the command used to invoke the code execution. The command is getting appended by the `filename` and assembled `arguments`. |
| `cmd` | `string` | `rustc main.rs && ./main` | When set it overrides the `entrypoint` value and does not append the file name. This is required for compilers not supporting JIT compiling or `run`-like commands. Arguments will be appended to the `cmd` though. |
| `filename` | `string` | `main.go` | The file name of the main file where the code will be injected into. This **must** be specified even though when `cmd` is set. In this case, the file mentioned there must match the file name, of course. |

## Spec Map

Specs are defined in a `SpecMap` with the language specified in the execution request as key and the assigned spec as value. Currently, the spec map is provided either via a local JSON or YAML file, which defaultly sits in `spec/spec.yaml` or `spec/spec.json`. You can define your own spec definitions or just use the [provided SpecMap](https://github.com/zekroTJA/ranna/blob/master/spec/spec.yaml).

If you want, you can also add some more specs to this file via pull request. 😉 