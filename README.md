Before starting development, make sure you’re in the correct directory and have the right devcontainer configuration linked for your platform.

## 🔧 Setup Instructions

Navigate to the .devcontainer directory:

```bash
cd .devcontainer/
```

Create a symbolic link for your operating system:

For Linux:

```bash
ln -s devcontainer.linux.json devcontainer.json
```

For MacOS:

```bash
ln -s devcontainer.darwin.json devcontainer.json
```

## Opening in Dev Container

1. Open the project in VS Code.
2. Press `F1` or `Ctrl+Shift+P` to open the Command Palette.
3. Select `Dev Containers: Reopen in Container`.

### AWS Credentials Setup (Required)

This dev container pulls a private Docker image from AWS ECR, so AWS credentials must be configured on your host machine.


## Hasura DB

The Hasura database schema files are located in:
`hasura/schema`

## Proto Hello World Example

Service definition from `protobuf/v1/helloworld.proto`:

```protobuf
syntax = "proto3";

package template.v1;


import "google/api/annotations.proto";
import "google/api/field_behavior.proto";

option go_package = "github.com/machanirobotics/teamplate/protobuf/v1;templatev1";
option java_multiple_files = true;
option java_outer_classname = "HelloWorldProto";
option java_package = "com.machanirobotics.teamplate.helloworld.protobuf.v1";


// The greeting service definition.
service Greeter {
  // Sends a greeting.
  rpc SayHello(SayHelloRequest) returns (SayHelloResponse) {
    option (google.api.http) = {
      post: "/v1/greeter:sayHello"
      body: "*"
    };
  }
}

// The request message containing the user's name.
message SayHelloRequest {
  // The name of the person to greet.
  string name = 1 [(google.api.field_behavior) = REQUIRED];
}

// The response message containing the greetings.
message SayHelloResponse {
  // The greeting message.
  string message = 1;
}
```

## Proto Generation

To generate the protocol buffer code, use `buf`:

```bash
buf dep update
buf generate
```
