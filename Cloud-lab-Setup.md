In the developer machine, clone the dsm_server branch.

Run the setup scripts for local node and remote node in the developer machine.

### Local node setup
```
cd scripts
./setup_cloud_lab.sh  <cloudlab hostname> dsm_server
```
And reboot the server.

### Remote node setup
```
cd scripts
./setup_cloud_lab.sh  <cloudlab hostname> dsm_client
```
And reboot the server.