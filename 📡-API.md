ranna is accessed via a HTTP REST API.

## Models

### `Spec`

A spec is a definition for the sandbox provider which image to use and how to execute the code snippet.

*Example:*
```json
{
  "image": "golang:alpine",
  "entrypoint": "go run",
  "filename": "main.go"
}
```

### `ExecutionReqeust`

The reuqest model used to execute code.

```json
{
  "language": "python3",
  "code": "print('Hello world!')",
  "arguments": ["argument", "values"],
  "environment": {
    "key": "value"
  }
}
```

### `ExecutionResponse`

Response model returned from the API when executing code.

```json
{
  "stdout": "Hello world!\n",
  "stderr": ""
}
```

### `ErrorModel`

Response model returned when something went wrong.

```json
{
  "error": "code execution timed out",
  "code": 400
}
```

## Endpoints

### `GET /v1/spec`

Returns a map of runner environment specifications where the key is
the `language` specifier and the value is the `spec`.

```
> GET /v1/spec HTTP/2
```

The response of this request will look like following:

```
< HTTP/2 200 OK
< Server: ranna
< Content-Type: application/json
< Content-Length: 155
```
```json
{
  "go": {
    "image": "golang:alpine",
    "entrypoint": "go run",
    "filename": "main.go"
  },
  "python3": {
    "image": "python:alpine",
    "entrypoint": "python3",
    "filename": "main.py"
  }
}
```

### `POST /v1/exec`

Execute code.

```
> POST /v1/exec HTTP/2
> Content-Type: application/json
```
```json
{
  "language": "python3",
  "code": "print('Hello world!')",
  "arguments": ["some", "crazy", "arguments"],
  "environment": {
    "MYVAR": "my value"
  }
}
```

The response of this request will look like following:

```
< HTTP/2 200 OK
< Server: ranna
< Content-Type: application/json
< Content-Length: 39
```
```json
{
  "stdout": "Hello world!\n",
  "stderr": ""
}
```