**Get an image from docker hub**<br>
`docker pull <org>/<image>:latest`

**Run an image**
`docker run -it <repository> /bin/bash`<br>
`docker run -v `pwd`:/app -it <repository> /bin/bash`

**Enter command line on a running container**
`docker exec -it <container id> bash

**Reference**<br>
`https://docs.docker.com/get-started`
