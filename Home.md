go-http-tunnel is a ...

# Examples

## Using an old Android phone as a security camera

My use case here is to access a camera app (https://play.google.com/store/apps/details?id=com.miv.rtspcamera) on an old Android phone from an outside network, using VLC.

I'm using my Linux Mint box at home as a *client* and a Linux VPS (DigitalOcean) as the *server*. Maybe a RaspberryPi could be a much lighter alternative at home.

My Linux box local address is `192.168.0.100`, and the Android phone is at `192.168.0.101`. Let's suppose the VPS address is `1.2.3.4`.

First I tested the Android app locally, opening VLC and opening the remote stream at `http://192.168.0.101:8080/playlist.m3u'. This works perfectly, loading some playlist items you can use to interact with the app:

SCREENSHOT

After installing the client (tunnel) and server (tunneld) binaries, I generated the keys on the client with:

instructions

Then copied to the server with:

scp line

I'm using this simple configuration for the client - the 443 port worked well for me:

```
tunnel.yml listing
``` 

Start the **server** on the VPS with: 

`command

and the client with command:

`command

And now you can once again open a VLC network stream, but now at:

http://1.2.3.4:8080/playlist.m3u 

And you should have you camera feed, acessible from outside your local network!
(Actually, it would be good to secure this with at least basic HTTP authentication - maybe put a nginx instance in front?)





