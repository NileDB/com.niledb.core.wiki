At the end of this article, you will be able to track your assets using NileDB Tracker App for Android and NileDB Core.

### Install dependencies

First of all, you should have Docker & Docker Compose installed. If this is not the case, you can follow the instructions in https://docs.docker.com/install/ and https://docs.docker.com/compose/install/ to install both.

### Install NileDB Core

Once you have Docker Compose installed, you will create a NileDB Core instance following next steps:

1. Create a folder:

```
# mkdir tracking-your-assets
# cd tracking-your-assets
```

2. Add "docker-compose.yml" file with the following contents:

```
version: "3.1"

services:
  db:
    container_name: db
    environment:
      POSTGRES_PASSWORD: postgres
    image: timescale/timescaledb-postgis:latest-pg10
    restart: always
    ports:
      - 5433:5432

  core:
    container_name: core
    depends_on:
      - db
    environment:
      - JAVA_OPTS="-Xms384m -Xmx384m"
    image: niledb/core
    links:
      - db
    ports:
      - 80:80
      - 1883:1883
    restart: always
```

3. Install NileDB Core:

```
# docker-compose up
```

