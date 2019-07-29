
- [1 Get source code](#1-Get-source-code)
- [2 Installation](#2-Installation)
- [3.1 Run Directly](#3-Run)
- [3.2 Running in Docker](#4-Running-in-Docker)
  - [3.2.1 Build the image](#41-Build-the-image)
  - [3.2.2 Enter the iterative mode](#42-Enter-the-iterative-mode)
  - [3.2.3 Daemon mode](#43-Daemon-mode)

## 1 Get source code

```
$ git clone https://github.com/Bytom/vapor.git $GOPATH/src/github.com/vapor
```

Then, you have two ways to get vapor executable file:

1. compile source code
2. build it using Docker

## 2 Installation

```
$ cd $GOPATH/src/github.com/vapor
$ make install
```

## 3.1 Run Directly

Firstly, you need initialize node:

```
$ vapord init --chain_id=<chainId> --home <vapor-data-path>
```

For example, you can store vapor data in `$HOME/bytom/vapor`:

```
$ vapord init --chain_id=<chainId> --home $HOME/bytom/vapor
```

Then, start your node:

```
$ vapord node --home <vapor-data-path>
```

## 3.2 Running in Docker

### 3.2.1 Build the image

```
$ cd $GOPATH/src/github.com/vapor
$ docker build -t vapor .
```

### 3.2.2 Enter the iterative mode

```
$ docker run -it --net=host -v <vapor/data/directory/on/host/machine>:/root/.vapor vapor:latest
```

vapor data directory has three config files:

- `config.toml`
- `federation.json`
- `node_key.txt`

Use `exit` to exit Docker's iterative mode.

### 3.2.3 Daemon mode

For example,

```bash
$ docker run -d --net=host -v <vapor/data/directory/on/host/machine>:/root/.vapor vapor:latest vapord node --web.closed --auth.disable
```

To list the running containers and check their container id, image, corresponding command, created time, status, name and ports being used:

```
$ docker container ls
```

or

```
$ docker ps
```

To execute a command inside a container, for example:

```
$ docker exec -it <containerId> vaporcli create-access-token <tokenId>
```

To stop a running container:

```
$ docker stop <containerId>
```

To remove a container:

```
$ docker rm <containerId>
```
