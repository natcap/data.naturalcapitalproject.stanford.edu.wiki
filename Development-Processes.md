# Development Processes

## Steps for running a local CKAN docker compose cluster:

**Prerequisite**: You must have docker compose installed and configured on your machine.

The configuration for the development version of the CKAN cluster is contained in `docker-compose.dev.yml`. This includes configuration to enable [Compose Watch](https://docs.docker.com/compose/how-tos/file-watch/) on the `ckan` service. When changes are made to local files within the `src` directory, these will automatically be copied into the `ckan` container. 

`docker-compose.dev.yml` builds the `ckan` container from a different Dockerfile than we use in production. `ckan/Dockerfile.dev` contains a couple of extra steps to enable development and debug mode:
- Sets `debug=true` in `ckan.ini` (which enables auto-reload of templates / js / css on file change; see the docs [here](https://docs.ckan.org/en/latest/maintaining/configuration.html#debug))
- Installs CKAN's dev requirements (`ckan/dev-requirements.txt`)

To build the cluster: `docker compose -f docker-compose.dev.yml build`
To launch the cluster: `docker compose -f docker-compose.dev.yml up --watch`

If you need to rebuild a single container, you often don't need to kill the whole cluster. You can instead leave it running and re-build / re-launch just the relevant service, e.g.:
- `docker compose -f docker-compose.dev.yml build ckan`
- `docker compose -f docker-compose.dev.yml up ckan --watch`

**Caveats:**
- Changes to `.env` will require rebuilding the cluster in order to apply properly
- Changes to `src/ckanext-natcap/ckanext/natcap/plugin.py` do require rebuilding the `ckan` container

## Steps for running a local `clipping-service` instance:

**Prerequisite:** You must have gone through the google auth process in order to run the clipping service locally, as it requires a GCS connection.

- Set `CKANEXT__MAPPREVIEW__CLIPPING_SERVICE_URL="http://localhost:8000"` in `.env`
- Build and run the CKAN docker compose cluster
- In `clipping-service/app/app.py`, uncomment `https://localhost:*` in the CORS headers (this will be set automatically in a future update!) 
- From within `clipping-service/app/`:
  - Create a new environment and install the clipping service dependencies from `requirements.txt`, e.g.:
      - `mamba create -n clip -y -c conda-forge python=3.12`
      - `mamba env update -n clip --file requirements.txt`
  - Activate the environment: `mamba activate clip`
  - Spin up the clipping service: `python -m gunicorn app:app --reload`
- The clipping service should now be accessible at `http://127.0.0.1:8000` and should automatically reload when code changes are detected. To test that it's live, you can visit `http://localhost:8000/hello` and should see "Hello, World!"