Docker image jump box "cfjump" - https://github.com/RamXX/cfjump

# PCF
- If a bosh task is killed and the opsman director is still showing "in progress"

>     SSH to OM VM and become root
>     Switch to postgres user
>     Execute psql    (note: no password required)
>     > \connect tempest_production   
>    Execute example:
>    UPDATE installs SET status='failed', finished_at='2017-05-04T13:58:39.620Z', finished=true WHERE id='23';

- ssh to Ops Man VM : ssh ubuntu@172.28.91.5   (welcome1)

- Viewing the PCF Manifest from Ops Man - https://<opsman/debug/files

- Director credentials found in OpsMan Tile->Credentials->Directory Credentials

- Targeting bosh director from ops man VM. "bosh --ca-cert /var/tempest/workspaces/default/root_ca_certificate target 172.28.101.50"

# PCF Azure

- the bosh private key used to ssh to VMs can be retrieved from OpsMan->Director Tile->Azure Config
  (at the bottom of the page is the private key)

