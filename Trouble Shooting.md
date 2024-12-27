## Unable to launch Development Container - Dns Error

If you are unable to launch the development container locally on linux, and you are seeing the error message:
```
Caused by: dns error: failed to lookup address information: Try again
```
in the build log file, you may need to update Dockers `daemon.json` file.

In terminal run:
```sh
$ nmcli dev show | grep 'IP4.DNS' 
IP4.DNS[1]:                             10.0.0.2
```
This give you that dns server (10.0.0.2) you are current using on your network.

Now using that dns run the following to test if the dns is working:
```sh
$ docker run --dns 10.0.0.2 busybox nslookup google.com
Server:		10.0.0.2
Address:	10.0.0.2:53

Non-authoritative answer:
Name:	google.com
Address: 142.251.33.174

Non-authoritative answer:
Name:	google.com
Address: 2607:f8b0:400b:80c::200e
```

Once confirmed working add `dns` entry to `daemon.json`
For Docker Desktop the file will  be `~/.docker/daemon.json`
Otherwise `/etc/docker/daemon.json:`

```json
{
  "builder": {
    "gc": {
      "defaultKeepStorage": "20GB",
      "enabled": true
    }
  },
  "experimental": false,
  "dns": ["10.0.0.2", "8.8.8.8"]
}
```

Restart Docker Desktop and try to launch the development container again.

---

See Also: [Docker image DNS lookup error: How to resolve](https://bobcares.com/blog/docker-image-dns-lookup-error/)