To extend the dockerfile to utilise in python developement for other solutions or development pipelines the following can be used to update the proto files from any APK version and also generate the python files

```
FROM ghcr.io/d-fens/tstoapkpatcher:main

# install the proto compiler
RUN curl -LO https://github.com/protocolbuffers/protobuf/releases/download/v25.1/protoc-25.1-linux-x86_64.zip && \
  unzip protoc-25.1-linux-x86_64.zip -d /usr/local/ && \
  pip install -U protoletariat

# append to the patching script (quote EOF for backticks)
RUN cat <<"EOF" >> patch.sh
  echo "Generating python proto files (development)"
  mkdir -p /apk/pytsto
  protoc --python_out /apk/pytsto/ --proto_path=/apk/proto/ `find /apk/proto/ -type f -iname "*.proto" -printf "%f "`
  protol --create-package --in-place --python-out /apk/pytsto/ protoc --proto-path=/apk/proto/ `find /apk/proto/ -type f -iname "*.proto" -printf "%f "`
EOF
```
