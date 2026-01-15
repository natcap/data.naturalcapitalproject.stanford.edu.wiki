# Development Processes

## Steps for running a local CKAN docker compose cluster:

**Prerequisite**: You must have docker compose installed and configured on your machine. Docker must be running before building the ckan container.

**`make` target:** `make ckan-dev`

The configuration for the development version of the CKAN cluster is contained in `docker-compose.dev.yml`. This includes configuration to enable [Compose Watch](https://docs.docker.com/compose/how-tos/file-watch/) on the `ckan` service. When changes are made to local files within the `src` directory, these will automatically be copied into the `ckan` container. `docker-compose.dev.yml` also takes advantage of compose's [environment variable precedence rules](https://docs.docker.com/compose/how-tos/environment-variables/envvars-precedence/) to set `CKANEXT__MAPPREVIEW__CLIPPING_SERVICE_URL=http://localhost:8000`, so you don't need to manually change this value in `.env`.

Additionally, `docker-compose.dev.yml` builds the `ckan` container from a different Dockerfile than we use in production. `ckan/Dockerfile.dev` contains a couple of extra steps to enable development and debug mode:
- Sets `debug=true` in `ckan.ini` (which enables auto-reload of templates / js / css on file change; see the docs [here](https://docs.ckan.org/en/latest/maintaining/configuration.html#debug))
- Installs CKAN's dev requirements (`ckan/dev-requirements.txt`)

You can use `make ckan-dev` to build and run the compose cluster with a single command. If you instead want to do this manually, use the following commands:
- To build the cluster: `docker compose -f docker-compose.dev.yml build`
- To launch the cluster: `docker compose -f docker-compose.dev.yml up --watch`

If you need to rebuild a single container, you often don't need to kill the whole cluster. You can instead leave it running and re-build / re-launch just the relevant service, e.g.:
- `docker compose -f docker-compose.dev.yml build ckan`
- `docker compose -f docker-compose.dev.yml up ckan --watch`

**Caveats:**
- Changes to `.env` will require rebuilding the cluster in order to apply properly
- Changes to `src/ckanext-natcap/ckanext/natcap/plugin.py` do require rebuilding the `ckan` container
    - You can automate rebuilding `ckan` upon changes to a local python file in `docker-compose.dev.yml` by adding the following block in `services > ckan > develop > watch`. An example of this is commented out in `docker-compose.dev.yml`. 

```
- action: rebuild
  path: path/to/script[s]
```

_Note: Rebuilding `ckan` is not instantaneous and it therefore may not be desirable to rebuild every time a developer makes changes to a file. This can instead be added at the developer's discretion._


## Steps for running a local `clipping-service` instance:

**Prerequisite:** You must have gone through the google auth process in order to run the clipping service locally, as it requires a GCS connection.

**`make` targets:** `make env-clip` and `make clipping-service`

- Build and run the development CKAN docker compose cluster (`docker-compose.dev.yml` sets `CKANEXT__MAPPREVIEW__CLIPPING_SERVICE_URL=http://localhost:8000`)
- Run `make env-clip` to create a new environment and install the clipping service dependencies (note: you can skip rebuilding the environment if no changes to dependencies are needed since the last build)
- Activate the environment: `mamba activate env-clip`
- Launch the service: `make clipping-service`
- The clipping service should now be accessible at `http://127.0.0.1:8000` and should automatically reload when code changes are detected. To test that it's live, you can visit `http://localhost:8000/hello` and should see "Hello, World!"

## Adding data to CKAN

**Prerequisite:** Data are stored in the `natcap-data-cache` Google Cloud Storage bucket and metadata has been created for the dataset using Geometamaker. If the dataset is a shapefile or other multi-part file, the metadata YAML should describe the zip archive containing the dataset.

To add data to a local CKAN cluster, run:

`python create-or-update-dataset.py <gmm-metadata.yml> --dev`

**Note:** `create-or-update-dataset.py` has several dependencies, which are listed at the top of the file. It is recommended to install them within a conda/mamba environment and then run the script with this environment activated.