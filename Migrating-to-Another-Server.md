# Migrating to Another Server

Eventually we'll have some automation around this, but for now just be sure to follow the steps below to make sure the new server has all of the required software.

## VM Configuration

Use a decent-sized VM, ~100GB disk with multiple CPUs.  Don't worry about installing the ops agent, as we'll install it here.

## Software installation

The software stack needed for this VM is pretty simple: just `docker`, `git`, and `nginx`, which can all be installed like so:

```bash
curl -fsSL https://get.docker.com | sh
sudo apt-get update && sudo apt-get install nginx git unzip

# The GCP ops monitor is also helpful and not always available from the GCP cloud shell
curl -sSO https://dl.google.com/cloudagents/add-google-cloud-ops-agent-repo.sh
sudo bash add-google-cloud-ops-agent-repo.sh --also-install

# Software for setting up a certificate
sudo apt install snapd
sudo snap install snapd  # to upgrade to latest snapd
sudo apt-get remove certbot  # to uninstall any installed certbot
sudo ln -s /snap/bin/certbot /usr/local/bin/certbot
sudo certbox --nginx
```

Once everything is installed, be sure to clone the repository to its expected location:

```bash
$ sudo mkdir /opt/ckan-catalog
$ sudo git clone https://github.com/natcap/data.naturalcapitalproject.stanford.edu \
    /opt/ckan-catalog/data.naturalcapitalproject.stanford.edu
```

`nginx` configuration can be installed with the command below (use `make fetch-nginx-config` in the repo if you need to update it):

```bash
cd /opt/ckan-catalog/data.naturalcapitalproject.stanford.edu/host-nginx
sudo ./install.sh
```


## Software configuration

It's helpful to retrieve the configuration from the prior VM if possible.  Copy these over from the old VM to the new one.   The data needed, specifically are:

1. The CKAN `.env` configuration file, located at `/opt/ckan-catalog/data.naturalcapitalproject.stanford.edu/.env`
2. The Docker volume containing the postgres data, `/var/lib/docker/volumes/datanaturalcapitalprojectstanfordedu_pg_data`
   * NOTE: zip up the volume for faster and easier transmission of database files.
3. The Docker volume containing the CKAN data (needed for metadata files), `/var/lib/docker/volumes/datanaturalcapitalprojectstanfordedu_ckan_data`

Once these are all in the right place, let's build the docker cluster:

```
$ cd /opt/ckan-catalog/data.naturalcapitalproject.stanford.edu
$ sudo docker compose build && sudo docker compose up --detach --remove-orphans
```

Once the containers are up, the site should be online, but it's very likely that the datasets won't be listed in the dataset search page.

With the cluster up, we can confirm that the datasets are indeed there with

```
$ sudo docker compose exec ckan bash
# ckan dataset list
```

If the datasets aren't there, there's probably something wrong with the database copy.  CKAN stores all its dataset information in the postgres database.

Assuming all the datasets are listed there, the issue is likely that `solr` just needs to have its index rebuilt:

```
$ sudo docker compose exec ckan bash
# ckan search-index rebuild
```

## DNS Configuration

Our setup requires that we have a functioning SSL certificate on the host, as the LB expects to communicate over HTTPS with the backend.  To do this, follow these steps:

1. In the NatCap Servers project, add a subdomain for the new vm.  You'll see some in there with the `dh*` prefix as an example.  This should be an A record pointing to the VM's public IP address.
2. On the new VM, run `sudo certbot --nginx` and select the domain you just created.
3. On the new VM, test certificate renewal with `sudo certbot renew --dry-run`

## Backups and DR

Navigate to the "Backups and DR" product in GCP.  Add the new VM's disk to the appropriate backup plan to enable backups.

## Test the VM

In your browser, navigate to `https://<new vm external IP>` and/or the new DNS name created for the VM.  We just want to make sure that SSL is working, so you can ignore any "unsafe" warnings from the certificate not matching the name used.  If all is working properly, you should see the CKAN site.


## Add to the Load Balancer
Once all of the above is working as expecting, add the VM to the Network Endpoint Group and delete the old vm from the endpoint group.  Verify that you can still access CKAN through the browser.

Shut down the old VM.  Retain it for a few weeks just in case.

## Clean up SSL config
Since this VM only needs to be accessible from behind the load balancer, we can go ahead and delete evidence of the machine's public presence.  The letsencrypt certificate need not actually be able to be renewed; the LB doesn't validate the certificate, it seems.

1. Edit the VM to remove the public IP address (set to `None`)
2. Delete the new DNS record created for the VM, since it's no longer needed