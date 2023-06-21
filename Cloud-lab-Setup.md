In the developer machine, clone the dsm_server branch.

Run the setup scripts for local node and remote node in the developer machine.

### Local node setup

Setup kernel image
```
cd scripts
./setup_cloud_lab.sh  <cloudlab hostname>  --setup-kernel
```
And reboot the server.

```
cd scripts
./setup_cloud_lab.sh  <cloudlab hostname> dsm_server
```


### Remote node setup
```
cd scripts
./setup_cloud_lab.sh  <cloudlab hostname>  --setup-kernel
```
And reboot the server.

```
cd scripts
./setup_cloud_lab.sh  <cloudlab hostname> dsm_client
```
