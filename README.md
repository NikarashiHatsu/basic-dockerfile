This is a simple Dockerfile to echo your name based on the Roadmap.sh's Basic Dockerfile challenge here:

https://roadmap.sh/projects/basic-dockerfile


### Instruction on how to run:

1. Open your terminal, and build the Dockerfile using `docker build -t hello-user .`.
2. Then, run the Image using `docker run hello-user`. You'll see "Hello, Captain!" as a response.
3. If you want to change the name being echoed using your name, run `docker run -e NAME=Your-name hello-user`.

For example:
`docker run -e NAME="Shiroyuki Hatsu" hello-user` will echoes: `Hello, Shiroyuki Hatsu!`.