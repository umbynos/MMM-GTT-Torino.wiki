## How to develop locally magic mirror modules

In order to develop seamlessly Magic Mirror modules you can use [this docker container](https://hub.docker.com/r/bastilimbach/docker-magicmirror/).

1. Install docker
2. Create and run the Magic Mirror docker container with:
```
docker run -d -p 80:8080 --restart always -v ~/magic_mirror/config:/opt/magic_mirror/config -v ~/magic_mirror/modules:/opt/magic_mirror/modules -v /etc/localtime:/etc/localtime:ro --name magic_mirror bastilimbach/docker-magicmirror
```
Magic Mirror will be available at `<YOUR_IP>:80`

3. clone this module (or the one you are developing) inside `~/magic_mirror/modules` with `git clone git@github.com:umbynos/MMM-GTT-Torino.git`
4. enjoy! 😇

### Notes
When you make some important change in the code and a browser refresh is not enough, you can restart Magic Mirror with `docker restart magic_mirror`.

You should be able to see the logs in the frontend by using Developer Tools. But for example `node_helper.js` is run in the backend, thus is not able to print errors/logs inside the browser console.
To see the logs you have to use `docker logs -f magic_mirror` (`-f` stands for follow)