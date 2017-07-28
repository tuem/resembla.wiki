### Overview

- gRPC server and client sample program
- request
  - query: string
- response:
  - sorted list of {text, similarity}

### Sample code

- https://github.com/tuem/resembla/tree/grpc-sample/misc/grpc
  - server program: src/resembla_server.cpp
  - client program: python/resembla_client.py
  - gRPC service definitions: protos/resembla.proto
  - generation script: generate_grpc_templates.sh
  - generated files: include/, src/grpc/, python/resembla_pb2*

### Build

```sh
# build libresembla
cd src
make
sudo make install
# build resembla_index
cd executable
make
sudo make install
cd ../../
# build gRPC server sample
cd misc/grpc/src
make
```

### Run server

```sh
resembla_index ../../../misc/sample/apple.tsv
./resembla_server ../../../misc/sample/apple.tsv
```

### Run client

```sh
# launch another shell
# move to project root
./misc/grpc/python/resembla_client.py [queries]
```