# demo-go-generated-code

A single Go module whose **generated code is scanned as source at 0%**:

- `internal/svc/` — real business code (~90% covered)
- `mocks/` — mockery output (`*.go`, not `*_test.go`)
- `api/v1/` — protobuf + gRPC output (`*.pb.go`, `*_grpc.pb.go`)
- `gen/openapi/` — oapi-codegen output (`*.gen.go`)

The default `sonar-project.properties` excludes only `*_test.go`/`vendor`, so all three
generated packages count toward coverage and drag the number down.
