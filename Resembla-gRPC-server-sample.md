# Use Resembla via gRPC

1. build
```sh
cd src
make
sudo make install
cd executable
make
sudo make install
cd ../../
cd misc/grpc/src
make
```

2. run server
```sh
resembla_index ../../../misc/sample/apple.tsv
./resembla_server ../../../misc/sample/apple.tsv
```

3. run client
```sh
# launch another shell
# move to project root
./misc/grpc/python/sample_client.py
```