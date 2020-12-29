# Run Test in Containers

Most of CDK functions are designed to run inside containers with different privileges.  
  
 https://github.com/Xyntax/CDK/tree/main/test 

This script helps to simulate a victim container in remote host, build CDK source and upload binary to test.

## Install Requirements

* Local: Python3.6+
* Remote Test Server: Linux with docker installed.

```
cd CDK-deploy-test
pip install -r requirements.txt
```

## Config
Edit lib/conf.py add your test server addr and local sourcecode dir.
```
class SERVER: # your remote server for test
    HOST = '39.104.80.49'
    USER = 'root'
    KEY_PATH = '/Users/xy/.ssh/lezhen-cdk.pem'

class CDK:
    # local source-code dir to run `go build`
    BUILD_PATH = '/usr/local/go/bin/src/github.com/Xyntax/CDK/cmd/cdk' 
    # build command
    BUILD_CMD = 'cd {} && CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build cdk.go'.format(BUILD_PATH)
    # binary after build
    BIN_PATH = '/usr/local/go/bin/src/github.com/Xyntax/CDK/cmd/cdk/cdk'
    
    # you can keep it unchanged
    REMOTE_HOST_PATH = '/root/cdk-fabric'
    REMOTE_CONTAINER_PATH = '/cdk-fabric'
```

## Run Test
```
python main.py
```

codes:
```
/lib/conf.py : for configuration  
/lib/remote_action: control remote server to run CDK commands.  
/main.py : entry, with all test commands and excepted outputs.  
```
