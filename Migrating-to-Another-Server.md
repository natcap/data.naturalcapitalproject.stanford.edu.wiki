# Migrating to Another Server

Eventually we'll have some automation around this, but for now just be sure to follow the steps below to make sure the new server has all of the required software.

## Software installation

The software stack needed for this VM is pretty simple: just `docker`, `git`, and `nginx`, which can all be installed like so:

```bash
curl -fsSL https://get.docker.com | sh
sudo apt-get update && sudo apt-get install nginx git unzip

# The GCP ops monitor is also helpful and not always available from the GCP cloud shell
curl -sSO https://dl.google.com/cloudagents/add-google-cloud-ops-agent-repo.sh
sudo bash add-google-cloud-ops-agent-repo.sh --also-install

# letsencrypt also appears to be needed?  Work In Progress
# sudo apt install snapd
# sudo snap install snapd  # to upgrade to latest snapd
# sudo apt-get remove certbot  # to uninstall any installed certbot
# sudo ln -s /snap/bin/certbot /usr/local/bin/certbot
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
