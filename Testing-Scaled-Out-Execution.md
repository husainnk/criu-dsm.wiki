### SSH Key Setup
To automatically transfer images add the ssh key of local node to all the remote nodes

`[local_node ]~/.ssh/id_rsa.pub ------> remote_node [~/.ssh/authorized_keys]`

### Pipe Setup
Setup the Pipe for communication between the DSM components

Local Node
```
mkfifo /tmp/pipe_scp
```

Remote Node(s)
```
mkfifo /tmp/cmd
mkfifo /tmp/pipe_client

```
### Run the App

Terminal 1 - Local Node

Launch the application as super user
```
sudo ./<app_name>
```

Terminal 2 - Local Node
```


```
Terminal 3 - Local Node

Dump the process it will also launches the DSM server after dumping the code





























