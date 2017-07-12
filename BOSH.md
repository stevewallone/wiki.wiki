# PCF Ops Man
- Director credentials found in OpsMan Tile->Credentials->Directory Credentials

- Targeting bosh director from ops man VM.
  * v2 - bosh2 alias-env opsdir -e 172.28.91.50 --ca-cert=/var/tempest/workspaces/default/root_ca_certificate 
  * v1 - "bosh --ca-cert /var/tempest/workspaces/default/root_ca_certificate target 172.28.101.50"
# bosh-deployment
https://github.com/cloudfoundry/bosh-deployment

# CLI 2.0
Installation https://bosh.io/docs/cli-v2.html#install

# CLI 1.0
Delete/Cancel a task - bosh tasks --debug   (And then ctrl-C and answer prompt with 'y')
