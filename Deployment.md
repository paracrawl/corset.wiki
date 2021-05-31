# Deployment

Corset is distributed as a set of Docker containers which can be managed using [docker-compose](docker-compose.yaml).

```
docker-compose up -d
```

## Docker containers

The table below shows relevant information about each Docker container. 

<table>
    <thead>
        <tr>
            <th>Container name</th>
            <th>Container image</th>
            <th>Root</th>
            <th>Port</th>
            <th>Data path</th>
            <th>Depends on</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>dp-solr</td>
            <td>solr:latest</td>
            <td></td>
            <td>8983</td>
            <td>/var/solr</td>
            <td></td>
        </tr>
        <tr>
            <td>dp-postgres</td>
            <td>postgres:latest</td>
            <td></td>
            <td>5432</td>
            <td>/var/lib/postgresql/data</td>
            <td></td>
        </tr>
        <tr>
            <td>dp-back</td>
            <td>dp-back:latest</td>
            <td>/opt/dp/back</td>
            <td>5000</td>
            <td>/opt/dp/back/data</td>
            <td>dp-postgres</td>
        </tr>
        <tr>
            <td>dp-front</td>
            <td>dp-front:latest</td>
            <td>/opt/dp/front</td>
            <td>5000</td>
            <td>/opt/dp/front/data</td>
            <td>dp-postgres <br /> dp-back</td>
        </tr>
    </tbody>
</table>

The only port that needs to be public is `dp-front:5000`, which is the entrypoint
for the web app.

## Data paths

This web app stores relevant information in each data path. These paths should be mounted as docker volumes for their contents to persist.

* For `dp-back`, this is the data folder structure:
  * `data/logs`: API gunicorn logs, Celery logs
  * `data/redis-data`: data used by redis
  * `data/corsets`: generated custom corpora
* For `dp-front`, this is the data folder structure:
  * `data/logs`: Gunicorn logs

## Flask app configuration

Some settings for `dp-back` and `dp-front` are defined in `back/app/config.py` and `front/app/config.py`, respectively.

* `dp-back` settings (`back/app/config.py`):
  * `CORSET_SIZE`: object containing an amount of sentences for each corset size: small, medium and large.
  * `CORPORA_LINE_LIMIT`: maximum amount of sentences to process from user uploaded files (query corpus/sample text)
  * `CORPORA_SAMPLE_SIZE`: maximum amount of sentences that will be extracted from a corset to generate an excerpt for preview
* `dp-front` settings (`front/app/config.py`):
  * `ENABLE_NEW_LOGINS`: if true, lets new users log in. If false, only users that already logged in in the past will be able to sign in.
  * `BANNED_USERS`: list of users that should not be able to log in.
  * `ADMINS`: list of users with admin privileges
  * `GOOGLE_OAUTH_CLIENT_ID`: Client ID for Google Login
  * `GOOGLE_OAUTH_CLIENT_SECRET`: Client Secret for Google Login

## Environment variables

Some settings are set through environment variables. The table below lists the required variables for each container and their possible values.

**`SECRET_KEY` must have the same value in both `dp-back` and `dp-front`**

<table>
    <thead>
        <tr>
            <th>Container name</th>
            <th>Variable</th>
            <th>Default value</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>dp-solr</td>
            <td>SOLR_JAVA_MEM</td>
            <td>-Xms8g -Xmx8g</td>
            <td>Memory configuration for Solr</td>
        </tr>
        <tr>
            <td rowspan=3>dp-postgres</td>
            <td>POSTGRES_DB</td>
            <td>dpdb</td>
            <td>
                Database name. The container will create this database automatically when launched
            </td>
        </tr>
        <tr>
            <td>POSTGRES_USER</td>
            <td>dpdb</td>
            <td rowspan=2>
                Username and password used to access the database.
                The container will set these credentials up automatically when
                launched
            </td>
        </tr>
        <tr>
            <td>POSTGRES_PASSWORD</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan=7>dp-back</td>
            <td>DATABASE_URL</td>
            <td></td>
            <td>URL to access the database in the form: <code>postgresql://[USER]:[PASSWORD]@dp-postgres:5432/dpdb</code>
        </tr>
        <tr>
            <td>SOLR_URL</td>
            <td>http://dp-solr:8983/solr</td>
            <td>URL to access the Solr platform</td>
        </tr>
        <tr>
            <td>SOLR_USR</td>
            <td></td>
            <td rowspan=2>
                If your Solr instance is protected with HTTP Basic Auth, specify
                credentials here
            </td>
        </tr>
        <tr>
            <td>SOLR_PWD</td>
            <td></td>
        </tr>
        <tr>
            <td>DEBUG</td>
            <td>0</td>
            <td>Enable debug mode (live code refresh)</td>
        </tr>
        <tr>
            <td>CORS_ORIGINS</td>
            <td>http://localhost:5000</td>
            <td>
                Add allowed CORS origins (separated by <code>|</code>). The default value should be enough for a standard deployment
            </td>
        </tr>
        <tr>
            <td>SECRET_KEY</td>
            <td>development key</td>
            <td>Flask Secret Key, which determines legitimacy of sessions</td> 
        </tr>
        <tr>
            <td rowspan=4>dp-front</td>
            <td>DATABASE_URL</td>
            <td></td>
            <td>URL to access the database in the form: <code>postgresql://[USER]:[PASSWORD]@dp-postgres:5432/dpdb</code>
        </tr>
        <tr>
            <td>API_URL</td>
            <td>http://dp-back:5000</td>
            <td>URL to access the API</td>
        </tr>
        <tr>
            <td>DEBUG</td>
            <td>0</td>
            <td>Enable debug mode (live code refresh)</td>
        </tr>
        <tr>
            <td>SECRET_KEY</td>
            <td>development key</td>
            <td>Flask Secret Key, which determines legitimacy of sessions</td> 
        </tr>
    </tbody>
</table>