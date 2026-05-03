# Tools

  - [Jetbrains Rider](https://www.jetbrains.com/rider/)
  - [Docker Desktop](https://www.docker.com/products/docker-desktop)

# Environment Setup

We are going to use a docker image to execute the integration test suite against, this docker image contains a PostgreSQL server. For each integration test suite the data set is restored. To make sure this does not take too long, the data is not stored to disk but to a so-called RAM disk. The consequence of this is that when the docker container is stopped, the data is __lost__.

## Docker Setup

  - Pull the Docker image: `docker pull stariongroup/cdp4-test-database-community-edition:5.0.0`
  - Create the CDP4-COMET docker network: `docker network create cdp4-comet`
  - Start the docker container: 
  
```
docker run -p 5432:5432 \
  --tmpfs /var/lib/postgresql/18/docker:rw,size=1g,mode=700 \
  -it -d \
  --name cdp4-test-database-community-edition \
  --net cdp4 \
  -e POSTGRES_PASSWORD=cdp4-comet \
  stariongroup/cdp4-test-database-community-edition:5.0.0 \
  -c fsync=off \
  -c synchronous_commit=off \
  -c full_page_writes=off \
  -c shared_buffers=512MB \
  -c max_locks_per_transaction=2048 \
  -c statement_timeout=3000
```

## CDP4-COMET WebServices

The purpose of the integration test suite is to test the CDP4-COMET WebServices. Therefore we must make sure to start them. Make sure that the URL of the database is known to the CDP4-COMET WebServices by updating the `CometServer/appsettings.Development.json` file of the CDP4-COMET WebServices project.


## Seed test data

Before the test suite can be executed the test data needs to be seeded. This is done by `POST`ing the test-data Annex C.3 zip archive to the database via the CDP4-COMET WebServices.

  - Make sure the `cdp4-test-database-community-edition` docker container is running
  - Get the latest version of the test data set using `git fetch` and `git pull`
  - Create a zip archive from the test [data set](https://github.com/RHEAGROUP/ecss-10-25-annexc-integration-tests/tree/development/Data)
  - `curl --form file=@"Data.zip" http://localhost:5000/Data/Exchange`

# Execute Integration test suite

> ⚠️ The updated settings file should not be committed to the git repository

  - Open the integration test solution using Jetbrains Rider
  - Make sure that the integration test suite settings connect to your local instance by updating the `settings.json` file
  - run all the tests and verify that all tests are passing
