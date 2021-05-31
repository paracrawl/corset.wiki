# Corset Front End and API

This page explains the functionalities of the front end web application, contained
in `dp-front`. The web app is built on Flask + Jinja2. It uses PostgreSQL as the database engine and Redis + Celery for background tasks management.

## Architecture

Corset functionalities are, most of them, asynchronous. This means that for
every view, at least two endpoints are defined: one to render the view to the user
and another one to perform business logic. The view will make a request to the
business logic endpoint asynchronously.

This web app displays data by hydrating the rendered view. This means that, except
for a few cases, the view is rendered empty and then it is filled with contents
retrieved with JavaScript.

The business logic is synchronous but executed in [asynchronous Gunicorn workers](https://docs.gunicorn.org/en/latest/design.html#async-workers). 

## API

The API connects the back-end functionalities with the front-end. Since the back-end
server is not necessarily open to public connections, the front-end server 
works as a proxy for `/api` requests. Requests sent to the `/api` endpoint
will be proxied to the back-end server, where the API lives.

The available API endpoints are described in the following table.

<table>
    <thead>
        <th>Resource</th>
        <th>Method</th>
        <th>Request body</th>
        <th colspan=2>Response code</th>
        <th>Response body</th>
    </thead>
    <tbody>
        <tr>
            <td rowspan=3>/search</td>
            <td rowspan=3>GET</td>
            <td rowspan=3>
                base_corpus: int <br />
                custom_corpus: int <br />
                search_term: str <br />
                search_lang: str <br />
                rows: int <br />
                field: str
            </td>
            <td>200</td>
            <td>Results found</td>
            <td>SearchResponse</td>
        </tr>
        <tr>
            <td>400</td>
            <td>Non-valid query</td>
            <td></td>
        </tr>
        <tr>
            <td>404</td>
            <td>No results</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan=3>/search/history</td>
            <td rowspan=3>GET</td>
            <td rowspan=3>
                limit: int <br />
            </td>
            <td>200</td>
            <td>Results found</td>
            <td>SearchRequest[]</td>
        </tr>
        <tr>
            <td>400</td>
            <td>Non-valid query</td>
            <td></td>
        </tr>
        <tr>
            <td>404</td>
            <td>No results</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan=3>/corpora/query</td>
            <td rowspan=3>POST</td>
            <td rowspan=3>
                name: str <br />
                topic: int <br />
                size: str <br />
                download_format: str <br />
                file: FileStorage <br />
                source_lang: int <br />
                target_lang: int <br />
                collection: int <br />
            </td>
            <td>201</td>
            <td>Query corpus created</td>
            <td>task_id: str</td>
        </tr>
        <tr>
            <td>400</td>
            <td>Non-valid query</td>
            <td></td>
        </tr>
        <tr>
            <td>500</td>
            <td>Error while creating query corpus</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan=3>/corpora/base</td>
            <td rowspan=3>GET</td>
            <td rowspan=3>
            </td>
            <td>200</td>
            <td>Results found</td>
            <td>BaseCorpus[]</td>
        </tr>
        <tr>
            <td>400</td>
            <td>Non-valid query</td>
            <td></td>
        </tr>
        <tr>
            <td>404</td>
            <td>No results</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan=3>/corpora/base/{id}</td>
            <td rowspan=3>GET</td>
            <td rowspan=3>
                preview: bool <br />
                preview_rows: int <br />
                preview_start: int
            </td>
            <td>200</td>
            <td>Base Corpus found</td>
            <td>BaseCorpus</td>
        </tr>
        <tr>
            <td>400</td>
            <td>Non-valid query</td>
            <td></td>
        </tr>
        <tr>
            <td>404</td>
            <td>No results</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan=3>/corsets</td>
            <td rowspan=3>POST</td>
            <td rowspan=3>
                base_corpus: int <br />
                query_corpus: int
            </td>
            <td>201</td>
            <td>Query request launched</td>
            <td>BaseCorpus</td>
        </tr>
        <tr>
            <td>400</td>
            <td>Non-valid query</td>
            <td></td>
        </tr>
        <tr>
            <td>500</td>
            <td>Could not launch Query Request</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan=3>/corsets</td>
            <td rowspan=3>GET</td>
            <td rowspan=3>
            </td>
            <td>200</td>
            <td>Corsets found</td>
            <td>
                QueryRequest[]
            </td>
        </tr>
        <tr>
            <td>400</td>
            <td>Non-valid query</td>
            <td></td>
        </tr>
        <tr>
            <td>404</td>
            <td>Corsets not found</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan=3>/corsets/{query_request_id}</td>
            <td rowspan=3>GET</td>
            <td rowspan=3>
                preview: bool <br />
                preview_rows: int <br />
                preview_start: int
            </td>
            <td>200</td>
            <td>Corset found</td>
            <td>
                QueryRequest <br />
                Sentences[] if preview enabled
            </td>
        </tr>
        <tr>
            <td>400</td>
            <td>Non-valid query</td>
            <td></td>
        </tr>
        <tr>
            <td>404</td>
            <td>Corset not found</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan=3>/corsets/highlights</td>
            <td rowspan=3>GET</td>
            <td rowspan=3>
            </td>
            <td>200</td>
            <td>Results found</td>
            <td>
                QueryRequest[]
            </td>
        </tr>
        <tr>
            <td>400</td>
            <td>Non-valid query</td>
            <td></td>
        </tr>
        <tr>
            <td>404</td>
            <td>Results not found</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan=3>/job</td>
            <td rowspan=3>GET</td>
            <td rowspan=3>
                limit: int <br />
                all: bool <br />
            </td>
            <td>200</td>
            <td>Results found</td>
            <td>
                QueryRequest[]
            </td>
        </tr>
        <tr>
            <td>400</td>
            <td>Non-valid query</td>
            <td></td>
        </tr>
        <tr>
            <td>404</td>
            <td>Results not found</td>
            <td></td>
        </tr>
    </tbody>
</table>

## Generating corsets

Corsets are generated in a Celery task. This allows for parallel corset generation,
process monitoring and non-blocking concurrent requests.

The process of generating a corset is as follows:

1. User fills the Query form and provides a set of sentences to generate the corset from.
2. The user-provided data is sent through the API to the backend. 
3. The corset is generated inside a Celery task.
4. While the corset is being generated, the front-end requests the process status
in a certain interval, and displays that status to the user.
5. Once the corset is generated, the process is tagged as ready.