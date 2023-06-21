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
### Setup DSM Components

Terminal 1 - Local Node

```
SCP=1 ; while [ 1 ] ; do cat /tmp/pipe_scp ;  ~/criu-dsm/scripts/dsm_scp.sh <app_name> <host_name> ; done
```

Terminal 2 - Remote node

```
~/criu-dsm/restorer.sh  <Remote Node ID>

# for remote node 1
~/criu-dsm/restorer.sh 1 
```

Terminal 2 - Remote node

Edit the IP of the local node in criu-dsm/criu-3.15/dsm_client/config.h
```
cd criu-dsm/criu-3.15/dsm_client;
vi config.h # Edit the SERVER_ADDR variable

make clean; make ;

sudo ./dsm_client listen 1
```

Terminal 4 - Local Node

Launch the application as super user
```
sudo ./<app_name>
```

Terminal 5 - Local Node

Dump the process, it will also launch the DSM server after dumping the images.
```
DUMP=1 ; ~/criu-dsm/scripts/dsm_dump_transform.sh <app_name>

```
































