# localhost URLs for calling locally-hosted API

## Unless you are trying to call the API from within a Docker container/environment:
### Mac users
`api_url = "http://0.0.0.0:8000/v1"`

### Windows users:
`api_url = "http://localhost:8000/v1"`

## Calling the API from within a Docker environment, such as the Docker setup of using [REopt-API-Analysis repository](https://github.com/NREL/REopt-API-Analysis):
`api_url = "http://host.docker.internal:8000/v1"`

or

`api_url = "http://gateway.docker.internal:8000/v1"`