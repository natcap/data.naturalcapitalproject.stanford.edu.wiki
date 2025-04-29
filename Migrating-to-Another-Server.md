# Migrating to Another Server

Eventually we'll have some automation around this, but for now just be sure to follow the steps below to make sure the new server has all of the required software.

## Software installation

The software stack needed for this VM is pretty simple:

1. Docker (IMPORTANT: use the docker.com version, not the one in the apt repos: https://docs.docker.com/engine/install/)
2. `nginx`, for the reverse-proxy (`apt install nginx`)
3. Certbot, for a LetsEncrypt certificate: https://certbot.eff.org/instructions?ws=nginx&os=snap.  Run the configuration for the domain `data.naturalcapitalproject.stanford.edu`.
4. `git`, to clone the repository with most of the site's work in it (`apt install git`)

Once everything is installed, be sure to clone the repository to its expected location:

```bash
$ sudo mkdir /opt/ckan-catalog
$ sudo git clone https://github.com/natcap/data.naturalcapitalproject.stanford.edu \
    /opt/ckan-catalog/data.naturalcapitalproject.stanford.edu
```


## Software configuration

It's helpful to retrieve the configuration from the prior VM if possible.  Copy these over from the old VM to the new one.   The data needed, specifically are:

1. The CKAN NGINX configuration, located at `/etc/nginx/sites-available/ckan`.  Once this file is copied, symlink it into `/etc/nginx/sites-enabled`
2. The CKAN `.env` configuration file, located at `/opt/ckan-catalog/data.naturalcapitalproject.stanford.edu/.env`
3. The Docker volume containing the postgres data, `/var/lib/docker/volumes/datanaturalcapitalprojectstanfordedu_pg_data`
4. The Docker volume containing the CKAN data (needed for metadata files), `/var/lib/docker/volumes/datanaturalcapitalprojectstanfordedu_ckan_data`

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
