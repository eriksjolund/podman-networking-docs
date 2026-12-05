# podman-networking-docs

This guide describes how to configure networking for __rootless Podman__.

> [!NOTE]
> Support for Slirp4netns was removed in Podman 6.0

__Solution:__ Use Pasta instead.

# Inbound TCP/UDP connections

## Overview

Methods for listening TCP/UDP sockets:

| method | source address preserved | native performance | support for binding to specific network device | minimum port number |
|-|-|-|-|-|
| [socket activation (systemd user service)](#socket-activation-systemd-user-service) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | [ip_unprivileged_port_start](https://github.com/eriksjolund/podman-networking-docs#configure-ip_unprivileged_port_start) |
| [socket activation (systemd system service with User=)](#socket-activation-systemd-system-service-with-user) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | 0 |
| pasta             | :heavy_check_mark: | | :heavy_check_mark: | [ip_unprivileged_port_start](https://github.com/eriksjolund/podman-networking-docs#configure-ip_unprivileged_port_start) |
| pasta + custom network | | | | [ip_unprivileged_port_start](https://github.com/eriksjolund/podman-networking-docs#configure-ip_unprivileged_port_start) |
| slirp4netns + port_handler=slirp4netns | :heavy_check_mark: | | | [ip_unprivileged_port_start](https://github.com/eriksjolund/podman-networking-docs#configure-ip_unprivileged_port_start) |
| slirp4netns + port_handler=rootlesskit | | | | [ip_unprivileged_port_start](https://github.com/eriksjolund/podman-networking-docs#configure-ip_unprivileged_port_start) |
| host | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | [ip_unprivileged_port_start](https://github.com/eriksjolund/podman-networking-docs#configure-ip_unprivileged_port_start) |

Support for preserving the source address with pasta + custom network is under development (see [PR 28478](https://github.com/containers/podman/pull/28478)).

## Valid method combinations

The methods

* pasta
* pasta + custom network
* slirp4netns + port_handler=rootlesskit
* slirp4netns + port_handler=slirp4netns
* host

are mutually exclusive.

Socket activation can be combined with the other methods.

For example, you can combine __socket activation__ with __pasta + custom network__ to get __source address preserved__ and __native speed__ communication to an HTTP reverse proxy that
is running on a custom network.

## Source address preserved

Example:

If the source address __is preserved__ in the incoming TCP connection,
then nginx is able to see the IP address of host2 (192.0.2.10)
where the curl request is run.

``` mermaid
flowchart LR
    curl-->nginx["nginx container"]
    subgraph host1
    nginx
    end
    subgraph host2 ["host2 ip=192.0.2.10"]
    curl
    end
```

nginx logs the HTTP request as coming from _192.0.2.10_
```
192.0.2.10 - - [15/Jun/2023:07:41:18 +0000] "GET / HTTP/1.1" 200 615 "-" "curl/8.1.1" "-"
```

If the source address __is not preserved__, nginx sees another
source address in the TCP connection.
For example, if the nginx container is run with __slirp4netns + port_handler=rootlesskit__

```
podman run --network=slirp4netns:port_handler=rootlesskit \
           --publish 8080:80 \
           --rm \
           docker.io/library/nginx:latest
```

nginx logs the HTTP request as coming from _10.0.2.2_
```
10.0.2.2 - - [15/Jun/2023:07:41:18 +0000] "GET / HTTP/1.1" 200 615 "-" "curl/8.1.1" "-"
```

#### example: socket activation (systemd user service) - source address preserved

<details>
  <summary>Show example</summary>

-------------

This example uses two computers 
* _host1.example.com_ (for running the nginx web server)
* _host2.example.com_ (for running curl)

1. On _host1_ create user _test_, enable lingering for the user, and open TCP port 8080 in the firewall
   ```
   sudo useradd test
   sudo loginctl enable-linger test
   sudo firewall-cmd --add-port=8080/tcp
   ```
   Lingering keeps the user's services running after the user logs out.
   Skip the `firewall-cmd` command if _host1_ does not use firewalld.
2. Open an interactive shell session for the user _test_
   ```
   sudo machinectl shell test@
   ```
3. Create directories
   ```
   mkdir -p ~/.config/containers/systemd
   mkdir -p ~/.config/systemd/user
   ```
4. Create the file _/home/test/.config/containers/systemd/nginx.container_ containing
   ```
   [Container]
   Image=ghcr.io/nginx/nginx-unprivileged:latest
   ContainerName=mynginx
   Environment="NGINX=3;"
   
   [Install]
   WantedBy=default.target
   ```
5. Create the file _/home/test/.config/systemd/user/nginx.socket_ containing
   ```
   [Unit]
   Description=nginx socket
   
   [Socket]
   ListenStream=0.0.0.0:8080
   
   [Install]
   WantedBy=default.target
   ```
6. Reload the systemd user manager
   ```
   systemctl --user daemon-reload
   ```
7. Pull the container image
   ```
   podman pull ghcr.io/nginx/nginx-unprivileged:latest
   ```
8. Start the socket
   ```
   systemctl --user start nginx.socket
   ```
9. Test the nginx web server by accessing it from _host2_
   1. Log in to _host2_
   2. Run curl
       ```
       curl host1.example.com:8080
       ```
   3. Log out from _host2_
10. Check the logs in the container _mynginx_
    ```
    podman logs mynginx 2> /dev/null | grep "GET /"
    ```
    Example output:
    ```
    192.0.2.10 - - [15/Jun/2023:07:41:18 +0000] "GET / HTTP/1.1" 200 615 "-" "curl/8.1.1" "-"
    ```
    nginx logged the source address of the TCP connection to be 192.0.2.10 which matches the IP address of _host2.example.com_. Conclusion: the source address was preserved.

__Side note:__ If the feature request https://trac.nginx.org/nginx/ticket/237 gets implemented, the `Environment="NGINX=3;"` could be removed. This example makes use of the fact that "_nginx includes an undocumented, internal socket-passing mechanism_" quote from https://freedesktop.org/wiki/Software/systemd/DaemonSocketActivation/

-------------

</details>

#### example: pasta - source address preserved

<details>
  <summary>Show example</summary>

-------------

This example uses two computers 
* _host1.example.com_ (for running the nginx web server)
* _host2.example.com_ (for running curl)

1. On _host1_ create user _test_, enable lingering for the user, and open TCP port 8080 in the firewall
   ```
   sudo useradd test
   sudo loginctl enable-linger test
   sudo firewall-cmd --add-port=8080/tcp
   ```
   Lingering keeps the user's services running after the user logs out.
   Skip the `firewall-cmd` command if _host1_ does not use firewalld.
2. Open an interactive shell session for the user _test_
   ```
   sudo machinectl shell test@
   ```
3. Create directories
   ```
   mkdir -p ~/.config/containers/systemd
   ```
4. Create the file _/home/test/.config/containers/systemd/nginx.container_ containing
   ```
   [Container]
   Image=ghcr.io/nginx/nginx-unprivileged:latest
   ContainerName=mynginx
   Network=pasta
   PublishPort=0.0.0.0:8080:8080
   
   [Install]
   WantedBy=default.target
   ```
5. Reload the systemd user manager
   ```
   systemctl --user daemon-reload
   ```
6. Pull the container image
   ```
   podman pull ghcr.io/nginx/nginx-unprivileged:latest
   ```
7. Start the service
   ```
   systemctl --user start nginx.service
   ```
8. Test the nginx web server by accessing it from _host2_
   1. Log in to _host2_
   2. Run curl
       ```
       curl host1.example.com:8080
       ```
   3. Log out from _host2_
9. Check the logs in the container _mynginx_
   ```
   podman logs mynginx 2> /dev/null | grep "GET /"
   ```
   Example output:
   ```
   192.0.2.10 - - [15/Jun/2023:07:55:03 +0000] "GET / HTTP/1.1" 200 615 "-" "curl/8.1.1" "-"
   ```
   nginx logged the source address of the TCP connection to be 192.0.2.10 which matches the IP address of _host2.example.com_. Conclusion: the source address __is preserved__.

-------------

</details>

#### example: pasta + custom network - source address not preserved

<details>
  <summary>Show example</summary>

-------------

Follow the same steps as

[example: pasta - source address preserved](#example-pasta---source-address-preserved)

but replace `Network=pasta` with `Network=mynet.network`. Create the network unit
file `mynet.network` that defines a custom network. (_mynet_ is an arbitrarily chosen name)

In other words, replace step 4 with

4. Create the file _/home/test/.config/containers/systemd/nginx.container_ containing
   ```
   [Container]
   Image=ghcr.io/nginx/nginx-unprivileged:latest
   ContainerName=mynginx
   Network=mynet.network
   PublishPort=0.0.0.0:8080:8080
   
   [Install]
   WantedBy=default.target
   ```
   Create the file _/home/test/.config/containers/systemd/mynet.network_ containing
   ```
   [Network]
   Options=isolate=strict
   ```

In step 9, the source address __is not preserved__. nginx logs 10.89.0.2
instead of 192.0.2.10 (IP address for _host2.example.com_).

   ```
   podman logs mynginx 2> /dev/null | grep "GET /"
   ```
   The output should look something like
   ```
   10.89.0.2 - - [24/Jun/2024:07:10:59 +0000] "GET / HTTP/1.1" 200 615 "-" "curl/8.6.0" "-"
   ```

-------------

</details>

#### example: pasta + custom network + socket activation + libsdsock - source address preserved

<details>
  <summary>Show example</summary>

Status: experimental. (The use of [__libsdsock__](https://github.com/ryancdotorg/libsdsock) in this example makes it experimental)

Some container images do not support _socket activation_.
For example, this Containerfile defines a container image that has a web server that does not support _socket activation_.

   ```
   FROM docker.io/library/fedora
   RUN dnf -y install python3
   CMD ["python3","-m", "http.server", "8080", "--bind", "0.0.0.0"]
   ```

Such a container is typically configured with the `PublishPort` instruction in the container unit (for example `PublishPort=8080:8080`).
With pasta and a custom network, the _source address is not preserved_: the web server does not see the IP address of the client.

Fix this by using the library [__libsdsock__](https://github.com/ryancdotorg/libsdsock).
If you create a socket unit and preload __libsdsock__ in the web server, the client source address is preserved.

1. Create directory _dir_

2. Create the file _dir/Containerfile_ containing
   ```
   FROM docker.io/library/fedora as myweb
   RUN dnf -y install python3
   CMD ["python3","-m", "http.server", "8080","--bind", "0.0.0.0"]
   
   FROM docker.io/library/fedora as libsdsock-builder
   RUN dnf -y install gcc git make systemd-devel
   RUN git clone https://github.com/ryancdotorg/libsdsock.git
   RUN cd /libsdsock && make && make install

   FROM myweb
   RUN dnf -y install systemd-libs
   COPY --from=libsdsock-builder /usr/local/lib/libsdsock.so /usr/local/lib/libsdsock.so
   ```
   Note the difference from the original Containerfile. The file _/usr/local/lib/libsdsock.so_ and the
   RPM package _systemd-libs_ are installed.
3. Build the container image
   ```
   podman build -t myweb dir/
   ```
4. Create directories
   ```
   mkdir -p ~/.config/containers/systemd
   mkdir -p ~/.config/systemd/user
   ```
5. Create the file _~/.config/containers/systemd/mynet.network_ containing
   ```
   [Network]
   Internal=true
   Options=isolate=strict
   ```
6. Create the file _~/.config/systemd/user/myweb.socket_ containing
   ```
   [Socket]
   ListenStream=0.0.0.0:8080
   
   [Install]
   WantedBy=sockets.target
   ```
7. Create the file _~/.config/containers/systemd/myweb.container_ containing
   ```
   [Unit]
   Requires=myweb.socket
   After=myweb.socket

   [Container]
   Image=localhost/myweb
   Network=mynet.network
   Environment=LD_PRELOAD=/usr/local/lib/libsdsock.so
   Environment=LIBSDSOCK_MAP=tcp://0.0.0.0:8080=myweb.socket

   [Install]
   WantedBy=default.target
   ```
8. Reload the systemd user manager
   ```
   systemctl --user daemon-reload
   ```
9. Start the socket
   ```
   systemctl --user start myweb.socket
   ```
10. Fetch a web page with curl
    ```
    curl -s http://localhost:8080 | head -2
    ```
    The following output is printed
    ```
    <!DOCTYPE HTML>
    <html lang="en">
    ```
11. Run the command
    ```
    journalctl --user -xequ myweb.service | tail -1
    ```
    The following output is printed
    ```
    Aug 04 15:57:26 mycomputer systemd-myweb[12829]: 127.0.0.1 - - [04/Aug/2024 15:57:26] "GET / HTTP/1.1" 200 -
    ```

__result:__ The client source address is preserved.

</details>

#### example: slirp4netns + port_handler=slirp4netns - source address preserved

<details>
  <summary>Show example</summary>

-------------

Follow the same steps as

[example: pasta - source address preserved](#example-pasta---source-address-preserved)

but replace `Network=pasta` with `Network=slirp4netns:port_handler=slirp4netns`.

In other words, replace step 4 with

4. Create the file _/home/test/.config/containers/systemd/nginx.container_ containing
   ```
   [Container]
   Image=ghcr.io/nginx/nginx-unprivileged:latest
   ContainerName=mynginx
   Network=slirp4netns:port_handler=slirp4netns
   PublishPort=0.0.0.0:8080:8080
   
   [Install]
   WantedBy=default.target
   ```

-------------

</details>

#### example: slirp4netns + port_handler=rootlesskit - source address not preserved

<details>
  <summary>Show example</summary>

-------------

Follow the same steps as

[example: pasta - source address preserved](#example-pasta---source-address-preserved)

but replace `Network=pasta` with `Network=slirp4netns:port_handler=rootlesskit`.

In other words, replace step 4 with

4. Create the file _/home/test/.config/containers/systemd/nginx.container_ containing
   ```
   [Container]
   Image=ghcr.io/nginx/nginx-unprivileged:latest
   ContainerName=mynginx
   Network=slirp4netns:port_handler=rootlesskit
   PublishPort=0.0.0.0:8080:8080
   
   [Install]
   WantedBy=default.target
   ```

In step 9, the source address __is not preserved__. nginx logs 10.0.2.100
instead of 192.0.2.10 (IP address for _host2.example.com_).

   ```
   podman logs mynginx 2> /dev/null | grep "GET /"
   ```
   The output should look something like
   ```
   10.0.2.100 - - [15/Jun/2023:07:55:03 +0000] "GET / HTTP/1.1" 200 615 "-" "curl/8.1.1" "-"
   ```

-------------

</details>

#### example: host - source address preserved

<details>
  <summary>Show example</summary>

-------------

Follow the same steps as

[example: pasta - source address preserved](#example-pasta---source-address-preserved)

but remove the line `PublishPort=0.0.0.0:8080:8080` and replace `Network=pasta` with `Network=host`.

In other words, replace step 4 with

4. Create the file _/home/test/.config/containers/systemd/nginx.container_ containing
   ```
   [Container]
   Image=ghcr.io/nginx/nginx-unprivileged:latest
   ContainerName=mynginx
   Network=host
   
   [Install]
   WantedBy=default.target
   ```

-------------

</details>

## Performance

| method | native performance |
|-|-|
| socket activation (systemd user service) | :heavy_check_mark: |
| socket activation (systemd system service) | :heavy_check_mark: |
| pasta | |
| pasta + custom network | |
| slirp4netns + port_handler=slirp4netns | |
| slirp4netns + port_handler=rootlesskit | |
| host | :heavy_check_mark: |

The best performance is achieved with

* socket activation (systemd user service)
* socket activation (systemd system service)
* host

where there is no slowdown compared to running directly on the host.

The other methods, ordered from fastest to slowest:

1. pasta
2. slirp4netns + port_handler=rootlesskit
3. slirp4netns + port_handler=slirp4netns

## Support for binding to specific network device

| method | support for binding to specific network device |
|-|-|
| socket activation (systemd user service) | :heavy_check_mark: |
| socket activation (systemd system service) | :heavy_check_mark: |
| pasta | :heavy_check_mark: |
| pasta + custom network | |
| slirp4netns + port_handler=slirp4netns | |
| slirp4netns + port_handler=rootlesskit | |
| host | :heavy_check_mark: |

examples

#### example: socket activation (systemd user service) - bind to specific network device

<details>
  <summary>Show example</summary>

-------------

Specify the network device to bind to with the systemd directive [BindToDevice](https://www.freedesktop.org/software/systemd/man/systemd.socket.html#BindToDevice=) in the socket unit file.

For example, to bind to the ethernet interface _eth0_, add the line
```
BindToDevice=eth0
```
The socket unit file could look like this 

```
[Unit]
Description=example socket

[Socket]
ListenStream=0.0.0.0:8080
BindToDevice=eth0

[Install]
WantedBy=default.target
```


-------------

</details>

#### example: pasta - bind to specific network device

<details>
  <summary>Show example</summary>

-------------

To publish the TCP port 8080 and bind the listening socket to the
ethernet interface _eth0_ use the configuration lines

```
Network=pasta:-t,0.0.0.0%%eth0/8080:8080
```

under the `[Container]` section in the container file.

For example the file _/home/test/.config/containers/systemd/nginx.container_ containing

   ```
   [Container]
   Image=ghcr.io/nginx/nginx-unprivileged:latest
   ContainerName=mynginx
   Network=pasta:-t,0.0.0.0%%eth0/8080:8080
   
   [Install]
   WantedBy=default.target
   ```

If you want to publish a UDP port instead of a TCP port, replace `-t` with `-u` above.

__Side note 1:__ The quadlet configuration directive `PublishPort=` is not used.
The port is in this example published by specifying the pasta `-t` option.

__Side note 2:__ Due to how quadlet/systemd parses the configuration line, a percent sign (`%`)
needs to be escaped by doubling it (`%%`).

The percent sign should not be escaped when the network option is provided
as a command-line option for `podman run`, for example `--network=pasta:-t,0.0.0.0%eth0/8080:8080`

-------------

</details>


## Configure `ip_unprivileged_port_start`

Read the current setting

```
$ cat /proc/sys/net/ipv4/ip_unprivileged_port_start
1024
```

To set a new value (for example 443), create
the file _/etc/sysctl.d/99-mysettings.conf_
containing:

```
net.ipv4.ip_unprivileged_port_start=443
```

and reload the configuration

```
sudo sysctl --system
```

The setting is system-wide so changing it impacts all users on the system.

Giving this privilege to all users on the computer might not be what you want
because often you already know which systemd service should be listening on a privileged port.
If the software supports _socket activation_, an alternative is to set up a
systemd system service with `User=`. For details, see the
section [_Socket activation (systemd system service with User=)_](#socket-activation-systemd-system-service-with-user)

## Using the same port from multiple services

Using the same port from multiple services can be useful for

* zero downtime deployment (upgrading without interruption)
* load balancing

There are two alternatives.

| alternative | number of socket() | number of socket units | comment |
| --  |  -- |  -- | --   |
| alternative 1 | multiple | multiple | using systemd directive [`ReusePort=true`](https://www.freedesktop.org/software/systemd/man/latest/systemd.socket.html#ReusePort=) |
| alternative 2 | 1 | 1 | using systemd directive [`Sockets=`](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html#Sockets=) |

### Alternative 1: Use `ReusePort=true` to bind multiple sockets to the same port

The systemd directive [`ReusePort=true`](https://www.freedesktop.org/software/systemd/man/latest/systemd.socket.html#ReusePort=)
enables SO_REUSEPORT for the socket. Multiple socket units can listen on the same port if they all set `ReusePort=true`.

#### example: Use `ReusePort=true` to share a port between services

<details>
  <summary>Show example</summary>

Run two caddy static web sites that both listen on TCP/80.

Port 80 is below the default value of `ip_unprivileged_port_start` (1024).
First set `ip_unprivileged_port_start` to 80 or lower,
see [Configure `ip_unprivileged_port_start`](#configure-ip_unprivileged_port_start).

1. Create the file `~/Caddyfile.app1` containing
   ```
   {
	   admin off
   }

   http://localhost {
	   bind fd/3 {
		   protocols h1
	   }
	   log
	   respond "Hello from app 1
   "
   }
   ```
2. Create the file `~/Caddyfile.app2` containing
   ```
   {
	   admin off
   }

   http://localhost {
	   bind fd/3 {
		   protocols h1
	   }
	   log
	   respond "Hello from app 2
   "
   }
   ```
3. Create the file `~/.config/systemd/user/app1.socket` containing
   ```
   [Socket]
   ListenStream=80
   ReusePort=true
   ```
4. Create the file `~/.config/systemd/user/app2.socket` containing
   ```
   [Socket]
   ListenStream=80
   ReusePort=true
   ```
5. Create the file `~/.config/containers/systemd/app1.container` containing
   ```
   [Container]
   Exec=/usr/bin/caddy run --config /etc/caddy/Caddyfile
   Image=docker.io/library/caddy
   Notify=true
   Volume=%h/Caddyfile.app1:/etc/caddy/Caddyfile:Z
   ```
6. Create the file `~/.config/containers/systemd/app2.container` containing
   ```
   [Container]
   Exec=/usr/bin/caddy run --config /etc/caddy/Caddyfile
   Image=docker.io/library/caddy
   Notify=true
   Volume=%h/Caddyfile.app2:/etc/caddy/Caddyfile:Z
   ```
7. Reload the systemd user manager
   ```
   systemctl --user daemon-reload
   ```
8. Start app1.socket
   ```
   systemctl --user start app1.socket
   ```
9. Start app2.socket
   ```
   systemctl --user start app2.socket
   ```
10. Run curl multiple times
    ```
    curl localhost:80
    ```
    The result is non-deterministic. Sometimes app1 handles the TCP connection, sometimes app2.
    Here is an example of what it could look like
    ```
    $ curl localhost:80
    Hello from app 1
    $ curl localhost:80
    Hello from app 1
    $ curl localhost:80
    Hello from app 2
    $ curl localhost:80
    Hello from app 1
    ```

> [!TIP]
> This example can also be written with quadlet template files and an environment variable
> to reduce repetition of information in the files.
> https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html#template-files

1. Create the file `~/Caddyfile` containing
   ```
   {
	   admin off
   }

   http://localhost {
	   bind fd/3 {
		   protocols h1
	   }
	   log
	   respond "Hello from app {env.MY_APP}
   "
   }
   ```
2. Create the file `~/.config/systemd/user/app@.socket` containing
   ```
   [Socket]
   ListenStream=80
   ReusePort=true
   ```
3. Create the file `~/.config/containers/systemd/app@.container` containing
   ```
   [Container]
   Environment=MY_APP=%i
   Exec=/usr/bin/caddy run --config /etc/caddy/Caddyfile
   Image=docker.io/library/caddy
   Notify=true
   Volume=%h/Caddyfile:/etc/caddy/Caddyfile:Z
   ```
4. Reload the system manager configuration
   ```
   systemctl --user daemon-reload
   ```
5. Start the socket for instance 1
   ```
   systemctl --user start app@1.socket
   ```
6. Start the socket for instance 2
   ```
   systemctl --user start app@2.socket
   ```
7. Run curl multiple times
   ```
   curl localhost:80
   ```
   The result is non-deterministic. Sometimes instance 1 handles the TCP connection, sometimes instance 2.
   Here is an example of what it could look like
   ```
   $ curl localhost:80
   Hello from app 1
   $ curl localhost:80
   Hello from app 2
   $ curl localhost:80
   Hello from app 2
   $ curl localhost:80
   Hello from app 1
   ```

</details>

### Alternative 2: Use the same socket unit from multiple services

A systemd socket unit can be used by multiple systemd services.
The system manager systemd creates one socket() and all the services inherit the same
fd. Conceptually, this is similar to multiple threads in a process sharing the same socket.
However, here there are multiple processes that use the same socket.

The systemd directive [`Sockets=`](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html#Sockets=)
is used to specify the sockets that a service uses.

_~/.config/systemd/user/app.socket_
```
[Socket]
ListenStream=80
Service=app1.service
```

_~/.config/containers/systemd/app1.container_
```
[Service]
Sockets=app.socket
[Container]
Image=image1
```

_~/.config/containers/systemd/app2.container_
```
[Service]
Sockets=app.socket
[Container]
Image=image2
```

A socket unit such as _app.socket_ can only activate one service.
Port 80 requires `ip_unprivileged_port_start` to be 80 or lower,
see [Configure `ip_unprivileged_port_start`](#configure-ip_unprivileged_port_start).
For details, see [`Service=`](https://www.freedesktop.org/software/systemd/man/latest/systemd.socket.html#Service=).
Start the services after starting the socket.

```
systemctl --user start app.socket
systemctl --user start app1.service
systemctl --user start app2.service
```

# Outbound TCP/UDP connections

## Outbound TCP/UDP connections to the internet

An example of an outbound TCP/UDP connection to the internet
is when a container downloads a file from a
web server on the internet.

The `Network=` setting in container units (which translates into the `podman run` option `--network`)
determines whether a container can connect to the internet.

If a container unit does not have any `Network=` line under the `[Container]` section,
then the container can connect to the internet (because `pasta` is the default value).

If a container unit has one `Network=` line under the `[Container]` section, see this table:

| value for `Network=`    | can connect to the internet | comment |
| --                      |                --           | --      |
| `none`                  |                             |         |
| `pasta`                 | :heavy_check_mark:          | `pasta` is the default value |
| `host`                  | :heavy_check_mark:          |         |
| network name for a custom network with `Internal=true` | | Instead of the network name, the filename of the network unit can also be specified |
| network name for a custom network with `Internal=false` | :heavy_check_mark: | Instead of the network name, the filename of the network unit can also be specified |

If a container unit has multiple `Network=` lines under the `[Container]` section,
then the container can connect to the internet if at least one of the specified network names
is for a custom network with `Internal=false`.

Network performance for outbound TCP/UDP connections to the internet:

| value for `Network=` | native performance |
|-|-|
| `pasta` | |
| `slirp4netns` | |
| network name for a custom network | |
| `host` | :heavy_check_mark: |

__Side note:__ Connected sockets inherited from the host also have native performance. 

### Podman can inherit a connected socket

> [!NOTE]
> Inheriting connected sockets is a niche feature. Few people will need it.

The command `podman run` without the `--remote` option starts a container with fork/exec.
As file descriptors are inherited by child processes, the parent process (in this case the process that is executing `podman run`)
can create a network socket and connect it before executing the child process (that is `podman run`).

Podman closes the inherited socket, unless either

* the `podman run` option [`--preserve-fds=1`](https://docs.podman.io/en/latest/markdown/podman-run.1.html#preserve-fds-n) is set
* the environment variable `LISTEN_FDS=1` is set

See the following two examples.

#### example: connect to the internet in Bash before starting Podman

Create and connect a TCP socket in Bash. Use the `podman run` option
[`--preserve-fds`](https://docs.podman.io/en/latest/markdown/podman-run.1.html#preserve-fds-n)
to let the container inherit the connected socket.

<details>
  <summary>Show example</summary>

This example shows how to download the URL http://podman.io with Bash and Podman. Use `--network=host`
and `--preserve-fds=1`.
Bash creates the TCP socket and connects to podman.io:80 before executing __podman run__.

1. Create file _test.bash_ containing
   ```
   #!/bin/bash
   
   exec 3<>/dev/tcp/podman.io/80
   
   podman run \
     --rm \
     --network=host \
     --preserve-fds=1 \
     docker.io/library/alpine \
       /bin/sh -c 'echo -en "GET / HTTP/1.1\r\n" >&3
                   echo -en "Host: podman.io\r\n" >&3
                   echo -en "Content-Length: 0\r\n" >&3
                   echo -en "Connection: close\r\n\r\n" >&3
                   cat <&3'
   ```
2. Run the script and show the first 5 lines of the output
   ```
   bash test.bash | head -5
   ```
   The following output is printed
   ```
   HTTP/1.1 200 OK
   Connection: close
   Content-Length: 26526
   Server: GitHub.com
   Content-Type: text/html; charset=utf-8
   ```
   __result__: The web server successfully replied to the HTTP request.

Thanks to the fork/exec model of Podman, the socket is first
inherited by podman, then by conmon, then by the OCI runtime and finally by the container,
as shown in the following diagram:


``` mermaid
stateDiagram-v2
    bash --> podman: socket inherited via fork/exec
    state "OCI runtime" as s2
    podman --> conmon: socket inherited via double fork/exec
    conmon --> s2: socket inherited via fork/exec
    s2 --> container: socket inherited via exec
```

</details>

#### example: connect to the internet in quadlet before starting Podman

In `ExecStartPre=` under the `[Service]` section create and connect
the socket and pass the socket to the [systemd file descriptor store](https://systemd.io/FILE_DESCRIPTOR_STORE/)
with [`systemd-notify`](https://www.freedesktop.org/software/systemd/man/latest/systemd-notify.html).
Networking is restricted by adding `Network=none` under
the `[Container]` section and
`RestrictAddressFamilies=AF_UNIX AF_NETLINK` under
the `[Service]` section.

<details>
  <summary>Show example</summary>

Using `RestrictAddressFamilies=` in this example is optional.
Adding `RestrictAddressFamilies=AF_UNIX AF_NETLINK` under
the `[Service]` section restricts networking for podman
so that pulling container images is no longer possible.
`ExecStartPre=` has a value that starts with `+`, which is
one of the systemd special executable prefixes.
For details, see [systemd.service(5)](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html?#Command%20lines).
Because of the `+` prefix, `ExecStartPre=` is not restricted by
the `RestrictAddressFamilies=` setting.

(systemd 261 was used when writing this example. TODO: check if the example works with earlier systemd versions)

1. Pull container image
   ```
   podman pull docker.io/library/alpine
   ```
2. Create directory
   ```
   mkdir -p ~/.config/containers/systemd
   ```
3. Create file _~/.config/containers/systemd/mytest.container_ containing
   ```
   [Service]
   RestrictAddressFamilies=AF_UNIX AF_NETLINK
   ExecStartPre=+sh -c "exec 3<>/dev/tcp/podman.io/80 ; systemd-notify --fd=3 --fdname=foobar"
   FileDescriptorStoreMax=1
   
   # According to https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html#RestrictAddressFamilies=
   # it is recommended to combine RestrictAddressFamilies= with SystemCallArchitectures=native
   SystemCallArchitectures=native
   
   [Container]
   Network=none
   Pull=never
   Image=docker.io/library/alpine
   
   Exec=/bin/sh -c 'echo -en "GET / HTTP/1.1\r\n" >&3 ; echo -en "Host: podman.io\r\n" >&3  ; echo -en "Content-Length: 0\r\n" >&3 ; echo -en "Connection: close\r\n\r\n" >&3 ; cat <&3 ; trap "exit 0" SIGTERM; sleep inf & wait $!'
   ```
   The string `foobar` was arbitrarily chosen.


`RestrictAddressFamilies=` is only supported on some CPU architectures.
For details, see [systemd.exec(5)](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html#RestrictAddressFamilies=).

This example does not need `--preserve-fds` because the socket file descriptor is temporarily stored in the [systemd file descriptor store](https://systemd.io/FILE_DESCRIPTOR_STORE/).
Podman inherits the socket file descriptor in the same way as file descriptors are inherited when using socket activation or `OpenFile=`. Systemd sets the environment variables `LISTEN_FDS` and `LISTEN_FDNAMES` when executing `podman run`.

``` mermaid
stateDiagram-v2
    state "systemd" as systemd
    state "systemd-notify" as systemdnotify
    systemd --> sh: 1. fork/exec
    sh --> systemdnotify: 2. socket inherited via fork/exec
    systemdnotify --> systemd: 3. socket passed via SCM_RIGHTS
    systemd --> podman: 4. socket inherited via fork/exec
    state "OCI runtime" as s2
    podman --> conmon: 5. socket inherited via double fork/exec
    conmon --> s2: 6. socket inherited via fork/exec
    s2 --> container: 7. socket inherited via exec
```

</details>

## Outbound TCP/UDP connections to the host's localhost

An example of an outbound TCP/UDP connection to the host's localhost
is when a container downloads a file from a web server on the host that
listens on 127.0.0.1:80.

| method | outbound TCP/UDP connection to the host's localhost | comment |
|-|-|-|
| pasta |:heavy_check_mark: | enable with one of the pasta options `--map-gw`, `--map-host-loopback` or `--tcp-ns` (`-T`) |
| slirp4netns |:heavy_check_mark: | enable with the slirp4netns option `allow_host_loopback=true` |
| host | :heavy_check_mark: | |

Connecting to the host's localhost is not enabled by default for _pasta_ and _slirp4netns_ for security reasons.
See network mode [`host`](#host) as to why access to the host's localhost may be considered insecure.

Scenario: allow curl in a container to connect to a web server on the host that listens on 127.0.0.1:8080

#### example: connect to host's localhost using slirp4netns

Add the slirp4netns option `allow_host_loopback=true`

```
podman run --rm \
           --network=slirp4netns:allow_host_loopback=true \
           registry.fedoraproject.org/fedora curl 10.0.2.2:8080
```

The IP address `10.0.2.2` is a special address used by slirp4netns.

#### example: connect to host's localhost using the pasta option `--map-gw`

Add `--network=pasta:--map-gw`

If the container process connects to the default gateway, pasta redirects that TCP connection to the host's localhost.

Requirement: `jq` installed on the host

<details>
<summary>Show example</summary>

1. Start a python web server listening on `127.0.0.1:8080` in the host network namespace
   ```
   podman run \
     --rm \
     --network host \
     --name web \
     -d \
     -w /etc/terminfo \
     docker.io/library/python \
       python3 \
       -m http.server 8080 \
       --bind 127.0.0.1
   ```
2. Optional step: show TCP socket being bound to `127.0.0.1:8080`
   ```
   ss -tlnp | grep 8080
   ```
   The following output is printed
   ```
   LISTEN 0      5          127.0.0.1:8080      0.0.0.0:*
   ```
3. Set a shell variable to the default gateway IP address
   ```
   defaultgw=$(ip --json route show default | jq -r '.[0].gateway')
   ```
4. Download from the web server
   ```
   podman run \
     --rm \
     --network=pasta:--map-gw \
     docker.io/library/fedora \
       curl -s -S ${defaultgw}:8080 | head -1
   ```
   The following output is printed
   ```
   <!DOCTYPE HTML>
   ```
5. Show the logs from the web server
   ```
   podman logs web
   ```
   The following output is printed
   ```
   127.0.0.1 - - [03/Jan/2026 14:25:41] "GET / HTTP/1.1" 200 -
   ```

</details>

#### example: connect to host's localhost using the pasta option `--map-gw` and reconfigure default gateway

In the previous example, the default gateway IP address was used.
Alternatively, you could also set the default gateway IP address to `10.0.2.2` by adding
`--network=pasta:--map-gw,--ipv4-only,-a,10.0.2.100,-n,24,-g,10.0.2.2`

If the container process connects to `10.0.2.2`, pasta redirects that TCP connection to the host's localhost.

<details>
<summary>Show example</summary>

1. Start a python web server listening on `127.0.0.1:8080` in the host network namespace
   ```
   podman run \
     --rm \
     --network host \
     --name web \
     -d \
     -w /etc/terminfo \
     docker.io/library/python \
       python3 \
       -m http.server 8080 \
       --bind 127.0.0.1
   ```
2. Optional step: show TCP socket being bound to `127.0.0.1:8080`
   ```
   ss -tlnp | grep 8080
   ```
   The following output is printed
   ```
   LISTEN 0      5          127.0.0.1:8080      0.0.0.0:*
   ```
3. Set shell variable
   ```
   network=pasta
   ```
   (`network` is just a temporary shell variable used in this tutorial)
4. Append option `--map-gw`
   ```
   network=${network}:--map-gw
   ```
   `--map-gw` is not a pasta option (see the note below).
5. Append option [`--ipv4-only`](https://passt.top/builds/latest/web/passt.1.html)
   ```
   network=${network},--ipv4-only
   ```
6. Append option [`--address`](https://passt.top/builds/latest/web/passt.1.html#a) to set the container IP address
   ```
   network=${network},--address,10.0.2.100
   ```
7. Append option [`--netmask`](https://passt.top/builds/latest/web/passt.1.html#n)
   ```
   network=${network},--netmask,24
   ```
8. Append option [`--gateway`](https://passt.top/builds/latest/web/passt.1.html#g)
   ```
   network=${network},--gateway,10.0.2.2
   ```
9. Use the pasta options and run curl to download from the web server
   ```
   podman run \
     --rm \
     --network=${network} \
     docker.io/library/fedora \
       curl \
       -s -S \
       10.0.2.2:8080 | head -1
   ```
   The following output is printed
   ```
   <!DOCTYPE HTML>
   ```
10. Show the logs from the web server
    ```
    podman logs web
    ```
    The following output is printed
    ```
    127.0.0.1 - - [03/Jan/2026 14:35:18] "GET / HTTP/1.1" 200 -
    ```

> [!NOTE]
> Although `--map-gw` is passed to Podman as a pasta option, it is not actually a pasta option.
> Instead, it instructs Podman not to set the pasta option `--no-map-gw`.

```
$ pasta --help | grep -- --no-map-gw
  --no-map-gw		Don't map gateway address to host
$ pasta --help | grep -- --map-gw
$
```

</details>

#### example: connect to host's localhost using the pasta option `--map-host-loopback`

Add the pasta option `--map-host-loopback=11.11.11.11` and connect to _11.11.11.11:8080_.
The IP address _11.11.11.11_ was chosen arbitrarily.

```
podman run -ti --rm --network=pasta:--map-host-loopback=11.11.11.11 docker.io/library/fedora curl -s -4 11.11.11.11:8080
```

For details, see [`--map-host-loopback`](https://passt.top/builds/latest/web/passt.1.html#map-host-loopback)

#### example: connect to host's localhost using the pasta option `--tcp-ns` (`-T`)

For better performance, pasta offers an alternative to using `--map-gw`.
The `-T` (`--tcp-ns`) [option](https://passt.top/builds/latest/web/passt.1.html#T) configures TCP port
forwarding from the container network namespace to the init network namespace.

```
podman run --rm \
           --network=pasta:-T,8081:8080 \
           registry.fedoraproject.org/fedora curl 127.0.0.1:8081
```

(The port number 8080 could have been used instead of 8081)

> [!WARNING]
> The client in the container connects to `127.0.0.1`. The server on the host
> will see the TCP connection as coming from address `127.0.0.1`. This is a security risk if the
> client or server software trusts localhost (`127.0.0.1`) connections in some way.

See also [comment](https://archives.passt.top/passt-user/20251221114722.2a613e94@elisabeth/) about `--tcp-ns` by a pasta developer on the passt-user mailing list.

Quote:

> making connections appear as if they were local is risky (compare CVE-2021-20199), so it's disabled by default

For more information about how to use pasta to connect to a service running on the host, see [GitHub comment](https://github.com/containers/podman/issues/22653#issuecomment-2108922749).

## Outbound TCP/UDP connections to the host's main network interface (e.g eth0)

An example of an outbound TCP/UDP connection to the host's main network interface
is when a container downloads a file from a web server that
listens on the host's main network interface.

| method | outbound TCP/UDP connection to the host's main network interface | comment |
|-|-|-|
| pasta | :heavy_check_mark: | Connect to _host.containers.internal_ or _host.docker.internal_ or a hostname set with `--add-host=example.com:host-gateway`. Requires Podman 5.3.0 or later. For earlier Podman versions, try to set pasta option `--map-guest-addr` (see [Documentation relevant to older Podman versions](#documentation-relevant-to-older-podman-versions)) |
| slirp4netns | :heavy_check_mark: | |
| host | :heavy_check_mark: | |

To try this out, first start a web server that listens on the IP address of the host's main network interface.

<details>
  <summary>Start a web server that listens on host's main network interface: Click me</summary>

Check the IP address of the host

1. To show the IP address of the host's main network interface, run the command
   ```
   hostname -I
   ```
   The following output is printed
   ```
   192.168.10.108 192.168.122.1 192.168.39.1 fd25:c7f8:948a:0:912d:3900:d5c4:45ad
   ```
   The addresses are not listed in a guaranteed order. In this example, the IP address of the host's main network interface is 192.168.10.108.

   To see which address Linux uses for outgoing traffic, run `ip -4 route get 192.0.2.1`
   and look at the value after `src`.

Start the web server

__Alternative 1__

Requirement: Python3 installed on the host

1. `sudo useradd user1`
2. `sudo machinectl shell --uid=user1`
3. `mkdir ~/emptydir`
4. `cd ~/emptydir`
5. Run the command
   ```
   python3 -m http.server 8080 --bind 192.168.10.108
   ```
   Note that the previously detected IP address of the host's main network interface is passed as the value of the __--bind__ option.

__Alternative 2__

Run a socket-activated nginx container with rootless podman.

Requirement: Podman installed on the host

1. `sudo useradd user1`
2. `sudo machinectl shell --uid=user1`
3. `mkdir -p ~/.config/systemd/user`
4. `mkdir -p ~/.config/containers/systemd`
5. Create the file _~/.config/systemd/user/nginx.socket_ containing
   ```
   [Unit]
   Description=Example
   
   [Socket]
   ListenStream=192.168.10.108:8080
   
   [Install]
   WantedBy=sockets.target
   ```
   Note that `192.168.10.108` is the previously detected IP address of the host's main network interface.
   It is used in the value for the directive `ListenStream`.
6. Create the file _~/.config/containers/systemd/nginx.container_ containing
   ```
   [Unit]
   Requires=nginx.socket
   After=nginx.socket
   
   [Container]
   Image=ghcr.io/nginx/nginx-unprivileged
   Environment=NGINX=3;
   Network=none
   Volume=%h/nginx_conf_d:/etc/nginx/conf.d:Z
   [Install]
   WantedBy=default.target
   ```
7. Create a directory that will be bind-mounted to _/etc/nginx/conf.d_ in the container
   ```
   $ mkdir $HOME/nginx_conf_d
   ```
8. Create the file _$HOME/nginx_conf_d/default.conf_ containing
   ```
   server {
       listen 192.168.10.108:8080;
       server_name example.com;
       location / {
	   root   /usr/share/nginx/html;
	   index  index.html index.htm;
       }
       error_page   500 502 503 504  /50x.html;
       location = /50x.html {
	   root   /usr/share/nginx/html;
       }
   }
   ```
   The file contents were created with the command
   ```
   podman run --rm ghcr.io/nginx/nginx-unprivileged /bin/bash -c 'cat /etc/nginx/conf.d/default.conf | grep -v \# | sed "s/listen\s\+8080;/listen 192.168.10.108:8080;/g" | sed "s/  localhost/ example.com/g" | sed /^[[:space:]]*$/d' > ~/nginx_conf_d/default.conf
   ```
   Note that `192.168.10.108` is the previously detected IP address of the host's main network interface.
   The IP address is used in the value for the nginx configuration directive `listen`.
9. Reload the systemd user manager
   ```
   systemctl --user daemon-reload
   ```
10. Enable linger for the current user (_user1_)
    ```
    loginctl enable-linger
    ```
11. Pull the container image
    ```
    podman pull ghcr.io/nginx/nginx-unprivileged
    ```
12. Start the socket
    ```
    systemctl --user start nginx.socket
    ```
13. `exit`

</details>

#### example: connect to host's main network interface using slirp4netns

This example shows that `--network slirp4netns` allows a container to connect to a port on the host's main network interface.

<details>
  <summary>Show example</summary>

Run curl to access the web server

1. `sudo useradd user2`
2. `sudo machinectl shell --uid=user2`
3. `podman pull docker.io/library/fedora`
4. Run the command
   ```
   podman run --rm --network slirp4netns docker.io/library/fedora curl -s -4 192.168.10.108:8080 | head -4
   ```
   The following output is printed
   ```
   <!DOCTYPE html>
   <html>
   <head>
   <title>Welcome to nginx!</title>
   ```
   Note that `192.168.10.108` is the previously detected IP address of the host's main network interface.
5. `exit`
6. `sudo machinectl shell --uid=user1`
7. Check the nginx logs
   ```
   journalctl --user -q -xeu nginx.service | tail -1
   ```
   The following output is printed
   ```
   Aug 19 18:22:00 fcos systemd-nginx[16328]: 192.168.10.108 - - [19/Aug/2024:18:22:00 +0000] "GET / HTTP/1.1" 200 615 "-" "curl/8.6.0" "-"
   ```
  _192.168.10.108_ is the IP address of the host's main network interface.

</details>

#### example: connect to host's main network interface using pasta and `--add-host=example.com:host-gateway`

This example shows that pasta allows a container to connect to a port on the host's main network interface
by connecting to a custom hostname that is set with `--add-host=example.com:host-gateway`.
The example requires Podman 5.3.0 or later.

<details>
  <summary>Show example</summary>

To connect to  _example.com_, add `--add-host=example.com:host-gateway`

```
$ podman run --rm --add-host=example.com:host-gateway fedora curl -4 -s example.com:8080 | head -4
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
```

The web page was downloaded from an nginx server that listens on the host's main network interface.

Using a custom network works too.

```
$ podman network create --opt=isolate=strict mynet
$ podman run --rm --network mynet --add-host=example.com:host-gateway fedora curl -4 -s example.com:8080 | head -4
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
```

When running systemd services, add `AddHost=example.com:host-gateway` under the `[Container]` section
in the container quadlet file.
For details, see [`AddHost=`](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html#addhost) documentation.

</details>

#### example: connect to host's main network interface using pasta and `host.containers.internal`

Instead of setting a hostname with `--add-host=example.com:host-gateway` you could also connect to
`host.containers.internal` or `host.docker.internal`. Podman adds those hostnames by default to
`/etc/hosts` in the container. The example requires Podman 5.3.0 or later.

<details>
  <summary>Show example</summary>

```
$ podman run --rm fedora cat /etc/hosts | grep host.containers.internal
169.254.1.2	host.containers.internal host.docker.internal
```

```
$ podman run --rm --add-host=example.com:host-gateway fedora cat /etc/hosts | grep -E 'example.com|host.containers.internal'
169.254.1.2	example.com
169.254.1.2	host.containers.internal host.docker.internal
```

</details>

#### example: connect to host's main network interface using pasta, docker compose and `extra_hosts:`

Add

```
    extra_hosts:
      - "myhost.example.com=host-gateway"
```

in the [Compose](https://docs.docker.com/reference/compose-file/) file. It is equivalent to providing `--add-host=myhost.example.com:host-gateway`
when using `podman run` directly. Podman 5.3.0 or later is required.

For details, see [`extra_hosts`](https://github.com/docker/docs/blob/main/content/reference/compose-file/services.md#extra_hosts)
Compose directive and [podman compose](https://docs.podman.io/en/latest/markdown/podman-compose.1.html)
man page.

> [!TIP]
> Use quadlet files instead of Compose files. Quadlets provide better systemd integration.
> For example, socket activation is supported when using quadlets but not when using Docker Compose.
> Use [podlet](https://github.com/containers/podlet) to convert a Compose file to quadlet files.

## Connecting to Unix socket on the host

| method | description |
|-|-|
| systemd directive `OpenFile=` | The executed command in the container inherits a file descriptor to an already opened file. |
| bind-mount (`--volume ./dir:/dir:Z`) | Standard way |

The systemd directive [`OpenFile=`](https://www.freedesktop.org/software/systemd/man/systemd.service.html#OpenFile=) was introduced in __systemd 253__ (released February 2023).

See also
https://github.com/eriksjolund/podman-OpenFile

# Description of the different methods

## Socket activation (systemd user service)

This method can only be used with container images whose software supports socket activation.

Socket activation of a systemd user service is set up by creating two files

* _~/.config/systemd/user/example.socket_

and either a Quadlet file

* _~/.config/containers/systemd/example.container_

or a service unit

* _~/.config/systemd/user/example.service_

See [Socket activation](https://github.com/containers/podman/blob/main/docs/tutorials/socket_activation.md#example-socket-activated-echo-server-container-in-a-systemd-service)

### Add socket activation support by preloading libsdsock with LD_PRELOAD

Status: experimental

If the executable in the container does not support _socket activation_, you might be able to add support
by preloading the library [__libsdsock__](https://github.com/ryancdotorg/libsdsock). The executable must be dynamically linked.

The container unit needs to set the environment variables `LD_PRELOAD` and `LIBSDSOCK_MAP`

```
Environment=LD_PRELOAD=/usr/local/lib/libsdsock.so
Environment=LIBSDSOCK_MAP=tcp://0.0.0.0:8080=myweb.socket
```
The container needs to have the systemd libraries (RPM package: systemd-libs) and the file /usr/local/lib/libsdsock.so installed.

See [example: pasta + custom network + socket activation + libsdsock - source address preserved](#example-pasta--custom-network--socket-activation--libsdsock---source-address-preserved)

## Socket activation (systemd system service with `User=`)

A systemd system service with `User=`, combined with socket activation, makes it possible for rootless Podman to use privileged ports.

For details on how to use socket-activated nginx, see for instance
Example 3, Example 4, Example 5, Example 6 in the repo https://github.com/eriksjolund/podman-nginx-socket-activation

:warning: How well this solution works is currently unknown. What are the pros and cons? Will it work for other software than nginx? More testing is needed.

There is a [Podman feature request](https://github.com/containers/podman/discussions/20573)
for adding Podman support for `User=` in systemd system services.
The feature request was moved into a GitHub discussion.


The GitHub PR [26552](https://github.com/containers/podman/pull/26552) introduced a warning that
is logged if `podman-system-generator` encounters `User=`, `Group=` or `DynamicUser=`
under the `[Service]` section.

For example
```
Warning: using key User in the Service group is not supported - use at your own risk
```

## Pasta

Pasta is enabled by default if no `--network` option is provided to `podman run`.
Pasta is generally the better choice because it is often faster and has more features than slirp4netns.

On RPM-based systems the executable pasta is in the _passt_ RPM package.

Show the RPM package for the executable `/usr/bin/pasta`
```
$ rpm -qf --queryformat "%{NAME}\n" /usr/bin/pasta
passt
```
The RPM package _passt-selinux_ contains the SELinux configuration for pasta.

To install pasta on Fedora run

```
$ sudo dnf install -y passt passt-selinux
```

See the [`--network`](https://docs.podman.io/en/latest/markdown/podman-run.1.html#network-mode-net) option.
See also the pasta web page https://passt.top/


### Show the default rootlessNetworkCmd

Pasta has been the default rootlessNetworkCmd since Podman 5.0.0 (released March 2024).

To show the rootlessNetworkCmd that is configured to be used by default, run

```
podman info -f '{{.Host.RootlessNetworkCmd}}'
```

If __jq__ is installed, you can also run

```
podman info -f json | jq -r .host.rootlessNetworkCmd
```

If __podman info__ does not support the field `RootlessNetworkCmd`,
run

```
podman run -d --rm -p 12345 docker.io/library/alpine sleep 300
```
and check whether the helper process is `pasta` or `slirp4netns`.

For details:

<details>
  <summary>Show example</summary>

1. Set the shell variable `user` to a username that is not in use.
   ```
   user=mytestuser
   ```
1. Create the new user
   ```
   sudo useradd $user
   ```
1. Open a shell for the new user
   ```
   sudo machinectl shell --uid $user
   ```
1. Verify that no pasta processes are running as the new user.
   ```
   pgrep -u $USER pasta -l
   ```
   The command should not list any processes.
1. Verify that no slirp4netns processes are running as the new user.
   ```
   pgrep -u $USER slirp4netns -l
   ```
   The command should not list any processes.
1. Run container
   ```
   podman run -d --rm -p 12345 docker.io/library/alpine sleep 300
   ```
   (12345 is an arbitrary port number)
1. Check if there are any pasta processes running as the new user.
   ```
   pgrep -u $USER pasta -l
   ```
   If the command lists any processes, pasta is the default.
1. Check if there are any slirp4netns processes running as the new user.
   ```
   pgrep -u $USER slirp4netns -l
   ```
   If the command lists any processes, slirp4netns is the default.
1. Exit the shell
   ```
   exit
   ```
1. Optional step: Delete the newly created user

</details>

### Publish container ports with pasta

#### example:  use `podman run` option `-p`

The __podman run__ option [`-p`](https://docs.podman.io/en/latest/markdown/podman-run.1.html#publish-p-ip-hostport-containerport-protocol) (`--publish`) publishes
a container's port, or a range of ports, to the host.

This example shows that if __podman run__ is given `-p 8080:80`, podman starts _pasta_ with the argument  `-t 8080-8080:80-80` (which is equivalent to `-t 8080:80`)

<details>
  <summary>Show example</summary>

1. Run an nginx container and publish container port 80 to host port 8080
   ```
   podman run -p 8080:80 \
              -d \
              --rm \
              --name test \
              docker.io/library/nginx
   ```
2. Fetch a web page with curl
   ```
   curl -s http://localhost:8080 | head -4
   ```
   The following output is printed
   ```
   <!DOCTYPE html>
   <html>
   <head>
   <title>Welcome to nginx!</title>
   ```
3. Check command-line arguments of the pasta process
   ```
   pgrep -l -a pasta
   ```
   The following output is printed
   ```
   851253 /usr/bin/pasta --config-net -t 8080-8080:80-80 --dns-forward 169.254.0.1 -u none -T none -U none --no-map-gw --quiet --netns /run/user/1004/netns/netns-830a424a-0592-361f-556b-7bef910405cf
   ```
   __result__: pasta was started with the option `-t 8080-8080:80-80` which is equivalent to `-t 8080:80`
4. Remove container
   ```
   podman container rm -t0 -f test
   ```

</details>

#### example: use pasta option `-t` to publish a port

Although ports are usually published by providing the __podman run__ option  [`-p`](https://docs.podman.io/en/latest/markdown/podman-run.1.html#publish-p-ip-hostport-containerport-protocol) (`--publish`) , this example shows that passing `--network pasta:-t,8080:80` is roughly equivalent to passing `-p 8080:80`

<details>
  <summary>Show example</summary>

1. Run an nginx container and publish container port 80 to host port 8080
   ```
   podman run --network pasta:-t,8080:80 \
              --rm \
              -d \
              --name test \
              docker.io/library/nginx
   ```
2. Fetch a web page with curl
   ```
   curl -s http://localhost:8080 | head -4
   ```
   The following output is printed
   ```
   <!DOCTYPE html>
   <html>
   <head>
   <title>Welcome to nginx!</title>
   ```
3. Check command-line arguments of the pasta process
   ```
   pgrep -l -a pasta
   ```
   The following output is printed
   ```
   851253 /usr/bin/pasta --config-net -t 8080-8080:80-80 --dns-forward 169.254.0.1 -u none -T none -U none --no-map-gw --quiet --netns /run/user/1004/netns/netns-830a424a-0592-361f-556b-7bef910405cf
   ```
   __result__: pasta was started with the option `-t 8080-8080:80-80` which is equivalent to `-t 8080:80`
4. Remove container
   ```
   podman container rm -t0 -f test
   ```

</details>

For details, see `-t` (`--tcp-ports`) [option](https://passt.top/builds/latest/web/passt.1.html#t~2)

#### example: use pasta option `-t auto` to let pasta detect listening sockets

Let pasta check once a second for new listening TCP sockets in the container and automatically publish them.
Use `--network=pasta:-t,auto` (for UDP sockets, use `-u,auto`)

<details>
  <summary>Show example</summary>

1. Create directory _dir_

1. Create the file _dir/Containerfile_ containing
   ```
   FROM docker.io/library/fedora
   RUN dnf -y install iproute nmap-ncat
   ```
1. Build the container image
   ```
   podman build -t ncat dir/
   ```
1. Run `nc -l 1234` in the container (but first wait 60 seconds)
   ```
   podman run --network=pasta:-t,auto \
              --rm \
              -d \
              --name test \
              localhost/ncat bash -c "sleep 60 && nc -l 1234 && sleep inf"
   ```
   The container starts listening on port 1234 after 60 seconds. The delay
   shows that pasta detects listening sockets that are created while
   the container is running.
1. Check if the listening TCP port 1234 has been published on the host
   ```
   $ ss -tlnp "sport = 1234"
   State                   Recv-Q                  Send-Q                                   Local Address:Port                                    Peer Address:Port                  Process
   ```
   __result:__ No
1. Wait 60 seconds and check again if the listening TCP port 1234 has been published on the host
   ```
   $ ss -tlnp "sport = 1234"
   State                   Recv-Q                  Send-Q                                   Local Address:Port                                    Peer Address:Port                  Process
   LISTEN                  0                       128                                            0.0.0.0:1234                                         0.0.0.0:*                      users:(("pasta",pid=2644,fd=146))
   ```
   __result:__ Yes. After 60 seconds `nc` in the container started listening on TCP port 1234. Pasta detected this and published TCP port 1234 on the host.
1. Remove container
   ```
   podman container rm -t0 -f test
   ```

</details>

For details, see `-t` (`--tcp-ports`) [option](https://passt.top/builds/latest/web/passt.1.html#t~2)

__Side note__: Pasta does not publish TCP ports below [ip_unprivileged_port_start](https://github.com/eriksjolund/podman-networking-docs#configure-ip_unprivileged_port_start).

### Number of Pasta processes

It can be useful to know the number of pasta processes, because a _containers.conf_ configuration such as this:

```
[network]
pasta_options = ["--log-file", "/home/test/pasta.log",
                 "--pcap", "/home/test/pasta.pcap",
                 "--trace"]
```
will not work as expected if there is more than one pasta process running.
For details, see [section _Enable debug logging from Pasta_](#enable-debug-logging-from-pasta).

If any running container or pod is connected to a custom network,
then a single pasta process handles all containers
and pods that are connected to custom networks.

For each running pod infra container that is not connected to any custom network,
there is one pasta process.
A pod infra container is started either explicitly with `podman pod start ...` or
automatically when a container in the pod is started.
The pod infra container is not stopped automatically when all containers
in the pod have been stopped.

For each container that is not in a pod and not connected to any custom network,
there is one pasta process.

Containers using `--network=none` and `--network=host` do not use pasta.

This section gives a good estimate of how many pasta processes are used, but
it's not 100% accurate. It does not take into account containers
that use less common `--network` settings such as
`private`, `slirp4netns`, `ns:path` and  `container:id`.

### Updating the Pasta version

#### Install a newer Pasta version from source code

To try out the latest version of Pasta,
build Pasta from the source code.

<details>
  <summary>To build pasta on the host</summary>

Build and install pasta with the following commands

```
git clone git://passt.top/passt
cd passt
make
mkdir -p ~/installdir/bin
cp pasta ~/installdir/bin
```

and add the text

```
[engine]
helper_binaries_dir=["/home/test/installdir/bin", "/usr/libexec/podman"]
```

to the file _~/.config/containers/containers.conf_

</details>

If your system does not have a C compiler installed, you could build pasta inside a container.

<details>
  <summary>To build pasta with a gcc container</summary>

Some Linux systems such as Fedora CoreOS do not have a C compiler installed by default.
Instead of installing a C compiler on your system, you could also build pasta in a container.

Build and install with the following commands

1. Create directory
   ```
   mkdir ~/ctr
   ```
2. Create file _~/ctr/Containerfile_ containing
   ```
   FROM docker.io/library/fedora
   RUN dnf install -y gcc make
   ```
3. Build container
   ```
   podman build -t gcc ~/ctr
   ```
4. Create install directory
   ```
   mkdir ~/installdir
   ```
5. Download the Pasta source code
   ```
   git clone git://passt.top/passt
   ```
6. Build the pasta executable
   ```
   podman run --rm \
       -v ./passt:/src:Z \
       -v ~/installdir:/usr/local:Z \
       -w /src \
       localhost/gcc make install
   ```
7. Add the text
   ```
   [engine]
   helper_binaries_dir=["/home/test/installdir/bin", "/usr/libexec/podman"]
   ```
   to the file _~/.config/containers/containers.conf_
8. Optional step: Show the pasta executable podman uses
   ```
   podman info --format '{{.Host.Pasta.Executable}}'
   ```
   The following output is printed
   ```
   /home/test/installdir/bin/pasta
   ```

</details>

#### Show pasta executable path

Alternative 1: use a Go template

```
podman info --format '{{.Host.Pasta.Executable}}'
```
The following output is printed
```
/usr/bin/pasta
```

Alternative 2: use JSON and jq

```
podman info --format json | jq -r .host.pasta.executable
```
The following output is printed
```
/usr/bin/pasta
```

#### Configure pasta executable path

The configuration setting `helper_binaries_dir` in the file _~/.config/containers/containers.conf_
contains a list of directories that Podman searches when looking up the path to
the pasta executable.

For example
```
[engine]
helper_binaries_dir=["/home/test/installdir/bin", "/usr/libexec/podman"]
```

<details>
  <summary>To configure Podman to use $HOME/installdir/bin/pasta</summary>

1. Check which pasta executable Podman uses. Run
   ```
   podman info --format '{{.Host.Pasta.Executable}}'
   ```
   The following output is printed
   ```
   /usr/bin/pasta
   ```
2. Check if _~/.config/containers/containers.conf_ exists
   ```
   ls ~/.config/containers/containers.conf
   ```
   The following output is printed
   ```
   ls: cannot access '/home/test/.config/containers/containers.conf': No such file or directory
   ```
3. Create file _~/.config/containers/containers.conf_ containing
   ```
   [engine]
   helper_binaries_dir=["/home/test/installdir/bin", "/usr/libexec/podman"]
   ```
4. Check which pasta executable Podman uses. Run
   ```
   podman info --format '{{.Host.Pasta.Executable}}'
   ```
   The following output is printed
   ```
   /home/test/installdir/bin/pasta
   ```
</details>

### Pasta documentation links

GitHub comments:

* [GitHub issue](https://github.com/containers/podman/issues/23883) mentions that the performance of pasta can be improved by adding the option `-o mtu=65520`  to the __podman network create__ command.

* [GitHub comment](https://github.com/containers/podman/discussions/22943#discussioncomment-9795883) with a diagram of how pasta sets up custom networks.
  The diagram shows an example similar to this
  ```
  podman network create --opt=isolate=strict mynet1
  podman network create --opt=isolate=strict mynet2
  podman run --network mynet1 --name container1 ...
  podman run --network mynet1 --network mynet2 --name container2 ...
  podman run --network mynet2 --name container4 ...
  ```
* [GitHub comment](https://github.com/containers/podman/issues/19213#issuecomment-1979948655) Comparing the design of pasta and slirp4netns regarding the use of NAT

Talks:


* June 2024 [_Podman networking deep dive - DevConf.CZ_](https://pretalx.com/devconf-cz-2024/talk/BVM77L/) video: [youtube](https://youtu.be/MCY6APZ4x3A?si=Pp64Vcpa8l3qmfm-&t=1180), slides: [pdf](https://pretalx.com/media/devconf-cz-2024/submissions/BVM77L/resources/Devconf.cz_podman_networking_rQ3aMf1.pdf) from conference _DevConf.cz_ in Brno, Czech Republic.
* April 2024 [_Rootless networking: From possible to practical_](https://2024.everythingopen.au/schedule/presentation/37/) video: [youtube](https://www.youtube.com/watch?v=Mj_oiVscayA) from conference _Everything Open 2024_ in Gladstone, Australia.
* June 2023 [_Root is less: container networks get in shape with pasta - DevConf.CZ_](https://devconfcz2023.sched.com/event/1MYld/root-is-less-container-networks-get-in-shape-with-pasta) video: [youtube](https://www.youtube.com/watch?v=tlxDmUPc4WY), slides: [pdf](https://static.sched.com/hosted_files/devconfcz2023/b5/pasta_devconf.pdf) from conference _DevConf.cz_ in Brno, Czech Republic.
* March 2023 [_passt & pasta: Modern unprivileged networking for containers and VMs_](https://2023.everythingopen.au/schedule/presentation/4/) video: [youtube](https://www.youtube.com/watch?v=QMUEtEt1i3I) from conference _Everything Open 2023_ in Melbourne, Australia.

## Slirp4netns

> [!NOTE]
> Support for Slirp4netns was removed in Podman 6.0

__Solution:__ Use Pasta instead.

Slirp4netns is similar to Pasta but is slower and has less functionality.
Slirp4netns was the default rootlessNetworkCmd before Podman 5.0.0 (released March 2024).

The two port forwarding modes allowed with slirp4netns are described in 
https://news.ycombinator.com/item?id=33255771

See the [`--network`](https://docs.podman.io/en/latest/markdown/podman-run.1.html#network-mode-net) option.

## Host

:warning: Using `--network=host` may be considered insecure because it gives the container access to

* abstract Unix sockets on the host system
* TCP/UDP sockets bound to localhost on the host system

SELinux does not allow containers to access abstract Unix sockets on the host.
To allow access for such containers, pass `--security-opt label=disable --network=host`

For details, see [podman run man page](https://docs.podman.io/en/latest/markdown/podman-run.1.html#network-mode-net)

See also the article [_[CVE-2020–15257] Don’t use --net=host . Don’t use spec.hostNetwork_](https://medium.com/nttlabs/dont-use-host-network-namespace-f548aeeef575)

# Network backends

Check which network backend is in use

```
$ podman info --format {{.Host.NetworkBackend}}
netavark
```

## CNI

The network backend CNI ([Container Network Interface](https://www.cni.dev/)) was removed in Podman 5.0.0.
The reasons for replacing CNI with Netavark are described in the article
[_Podman 4.0's new network stack: What you need to know_](https://www.redhat.com/sysadmin/podman-new-network-stack).

## Netavark

_Netavark_ is the default network backend.

**Example** Create a network and run an nginx container

Create the network _mynet_

```
$ podman network create --opt=isolate=strict mynet
```

Start the container __docker.io/library/nginx__ and let it be connected to the network _mynet_

```
$ podman run -d -q --network mynet docker.io/library/nginx
19f812cfbb43c022529b84bb9914cda2b16e55ef09c0bc8e937afddfc803f812
```

Check the IP address

```
$ podman container inspect -l --format "{{(index .NetworkSettings.Networks \"mynet\").IPAddress}}"
10.89.0.2
```

Try to fetch a web page from nginx

```
$ curl --max-time 3 10.89.0.2
curl: (28) Connection timed out after 3000 milliseconds
```
__result:__ curl was not able to connect to the web server

Join the rootless network namespace used for netavark networking before running the curl command

```
$ podman unshare --rootless-netns curl --max-time 3 10.89.0.2 | head -4
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
```
__result:__ curl fetched the web page.

# Quadlets

## Introduction

To create systemd services that run podman, write quadlet files.

For an introduction to quadlets, see
https://github.com/eriksjolund/podman-quadlet-docs
(work in progress)

## quadlet directives

For a complete list of quadlet directives, see the man page
[podman-systemd.unit](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html)

## `Network=`

The directive [`Network=`](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html#network) can be specified under the `[Container]` section in a quadlet container unit (file path suffix _.container_)

`Network=` can only be specified once when using `Network=none`, `Network=pasta:...` or `Network=slirp4netns:....`

`Network=` can be listed multiple times when specifying custom networks.

### `Network=none`

Recommendation:

Use `Network=none` if you have a container that does not use the network.
Socket-activated sockets are not affected by `Network=none`.

A socket-activated web server still works if the web server
only needs to communicate over the sockets it inherited
from socket activation.

By default, rootless quadlet container units
depend on the unit _podman-user-wait-network-online.service_.

This dependency is not needed when using `Network=none`.
Add

```
[Quadlet]
DefaultDependencies=false
```

to the container unit file to avoid the unnecessary dependency on
_podman-user-wait-network-online.service_

For more information about _podman-user-wait-network-online.service_,
see the troubleshooting tip
[_systemd user service generated from quadlet fails after reboot. Error message External interface not usable_](#systemd-user-service-generated-from-quadlet-fails-after-reboot-error-message-external-interface-not-usable)

### `Network=pasta`

`Network=pasta` is the default value when using rootless Podman.

Pasta options such as `--map-host-loopback=11.11.11.11` can be specified:

```
Network=pasta:--map-host-loopback=11.11.11.11
```

### Connect to a custom network with `Network=mynet.network`

A custom network can be set by using the custom network name
or the filename of the network unit.

```
Network=mynet1.network
Network=mynet2.network
Network=mynet3.network
```

| alternative syntax | description | extra dependencies added |
| --  | --  | --  |
| Network=mynet | _mynet_ is the network name | |
| Network=mynet.network | _mynet.network_ is the quadlet filename | :heavy_check_mark: |

Recommendation: Use the `Network=mynet.network` syntax. Dependencies are then added automatically:

```
Requires=mynet-network.service
After=mynet-network.service
```

## `NetworkName=`

The directive [`NetworkName=`](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html#networkname) can be specified under the `[Network]` section in a quadlet network unit (file path suffix _.network_)

Sets the name of the custom network.

The default network name given by Podman is `systemd-$filename`

## `Pod=`

The directive [`Pod=`](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html#pod) can be specified under the `[Container]` section in a quadlet container unit (file path suffix _.container_)

All containers in a pod need to have the same UID/GID mapping.

It is often possible to use a custom network instead of `Pod=`.
This allows the containers to have different UID/GID mapping.

#### example: convert software architecture from pod to custom network

<details>
  <summary>Show example</summary>

TODO: work-in-progress

Currently a sketch:

Replace the following files

`$HOME/.config/containers/systemd/mypod.pod`
```
[Pod]
```

`$HOME/.config/containers/systemd/webserver.container`
```
[Container]
Pod=mypod.pod
Image=
```

`$HOME/.config/containers/systemd/curl.container`
```
[Container]
Pod=mypod.pod
Image=
```

with


`$HOME/.config/containers/systemd/mynet.network`
```
[Network]
Options=isolate=strict
NetworkName=mynet
```

`$HOME/.config/containers/systemd/webserver.container`
```
[Container]
Network=mynet.network
Image=
```

`$HOME/.config/containers/systemd/curl.container`
```
[Container]
Network=mynet.network
Image=
```

</details>

## `PublishPort=`

The directive [`PublishPort=`](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html#publishport) can be specified under the `[Container]` section in a quadlet container unit (file path suffix _.container_)

The directive [`PublishPort=`](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html#publishport) can also be specified under the `[Pod]` section in a quadlet pod unit (file path suffix _.pod_)

The directive `PublishPort=` is used for publishing a port on the host. The directive `PublishPort=` can be used together with `Network=pasta`, `Network=slirp4netns` or `Network=mynet.network` (custom network).

Avoid `PublishPort=` if the container supports socket activation. Use socket activation instead, because it has better performance and more features.

If a container does not run in a pod, specify `PublishPort=` under the `[Container]` section.

If a container runs in a pod, specify `PublishPort=` under the `[Pod]` section.

Do not specify `PublishPort=` when using `Network=host`. The directive is then discarded and a warning is printed:
```
$ podman run --rm -p 8080:8080 --network=host docker.io/traefik/whoami -port 8080
Port mappings have been discarded because "host" network namespace mode does not support them
2025/11/23 20:31:49 Starting up on port 8080
```

Containers on a custom network can access each other without `PublishPort=`.

You can avoid using `PublishPort=` if you can use the following software architecture instead:

* a socket-activated HTTP reverse proxy that is connected to a custom network
* backend containers that are connected to the same custom network

See also [HTTP reverse proxy](#http-reverse-proxy)

`PublishPort=` fails if any of the port numbers are too low.

PublishPort=_hostport_:_containerport_

_hostport_ needs to be greater than or equal to the value `ip_unprivileged_port_start` on the host,
otherwise pasta (or slirp4netns) fails to bind to _hostport_.

```
$ cat /proc/sys/net/ipv4/ip_unprivileged_port_start
1024
```

If the container user is _root_ (`User=0:0`), _containerport_ can be any port number.

If the container user is an unprivileged user (for example `User=1000:1000`), _containerport_
must be greater than or equal to the value `ip_unprivileged_port_start` in the container, otherwise
the container process gets a "permission denied" error when trying to bind to the port number _containerport_.

The value `ip_unprivileged_port_start` in the container is `1024` by default.
```
$ podman run --rm alpine cat /proc/sys/net/ipv4/ip_unprivileged_port_start
1024
```
To set `ip_unprivileged_port_start` in the container to `80`, run
```
$ podman run --rm --sysctl net.ipv4.ip_unprivileged_port_start=80 \
    alpine cat /proc/sys/net/ipv4/ip_unprivileged_port_start
80
```
For quadlet use `Sysctl=net.ipv4.ip_unprivileged_port_start=80`

# Restricting network access

## Custom network option `isolate`

To create a custom network that is isolated from other custom networks,
add the option `--opt=isolate=strict` to  `podman network create`

For example

```
podman network create --opt=isolate=strict mynet
```

The other alternatives `isolate=true` and `isolate=false`
provide less isolation than `isolate=strict`. For Podman 6.0 and later,
the default value is `isolate=strict`.

The following table shows allowed traffic between two custom networks
for different `isolate` values.

| net1 | net2 | connection from net1 to net2 is allowed |
| --     | --     | --                 |
| strict | strict |                    |
| strict | true   |                    |
| strict | false  |                    |
| true   | strict |                    |
| true   | true   |                    |
| true   | false  | :heavy_check_mark: |
| false  | strict |                    |
| false  | true   | :heavy_check_mark: |
| false  | false  | :heavy_check_mark: |

#### example: show effect of isolate option value

The information in the preceding table can be demonstrated by the following steps:

Requirement: `jq` installed on the host

<details><summary>Show example</summary>

1. Create file `test.bash` containing
   ```
   #!/bin/bash
   set -o errexit
   set -o nounset
   check_allowed() {
     opt1=$1
     opt2=$2
     net1=$(podman network create $opt1)
     net2=$(podman network create $opt2)
     ctr=$(podman run --rm --network ${net2} -d docker.io/library/nginx)
     ip=$(podman container inspect $ctr | jq -r ".[0].NetworkSettings.Networks.${net2}.IPAddress")
     if podman run --rm --network $net1 docker.io/library/fedora curl --connect-timeout 3 -sS $ip > /dev/null 2>&1; then
       echo success
     else
       echo failure
     fi
     podman container rm -f -t0 $ctr > /dev/null
     podman network rm $net1 > /dev/null
     podman network rm $net2 > /dev/null
   }
   for i in --opt=isolate=strict --opt=isolate=true --opt=isolate=false; do
     for j in --opt=isolate=strict --opt=isolate=true --opt=isolate=false; do
       echo -n "from $i to $j result = "
       check_allowed $i $j
     done
   done
   ```
2. Run the script
   ```
   bash test.bash
   ```
   The following output is printed
   ```
   from --opt=isolate=strict to --opt=isolate=strict result = failure
   from --opt=isolate=strict to --opt=isolate=true result = failure
   from --opt=isolate=strict to --opt=isolate=false result = failure
   from --opt=isolate=true to --opt=isolate=strict result = failure
   from --opt=isolate=true to --opt=isolate=true result = failure
   from --opt=isolate=true to --opt=isolate=false result = success
   from --opt=isolate=false to --opt=isolate=strict result = failure
   from --opt=isolate=false to --opt=isolate=true result = success
   from --opt=isolate=false to --opt=isolate=false result = success
   ```

</details>


## Containers can be connected to multiple custom networks

A container can be connected to multiple custom networks.

For example, this nginx container is connected to two networks.
```
podman network create --opt=isolate=strict net1
podman network create --opt=isolate=strict net2
podman run --rm --network net1 --network net2 docker.io/library/nginx
```

`Network=` can be specified multiple times in a container quadlet file

#### example: nginx container connected to two networks using quadlets

<details>
<summary>Show example</summary>

1. Create file `$HOME/.config/containers/systemd/net1.network` containing
   ```
   [Network]
   NetworkName=net1
   Options=isolate=strict
   ```
2. Create file `$HOME/.config/containers/systemd/net2.network` containing
   ```
   [Network]
   NetworkName=net2
   Options=isolate=strict
   ```
3. Create file `$HOME/.config/containers/systemd/nginx.container` containing
   ```
   [Container]
   Image=docker.io/library/nginx
   Network=net1.network
   Network=net2.network
   ```
4. Reload the systemd user manager
   ```
   systemctl --user daemon-reload
   ```
5. Start the nginx service
   ```
   systemctl --user start nginx.service
   ```

</details>

## Internal custom network

To prevent containers on a custom network from connecting to the internet,
add `--internal` to `podman network create`.

For example
```
podman network create --internal mynet
```

For network quadlets add `Internal=true`

```
[Network]
Internal=true
```

You can combine this setting with `Options=isolate=strict`
```
[Network]
Internal=true
Options=isolate=strict
```

A container connected to an internal custom network can have listening TCP/UDP
sockets that accept connections from the internet
by using _socket activation_ or the quadlet configuration `PublishPort=`.
Using the quadlet configuration `PublishPort=` does not work if the container
is connected to only internal networks and `rootless_port_forwarder = "pasta"`
is set in `containers.conf`. The same setup works if `rootless_port_forwarder = "rootlessport"`
is set in `containers.conf`.

## Restrict container network access with `Network=none`

The quadlet configuration `Network=none` prevents a container from
connecting to the internet.

```
[Container]
Network=none
```

Combining `PublishPort=` with `Network=none` does not work.
Podman then prints the warning:

```
Port mappings have been discarded as one of the Host, Container, Pod, and None network modes are in use
```

Socket-activated sockets are not affected by `Network=none`.
For example, you can run a socket-activated web server
container with `Network=none`.

See the blog post [_How to limit container privilege with socket activation_](https://www.redhat.com/sysadmin/socket-activation-podman)

#### example: use `Network=none` to restrict Caddy web server

<details>
  <summary>Show example</summary>

1. Create file `$HOME/Caddyfile` containing
   ```
   {
     admin off
   }

   http://localhost {
	   bind fd/3 {
		   protocols h1
	   }
	   log
	   respond "Hello world
   "
   }
   ```
2. Create file `$HOME/.config/systemd/user/caddy.socket` containing
   ```
   [Socket]

   ListenStream=[::]:8080
   BindIPv6Only=both

   [Install]
   WantedBy=sockets.target
   ```
3. Create file `$HOME/.config/containers/systemd/caddy.container` containing
   ```
   [Container]
   Exec=/usr/bin/caddy run --config /etc/caddy/Caddyfile
   Image=docker.io/library/caddy
   Network=none
   Notify=true
   Volume=%h/Caddyfile:/etc/caddy/Caddyfile:Z
   ```
4. Reload the systemd user manager
   ```
   systemctl --user daemon-reload
   ```
5. Pull the caddy image
   ```
   podman pull docker.io/library/caddy
   ```
6. Start the caddy socket
   ```
   systemctl --user start caddy.socket
   ```
7. Fetch a web page with curl
   ```
   curl -s http://localhost:8080
   ```
   The following output is printed
   ```
   Hello world
   ```

</details>

## Restrict network access for container, Podman and OCI runtime

The systemd configuration [`RestrictAddressFamilies=`](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html#RestrictAddressFamilies=)
limits the socket address families available to the container.
Socket-activated sockets are not affected by this setting.

When using socket activation, the system manager (systemd) creates the socket.
The socket is inherited by the container process because of the Podman fork/exec architecture
as shown by the following diagram:

``` mermaid
stateDiagram-v2
    [*] --> systemd: first client connects
    systemd --> podman: socket inherited via fork/exec
    state "OCI runtime" as s2
    podman --> conmon: socket inherited via double fork/exec
    conmon --> s2: socket inherited via fork/exec
    s2 --> container: socket inherited via exec
```

You can prevent podman, conmon, the OCI runtime and the container from
creating AF_INET and AF_INET6 sockets by setting `RestrictAddressFamilies=AF_UNIX AF_NETLINK`
under the `[Service]` section in the container quadlet.

```
[Service]
RestrictAddressFamilies=AF_UNIX AF_NETLINK
NoNewPrivileges=yes
SystemCallArchitectures=native
[Container]
Pull=never
Network=none
```

`Pull=never` is required because `RestrictAddressFamilies=AF_UNIX AF_NETLINK`
prevents podman from connecting to container image registries.

If podman, conmon, the OCI runtime or the container were compromised due to
a security vulnerability, an intruder could not use the
compromised program as, for example, a spam bot, because the program would not be allowed to
create AF_INET and AF_INET6 sockets.

If you set up such a restricted container quadlet, starting the service
might fail with the error message
```
newuidmap: write to uid_map failed: Operation not permitted
```

The systemd setting `NoNewPrivileges=yes` prevents the extra
capabilities given to  `/usr/bin/newuidmap` and  `/usr/bin/newgidmap`
from having any effect.

```
$ getcap /usr/bin/newuidmap
/usr/bin/newuidmap cap_setuid=ep
$ getcap /usr/bin/newgidmap
/usr/bin/newgidmap cap_setgid=ep
$
```

Podman uses the commands `/usr/bin/newuidmap` and  `/usr/bin/newgidmap` to set up
the user namespace. Podman needs to do this once per session
before any container can be started.

As a workaround, set up an extra systemd service that creates
the podman user namespace with the command `/usr/bin/podman unshare /bin/true`

```
[Unit]
Description=podman-usernamespace.service

[Service]
Type=oneshot
Restart=on-failure
TimeoutStopSec=70
ExecStart=/usr/bin/podman unshare /bin/true
RemainAfterExit=yes
```

[`RestrictAddressFamilies=`](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html#RestrictAddressFamilies=)
is not supported for some CPU architectures.

The man page recommends adding
```
SystemCallArchitectures=native
```
or similar when using `RestrictAddressFamilies=`

See also the blog post [_How to restrict network access in Podman with systemd_](https://www.redhat.com/sysadmin/podman-systemd-limit-access)

#### example: use `RestrictAddressFamilies=` to restrict Caddy web server

Configure a caddy container quadlet with `RestrictAddressFamilies=AF_UNIX AF_NETLINK`
to restrict caddy, podman, conmon and runc.

This example is similar
to [_example: use Network=none to restrict Caddy web server_](#example-use-networknone-to-restrict-caddy-web-server)
but adds even more restrictions.

<details>
  <summary>Show example</summary>

1. Create file `$HOME/Caddyfile` containing
   ```
   {
     admin off
   }

   http://localhost {
	   bind fd/3 {
		   protocols h1
	   }
	   log
	   respond "Hello world
   "
   }
   ```
2. Create file `$HOME/.config/systemd/user/caddy.socket` containing
   ```
   [Socket]

   ListenStream=[::]:8080
   BindIPv6Only=both

   [Install]
   WantedBy=sockets.target
   ```
3. Create file `$HOME/.config/containers/systemd/caddy.container` containing
   ```
   [Unit]
   After=podman-usernamespace.service
   Requires=podman-usernamespace.service

   [Service]
   RestrictAddressFamilies=AF_UNIX AF_NETLINK
   NoNewPrivileges=yes
   SystemCallArchitectures=native

   [Container]
   GlobalArgs=--runtime=runc
   Exec=/usr/bin/caddy run --config /etc/caddy/Caddyfile
   Image=docker.io/library/caddy
   Network=none
   Notify=true
   Pull=never
   Volume=%h/Caddyfile:/etc/caddy/Caddyfile:Z
   ```
4. Create file `$HOME/.config/systemd/user/podman-usernamespace.service` containing
   ```
   [Unit]
   Description=podman-usernamespace.service

   [Service]
   Type=oneshot
   Restart=on-failure
   TimeoutStopSec=70
   ExecStart=/usr/bin/podman unshare /bin/true
   RemainAfterExit=yes
   ```
5. Reload the systemd user manager
   ```
   systemctl --user daemon-reload
   ```
6. Pull the caddy image
   ```
   podman pull docker.io/library/caddy
   ```
7. Start the caddy socket
   ```
   systemctl --user start caddy.socket
   ```
8. Fetch a web page with curl
   ```
   curl -s http://localhost:8080
   ```
   The following output is printed
   ```
   Hello world
   ```

The example uses `runc` because of this line in `caddy.container`:

```
GlobalArgs=--runtime=runc
```

The example also works with `crun` 1.23 or later, and should work with
crun 1.5 to 1.16.1. (crun 1.17 introduced a regression that
was fixed in crun 1.23)

</details>

## Set up container firewall

Configure the container firewall in a `createContainer` stage hook script.
This configuration is performed before the container is started.
The container process does not have privileges to read or write the firewall,
because the capability `NET_ADMIN` is not given to the container by default.
For details about capabilities,
see [__capabilities(7)__](https://man7.org/linux/man-pages/man7/capabilities.7.html).

> [!IMPORTANT]
> Do not specify `--cap-add net_admin` or `--privileged` when running a container that has
> a container firewall set up with a hook script, because the container process would
> then have the privilege to modify the firewall.

#### example: set up firewall that allows outgoing TCP/443 and UDP/53

Configure the container firewall to allow outgoing TCP/443 and UDP/53 but to drop
outgoing traffic for other TCP and UDP ports.
Show that curl in the container can download https://podman.io but not http://podman.io

Requirements:

The command `nft` needs to be installed on the host.

<details>
<summary>Show example</summary>

1. Check that the executable `/usr/bin/nft` from nftables is available on the host
   ```
   ls /usr/bin/nft
   ```
   The following output is printed
   ```
   /usr/bin/nft
   ```
2. Create hooks dir
   ```
   mkdir $HOME/hooks.d
   ```
   The directory path was arbitrarily chosen.
3. Create policy file `$HOME/hooks.d/foobar.json` containing
   ```
   {
     "version": "1.0.0",
     "hook": {
       "path": "/home/test/configure-firewall.bash"
     },
     "when": {
       "annotations": {
         "^myannotation$": "yes"
       }
     },
     "stages": ["createContainer"]
   }
   ```
   The filename `foobar.json`, the path `/home/test/configure-firewall.bash`
   and the strings `myannotation` and `yes` were chosen arbitrarily.
4. Create file `/home/test/configure-firewall.bash` containing
   ```
   #!/bin/bash
   echo "
   table inet filter {
     chain output {
       type filter hook output priority filter; policy drop;
       tcp dport 443 accept
       udp dport 53 accept
     }
   }
   " | /usr/bin/nft -f -
   ```
5. Change file permissions
   ```
   chmod 755 /home/test/configure-firewall.bash
   ```
6. Run curl command to download http://podman.io
   ```
   podman \
       --hooks-dir ~/hooks.d \
       run \
       --rm \
       --annotation myannotation=yes \
       docker.io/library/fedora \
       bash -c "curl -sS --connect-timeout 3 http://podman.io | head -1"
   ```
   The command fails with the error:
   ```
   curl: (28) Connection timed out after 3000 milliseconds
   ```
7. Run curl command to download https://podman.io
   ```
   podman \
       --hooks-dir ~/hooks.d \
       run \
       --rm \
       --annotation myannotation=yes \
       docker.io/library/fedora \
       bash -c "curl -sS --connect-timeout 3 https://podman.io | head -1"
   ```
   The command succeeds. The following output is printed
   ```
   <!doctype html>
   ```

When configuring a container unit (quadlet), specify the hooks directory with [`GlobalArgs=`](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html#globalargs) under the `[Container]` section.
For example
```
GlobalArgs=--hooks-dir=%h/hooks.d
```
The string `%h` is a [systemd specifier](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html#Specifiers) that is replaced with the home directory.

</details>

See also blog post [_Firewall a podman container_](https://jerabaul29.github.io/jekyll/update/2025/10/17/Firewall-a-podman-container.html)
by Jean Rabault (published October 2025). See also Podman GitHub [discussion](https://github.com/containers/podman/discussions/27099).

# Capture network traffic

The pasta option __--pcap__ enables capturing of network traffic.

__Example__

Capture a curl request with pasta to the file _myfile.pcap_.
Use `tshark` to analyse the file _myfile.pcap_.

1. Fetch web page from http://podman.io with `curl`
   ```
   podman run \
      --rm \
      --network=pasta:--pcap,myfile.pcap \
      docker.io/library/fedora curl http://podman.io
   ```
   pasta is configured to capture network traffic to the file _myfile.pcap_


Build tshark container image


1. Create directory
   ```
   mkdir ctr
   ```
1. Create the file _ctr/Containerfile_ containing
   ```
   FROM docker.io/library/fedora
   RUN dnf install -y tshark && dnf clean all
   ```
1. Build container image _tshark_
   ```
   podman build -t tshark ctr/
   ```

Show HTTP host and HTTP method in HTTP requests

1. Use __tshark__ to analyse the file _myfile.pcap_.
   ```
   podman run \
      --rm \
      -v ./myfile.pcap:/mnt/myfile.pcap:Z,ro \
      --user 65534:65534 \
      --userns keep-id:uid=65534,gid=65534 \
      localhost/tshark \
        tshark \
          -r /mnt/myfile.pcap \
          -T fields \
          -e http.host \
          -e http.request.method \
          -Y http | sort -u
   ```
   The following output is printed
   ```
        
   podman.io    GET
   ```

Show the destination address of IP packets.

1. Use __tshark__ to analyse the file _myfile.pcap_.
   ```
   podman run \
      --rm \
      -v ./myfile.pcap:/mnt/myfile.pcap:Z,ro \
      --user 65534:65534 \
      --userns keep-id:uid=65534,gid=65534 \
      localhost/tshark \
        tshark \
          -r /mnt/myfile.pcap \
          -T fields \
          -e ip.dst | sort -u
   ```
   The following output is printed
   ```
   
   10.0.2.15
   169.254.0.1
   185.199.110.153
   ```
2. Look up DNS A record of _podman.io_
   ```
   host -t a podman.io
   ```
   The following output is printed
   ```
   podman.io has address 185.199.110.153
   podman.io has address 185.199.111.153
   podman.io has address 185.199.108.153
   podman.io has address 185.199.109.153
   ```
   The IP address 185.199.110.153 is also
   seen in the __tshark__ output in step 1.

# HTTP reverse proxy

## Access proxy from internet and host

<img src="graphics/proxy.excalidraw.svg" alt="Diagram: socket-activated HTTP reverse proxy accessed from the internet and the host" width="100%" height="100%">

The HTTP reverse proxy container uses _socket activation_. Configure the proxy to forward traffic to
hostnames that are defined by [`ContainerName=`](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html#containername)
or [`NetworkAlias=`](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html#networkalias).
Both `ContainerName=` and `NetworkAlias=` values are resolved by the podman internal DNS server (Aardvark-dns)
to the container's IP address on the custom network.

## Access proxy from internet, host and custom network

To allow containers on the custom network to connect to the proxy, use one of these alternatives:

| alternative | configuration | Internal=false support | Internal=true support | on-demand startup support | network performance |
| --          | --  | --            |         --  | --  | --  |
| alternative 1 | `NetworkAlias=whoami.example.com` |  :heavy_check_mark: | :heavy_check_mark: | | fast |
| alternative 2 | `AddHost=whoami.example.com:host-gateway` | :heavy_check_mark: | | :heavy_check_mark: | slow |

### Alternative 1: create extra socket and use `NetworkAlias=`

<img src="graphics/proxy-networkalias.excalidraw.svg" alt="Diagram: HTTP reverse proxy with an extra listening socket on the custom network and NetworkAlias=" width="100%" height="100%">

The HTTP reverse proxy receives incoming connections from the Internet and the host on the socket-activated socket.
To also support connections from containers on the custom network, the proxy creates
a listening socket on the custom network.
Add [`NetworkAlias=`](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html#networkalias)
option to the proxy container for the domains it serves. Starting the proxy on demand is not possible because
the proxy needs to listen on port 80 on the custom network.

For step-by-step examples, see Example 4 in
[podman-caddy-socket-activation](https://github.com/eriksjolund/podman-caddy-socket-activation) and Example 2
in [podman-traefik-socket-activation](https://github.com/eriksjolund/podman-traefik-socket-activation).

### Alternative 2: use `AddHost=` and `host-gateway`

<img src="graphics/proxy-host-gateway.excalidraw.svg" alt="Diagram: containers on the custom network reach the socket-activated HTTP reverse proxy via AddHost= and host-gateway" width="100%" height="100%">

The HTTP reverse proxy receives incoming connections from the Internet, the host and the custom network on the socket-activated socket.
Add [`AddHost=`](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html#addhost) option
with the special value `host-gateway` to containers on the custom network that need to connect to the proxy.

For example, a container _curl_ can fetch the URL http://whoami.example.com from the proxy with this quadlet configuration:

```
[Container]
ContainerName=curl
Image=docker.io/library/fedora
Exec=bash -c "curl http://whoami.example.com ; sleep inf"
AddHost=whoami.example.com:host-gateway
```

The domain name _whoami.example.com_ used in the curl command is also specified
in `AddHost=whoami.example.com:host-gateway`.
When the curl command looks up _whoami.example.com_, the podman internal DNS server (Aardvark-dns)
resolves _whoami.example.com_ to an IP address that represents the host's main network interface.
Curl creates a new TCP connection to the IP address. The result is that curl connects
to the socket-activated socket.

For details about the special value `host-gateway`,
see [`--add-host`](https://docs.podman.io/en/latest/markdown/podman-run.1.html#add-host-hostname-hostname-ip).

## HTTP reverse proxy examples

Use an HTTP reverse proxy that supports socket activation to preserve the source IP address
of incoming connections.

| software | socket activation support | systemd notify support | comment |
| --       | --                        | --                     | --      |
| caddy    | :heavy_check_mark:        | :heavy_check_mark:     | |
| nginx    | :heavy_check_mark:        |                        | Although _socket activation_ works, it is not officially supported by nginx. See feature request https://trac.nginx.org/nginx/ticket/237. |
| traefik  | :heavy_check_mark:        | :heavy_check_mark:     | Traefik has issues during startup but works fine after a few seconds. During startup, Traefik might return HTTP response 404. Traefik sends the systemd notify message `READY=1` before it is ready. See https://github.com/traefik/traefik/issues/7347 |

See examples:

* https://github.com/eriksjolund/podman-caddy-socket-activation
* https://github.com/eriksjolund/podman-nginx-socket-activation
* https://github.com/eriksjolund/podman-traefik-socket-activation

# Troubleshooting

### systemd user service generated from quadlet fails after reboot. Error message `External interface not usable`

__Symptom__

Pasta is used. A systemd user service _example.service_ is generated from the podman container unit file _example.container_. Such a file is also called a quadlet file. After a reboot
the _example.service_ fails to start. The journal log contains an error message

```
Error: pasta failed with exit code 1:
External interface not usable
```

__Solution__

The container needs to start after the systemd system target _network-online.target_ has become active.

systemd does not support defining dependencies between _systemd system targets_ and _systemd user services_.

There is a GitHub feature request for adding the functionality:

* https://github.com/systemd/systemd/issues/3312

As a workaround, create a _systemd user service_ that runs `sh -c 'until systemctl is-active network-online.target; do sleep 0.5; done'`

Alternative 1:

Use Podman 5.3.0 or later which includes the file _/usr/lib/systemd/user/podman-user-wait-network-online.service_.

```
$ grep ExecStart= /usr/lib/systemd/user/podman-user-wait-network-online.service
ExecStart=sh -c 'until systemctl is-active network-online.target; do sleep 0.5; done'
```

Dependencies for that service are added by default by the quadlet generator (`/usr/lib/systemd/user-generators/podman-user-generator`)
when it generates systemd user services from user container units.

Alternative 2:

For older Podman versions follow these steps:

1. Create directory
   ```
   mkdir -p ~/.config/systemd/user/
   ```
2. Create the file _~/.config/systemd/user/podman-user-wait-network-online.service_
   ```
   curl -o ~/.config/systemd/user/podman-user-wait-network-online.service \
     -Ls https://raw.githubusercontent.com/containers/podman/refs/heads/main/contrib/systemd/user/podman-user-wait-network-online.service
   ```
3. Add the following lines to the existing file _~/.config/containers/systemd/example.container_ under the `[Unit]` section
   ```
   Wants=podman-user-wait-network-online.service
   After=podman-user-wait-network-online.service
   ```
4. Reload the systemd user manager
   ```
   systemctl --user daemon-reload
   ```
5. Enable _podman-user-wait-network-online.service_
   ```
   systemctl --user enable podman-user-wait-network-online.service
   ```

The systemd user service _podman-user-wait-network-online.service_ stays in the _activating_ state until the systemd system target _network-online.target_ is active.

To show the current state of the systemd user service _podman-user-wait-network-online.service_, run the command

```
systemctl --user show -P ActiveState podman-user-wait-network-online.service
```

To show the current state of the systemd system target _network-online.target_, run the command

```
systemctl show -P ActiveState network-online.target
```

The output should usually be one of

* `active`
* `activating`

### Laptop intermittent network connectivity issues. Error message `External interface not usable`

__Symptom__

Podman and pasta do not currently handle the situation where containers are run on a laptop while traveling.
A wireless network might not always be available while traveling. The network might come and go, which
causes problems such as the error message `External interface not usable`

```
$ podman run --rm alpine echo hello world
Error: pasta failed with exit code 1:
External interface not usable
```
See also [GitHub discussion thread](https://github.com/containers/podman/discussions/22737)

__Solution 1__

If network access is not needed, add `--network none`

```
$ podman run --rm --network none alpine echo hello world
hello world
```

When running as a systemd service, also add `DefaultDependencies=no` in the `[Quadlet]` section to avoid
waiting for the network to be available when the service is started.

```
[Container]
Image=docker.io/library/alpine
Exec=sleep inf
Network=none
[Quadlet]
DefaultDependencies=no
```

Note that `DefaultDependencies` in the [`[Quadlet]`](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html#defaultdependencies) section
is not the same as `DefaultDependencies` in the [`[Unit]`](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html#DefaultDependencies=) section.
Setting one does not affect the other.

__Solution 2__

If network access is needed and you use Podman 5.x or earlier, add `--network slirp4netns`
(Podman 6.0 removed support for slirp4netns).

__Side note__: Using `--network host` should also work but it is not recommended for security reasons.

## Debugging

You can enable debug logging for pasta and Aardvark-dns.

### Enable debug logging from Pasta

Use this _containers.conf_ configuration:

```
[network]
pasta_options = ["--log-file", "/home/test/pasta.log",
                 "--pcap", "/home/test/pasta.pcap",
                 "--trace"]
```

> [!IMPORTANT]
> Configuring `--log-file` or `--pcap` in _containers.conf_ is not supported when there are
> multiple `pasta` processes. Every new `pasta` process truncates any existing file on the
> configured paths.

<details>
  <summary>To enable debug logging from Pasta</summary>

1. Create directory
   ```
   mkdir -p ~/.config/containers
   ```
2. Add the following lines to _~/.config/containers/containers.conf_
   ```
   [network]
   pasta_options = ["--log-file", "/home/test/pasta.log",
                    "--pcap", "/home/test/pasta.pcap",
                    "--trace"]
   ```
   (Adjust the paths for your system)
3. Stop all your containers and all your pasta processes. (Rebooting your computer is
   an alternative)
4. Start your containers again
5. Show the pasta logs
   ```
   cat ~/pasta.log
   ```

</details>

### Enable debug logging from Aardvark-dns

Install `aardvark-dns` from source code with the command `cargo build --profile dev`
to support debug logging. Create a wrapper script that sets the environment variable
`RUST_LOG` to `trace`.

<details>
  <summary>To build aardvark-dns with a rust container and enable debug logging</summary>

1. Change directory
   ```
   cd ~
   ```
2. Create directory
   ```
   mkdir ~/ctr
   ```
3. Create file _~/ctr/Containerfile_ containing
   ```
   FROM docker.io/library/fedora
   RUN dnf install -y rust cargo
   ```
4. Build container image
   ```
   podman build -t cargo ~/ctr
   ```
5. Clone the git repository
   ```
   git clone https://github.com/containers/aardvark-dns.git
   ```
6. Build the `aardvark-dns` executable
   ```
   podman run --rm -v ./aardvark-dns:/src:Z -w /src localhost/cargo cargo build --profile dev
   ```
7. Create directory
   ```
   mkdir ~/bin
   ```
8. Create file _~/bin/aardvark-dns_ containing
   ```
   #!/bin/bash
   export RUST_LOG=trace
   exec ~/aardvark-dns/target/debug/aardvark-dns "$@"
   ```
9. Set file permissions
   ```
   chmod 755 ~/bin/aardvark-dns
   ```
10. Configure Podman to use the wrapper script. Add the text
    ```
    [engine]
    helper_binaries_dir=["/home/test/bin", "/usr/libexec/podman"]
    ```
    to the file _~/.config/containers/containers.conf_

</details>

<details>
  <summary>To view aardvark-dns debug logs with journalctl</summary>

1. Create directory
   ```
   mkdir -p ~/.config/containers/systemd
   ```
2. Create file _~/.config/containers/systemd/mynet.network_ containing
   ```
   [Network]
   Options=isolate=strict
   ```
3. Create file _~/.config/containers/systemd/whoami.container_ containing
   ```
   [Container]
   Image=docker.io/traefik/whoami
   Network=mynet.network
   ```
4. Reload the systemd user manager
   ```
   systemctl --user daemon-reload
   ```
5. Start the service
   ```
   systemctl --user start whoami.service
   ```
6. Show the logs from `aardvark-dns`
   ```
   journalctl --user -xe | grep aardvark-dns
   ```
   The following output is printed
   ```
   May 23 16:27:19 localhost.localdomain systemd[18111]: Started run-p25093-i25094.scope - [systemd-run] /home/test/bin/aardvark-dns --config /run/user/1004/containers/networks/aardvark-dns -p 53 run.
   May 23 16:27:19 localhost.localdomain aardvark-dns[25093]: starting aardvark on a child with pid 25094
   May 23 16:27:19 localhost.localdomain aardvark-dns[25094]: Successfully parsed config
   May 23 16:27:19 localhost.localdomain aardvark-dns[25094]: Listen v4 ip {"systemd-mynet": [10.89.0.1]}
   May 23 16:27:19 localhost.localdomain aardvark-dns[25094]: Listen v6 ip {}
   May 23 16:27:19 localhost.localdomain aardvark-dns[25094]: Using the following upstream servers: [169.254.1.1:53, 10.0.2.3:53]
   ```

</details>

# Documentation relevant to older Podman versions

Documentation relevant to Podman 5.2.2 and earlier versions

<details>
  <summary>Show example</summary>

### About the pasta option __--map-guest-addr__

Podman 5.3.0 or later sets the pasta option [__--map-guest-addr__](https://passt.top/builds/latest/web/passt.1.html#map-guest-addr) by default.

If you are running an earlier Podman version, you could try to enable it yourself.

Requirement: passt-0^20240821.g1d6142f or newer. That version was released 21 August 2024.

The example uses Podman 5.2.1. Earlier Podman versions might work too.

The example shows that `--network=pasta:--map-guest-addr=11.11.11.11` allows a container to connect
to a port on the host's main network interface by connecting to _11.11.11.11_.
The IP address _11.11.11.11_ was chosen arbitrarily.

```
podman run --rm --network=pasta:--map-guest-addr=11.11.11.11 docker.io/library/fedora curl -s -4 11.11.11.11:8080 | head -4
```
The following output is printed
```
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
```

The web page was downloaded from an nginx server that is listening on TCP port 8080 on the host's main network interface.
The IP address _11.11.11.11_ was chosen arbitrarily in the example.

If you want to use a specific hostname such as _example.com_, run the command
```
podman run --rm --network=pasta:--map-guest-addr=11.11.11.11 --add-host example.com:11.11.11.11 docker.io/library/fedora curl -s -4 example.com:8080 | head -4
```
The following output is printed
```
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
```

#### example: connect to host's main network interface using pasta and custom network

This example shows that setting
```
pasta_options = ["--map-guest-addr","11.11.11.11"]
```
in the file _containers.conf_ allows containers
in a custom network to connect to the host's main network interface by
connecting to _11.11.11.11_. The IP address _11.11.11.11_ was chosen arbitrarily.

Requirement: passt-0^20240821.g1d6142f or newer. That version was released 21 August 2024.
The example uses Podman 5.2.1. Earlier Podman versions might work too.

1. Create directory
   ```
   mkdir -p ~/.config/containers
   ```
2. If the file _~/.config/containers/containers.conf_ does not exist, create the file with the command
   ```
   cp /usr/share/containers/containers.conf ~/.config/containers/
   ```
3. Check the current `pasta_options` setting
   ```
   grep pasta_options ~/.config/containers/containers.conf
   ```
   The following output is printed
   ```
   #pasta_options = []
   ```
4. Edit the file _~/.config/containers/containers.conf_ and
   replace the line
   ```
   #pasta_options = []
   ```
   with
   ```
   pasta_options = ["--map-guest-addr","11.11.11.11"]
   ```
   The IP address _11.11.11.11_ was chosen arbitrarily. Remember the IP address because it can
   be used for connecting to ports listening on the host's main network interface.
5. Create a custom network
   ```
   podman network create --opt=isolate=strict mynet
   ```
6. Run `curl` to download a web page from a web server listening on the host's main network interface
   ```
   podman run --rm --network=mynet docker.io/library/fedora curl -s -4 11.11.11.11:8080 | head -4
   ```
   The following output is printed
   ```
   <!DOCTYPE html>
   <html>
   <head>
   <title>Welcome to nginx!</title>
   ```

</details>
