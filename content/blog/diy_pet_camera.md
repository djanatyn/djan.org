+++
title = "creating a DIY privacy-respecting remote pet camera system"
description = "tailscale, frigate, openwrt"
date = 2026-12-12
draft = false

[taxonomies]
categories = ["lab notebook"]

[extra]
toc = false
code_copy = true
comment = false
og_image = "/img/petcam_nas.webp"
+++

# the problem

i had a scary situation while traveling earlier this year. my cat domino went missing while i was on vacation!

none of my petsitters could find domino while we were gone, and he wasn't located until we got home and found him hiding in a closet, in our building's basement.

{{ <figure src="/img/petcam_domino_missing.webp" caption="we found him!" alt="finding my cat under the staircase" /> }}

as you can imagine, that was a traumatic experience for everybody involved :( i was so grateful to be reunited with domino, but so concerned with the questions i couldn't answer: when did he get out? how long had he been gone? i felt so guilty.

we've both had some time to heal. i'm happy to report that domino is in good health after that adventure: 

{{ <figure src="/img/petcam_domino.webp" caption="domino (very safe, very cute)" alt="domino is safe and very cute" /> }}

in the aftermath of it all, i was terrified by the idea of traveling, leaving domino home alone again, not knowing whether he was safe. i wanted the reassurance of a pet camera system, without needing to compromise on my privacy by trusting a company to build one for me.

instead, i built my own DIY pet camera system!

i've been able to travel while knowing domino is safe when nobody is at home. it has been an enormous comfort to know that he's safe when i'm far away.

i used [2x ANNKE C500 PoE IP cameras](https://www.annke.com/products/c500), an [Omada 5-Port Gigabit PoE+ managed switch](https://www.omadanetworks.com/us/business-networking/omada-switch-agile/es205gp/v2/), [OpenWRT's firewall to create an isolated IoT network segment](https://openwrt.org/docs/guide-user/firewall/firewall_configuration), a [Synology DSM DS220+](https://global.download.synology.com/download/Document/Hardware/DataSheet/DiskStation/20-year/DS220+/enu/Synology_DS220_Plus_Data_Sheet_enu.pdf) for networked storage and compute, [frigate NVR](https://frigate.video/) for recording and replay, and [tailscale](https://tailscale.com/blog/how-tailscale-works) for remote access.

{{ <figure src="/img/petcam_domino_closet.webp" caption="he loves hiding in this closet" alt="gif of domino hiding in the closet" /> }}

# why not just use a normal pet camera?

you can buy an inexpensive built-for-purpose consumer pet camera online, and this is (by far!) the most convenient solution. there are a few reasons you might consider doing something less convenient.

an immediate concern is **subscription cost**. many commodity IoT pet cameras built to work with cloud-based services require a [recurring subscription cost](https://ring.com/plans) to continue using the device, or to use the most basic features.

i've never used an amazon ring camera, but if i understand correctly, it appears you need to pay at least $5/month for a feature as basic as remote playback of video recordings:

{{ <figure src="/img/petcam_ring_protect_plan.webp" caption="i do not think video recording is an advanced camera feature" alt="Q: Is a Ring Protect Plan required to use my Ring products? / A: No. Your Ring products provide certain features without a plan. We recommend subscribing to a plan to get the most out of your devices with video recording and other advanced features." /> }}

the low price of the camera is a bit misleading, as you'll need to pay an extra monthly to use basic features of the device. the cheapest plans often only include a single camera, so you'll need to pay even more if you want any coverage!

{{ <figure src="/img/petcam_ring_solo_cost.webp" caption="$100/year minimum subscription for two ring cameras that record video" alt="Ring Solo: $4.99/mo or $49.99/yr + applicable tax. Video recording, smart alerts, and more, for *one device.*" /> }}

these devices also send audio and video of your home to servers outside of your control. [breaches happen](https://www.nytimes.com/wirecutter/reviews/wyze-security-breach/), with frightening outcomes:

{% <quote cite="[Cute Surveillance: Embodiment, Subjectivity, and Intimacy in Samanta Schweblin’s Little Eyes](https://www.researchgate.net/publication/397455313_Cute_Surveillance_Embodiment_Subjectivity_and_Intimacy_in_Samanta_Schweblin's_Little_Eyesem)"> %}
In February 2024, approximately **thirteen thousand users of Wyze security cameras received footage of someone else’s home** due to a malfunction in their device’s camera feed. Wyze’s second data breach in less than six months, the incident followed a glitch in September the previous year in response to which several consumers voiced their concern on the social news website Reddit. One person alarmingly wrote **‘I don’t know why, but I can see someone else’s camera,’** while another posted, ‘Apologies if this is your house.’
{% </quote> %}

Wyze themselves reported that [13,000 users were shown thumbnails, but only 1,504 users clicked on them](https://forums.wyze.com/t/update-on-investigation-of-2-16-24-security-issue/291002/3), but acknowledges that "in some cases an Event Video was able to be viewed".

> The incident was caused by a third-party caching client library that was recently integrated into our system. This client library received unprecedented load conditions caused by devices coming back online all at once. As a result of increased demand, it mixed up device ID and user ID mapping and connected some data to incorrect accounts.

outside of any unintentional breaches, pet cameras that send video and audio footage to a centralized cloud-based service will often retain your data, and may share that data with others without your consent:

{% <quote cite="[No One, Including Our Furry Friends, Will Be Safer in Ring's Surveillance Nightmare](https://www.eff.org/deeplinks/2026/02/no-one-including-our-furry-friends-will-be-safer-rings-surveillance-nightmare-0)">%}
The company has made law enforcement access a regular part of its business. As early as 2016, the company was courting police departments through free giveaways. The company provided law enforcement **warrantless access to people’s footage**, a practice they claimed to cut off in 2024. Not long after, though, the company established partnerships with major police companies Axon and Flock Safety to **facilitate the integration of Ring cameras into police intelligence networks**. The partnership allows law enforcement to again request Ring footage directly from users. This supplements the already wide-ranging apparatus of data and surveillance feeds now available to law enforcement.
{% </quote> %}

this partnership between Ring and Flock was [later canceled before launching](https://ring.com/blog/about-ring/ring-and-flock-cancel-partnership), with an announcement reassuring us that "Participation is always voluntary", and that police do not automatically receive access to footage.

[Ring's current "Law Enforcement Guidelines" support page](https://ring.com/support/articles/oi8t6/Learn-About-Ring-Law-Enforcement-Guidelines) notes that "Ring reserves the right to **respond immediately to urgent law enforcement requests** for information in cases involving imminent danger of death or serious physical injury to any person.", and that they may not even notify the account owner when "Ring believes that notice could result in danger or **could be counterproductive**".

**trusting an external service to handle your most intimate data** is the core problem. even if you trust a service today, that service [could be sold to another company you *don't* trust](https://www.sec.gov/Archives/edgar/data/1018724/000101872419000004/amzn-20181231x10k.htm) next week!

this meant that i wanted to store **all of my video data locally**. none of the video gets stored on a company's cloud storage service.

{{ <figure src="/img/petcam_nas.webp" caption="all of my data is in this box!" alt="photo of my NAS" /> }}

# picking frigate

to record and view my video data, i used open source [NVR (Network Video Recorder)](https://en.wikipedia.org/wiki/Network_video_recorder) software! the cameras are accessible on my local network via a protocol called [RTSP (Real-Time Streaming Protocol)](https://en.wikipedia.org/wiki/Real-Time_Streaming_Protocol). most NVRs support playback of recorded video, and some fancy implementations support motion-sensing and object detection!

i chose to use frigate as my NVR, which allows me to [view the cameras live](https://docs.frigate.video/usage/live), or to [stream recorded footage](https://docs.frigate.video/usage/review). frigate specializes in AI object detection and supports [external hardware for inference](https://docs.frigate.video/frigate/hardware#detectors), which is neat, but not something i was especially interested in.

(to be honest, i picked frigate because i thought the UI was prettier than [ZoneMinder](https://cloud.zoneminder.com/) and appeared simple to configure with docker-compose)

my NAS was already on [an authenticated and encrypted tailscale mesh network powered by wireguard](https://tailscale.com/learn/understanding-mesh-vpns), so if i can get the frigate web interface running there, i should be able to access it remotely from my laptop or phone. my life was much more annoying before tailscale: i used to set up these sort of wireguard networks by hand!

frigate recordings are normal mp4 files, indexed by date:
```bash
$ find /volume1/media/frigate/frigate/recordings -name '*.mp4' | head
/volume1/media/frigate/frigate/recordings/2026-08-15/00/camera_02/12.41.mp4
/volume1/media/frigate/frigate/recordings/2026-08-15/00/camera_02/12.51.mp4
/volume1/media/frigate/frigate/recordings/2026-08-15/00/camera_02/13.00.mp4
/volume1/media/frigate/frigate/recordings/2026-08-15/00/camera_02/13.10.mp4
/volume1/media/frigate/frigate/recordings/2026-08-15/00/camera_02/13.20.mp4
/volume1/media/frigate/frigate/recordings/2026-08-15/00/camera_02/13.30.mp4
/volume1/media/frigate/frigate/recordings/2026-08-15/00/camera_02/13.40.mp4
/volume1/media/frigate/frigate/recordings/2026-08-15/00/camera_02/13.51.mp4
/volume1/media/frigate/frigate/recordings/2026-08-15/00/camera_02/14.01.mp4
/volume1/media/frigate/frigate/recordings/2026-08-15/00/camera_02/14.11.mp4
```

each video (under my configuration) is about 10 seconds long:
```
Input #0, mov,mp4,m4a,3gp,3g2,mj2, from 'recordings/2026-08-15/00/camera_01/12.40.mp4':
  Metadata:
    major_brand     : isom
    minor_version   : 512
    compatible_brands: isomiso2avc1mp41
    creation_time   : 2026-08-15T00:12:40.000000Z
    title           : go2rtc/1.9.10
    encoder         : Lavf61.1.100
  Duration: 00:00:10.37, start: 0.000000, bitrate: 5745 kb/s
  Stream #0:0[0x1](und): Video: h264 (Main) (avc1 / 0x31637661), yuvj420p(pc, bt709, progressive), 1920x1080, 5743 kb/s, 5.79 fps, 25 tbr, 12288 tbn (default)
```

recording indefinitely would use a lot of space, so i have frigate configured to only record 3 days worth of footage:
```yaml
record:
  enabled: true
  continuous:
    days: 3
```

that covers recording video locally. to give frigate something to record, i needed to acquire some IP cameras that support RTSP!

# no camera botnets in my apartment

modern IP cameras are [IoT devices](https://en.wikipedia.org/wiki/Internet_of_things). they usually attempt to acquire IP addresses over DHCP, they host their own web interfaces, and they run their own proprietary firmware. firmware is code, and code can have vulnerabilities!

{% <quote cite="[A case of smart devices that compromise home cybersecurity](https://www.sciencedirect.com/science/article/pii/S0167404824005923)"> %}
The Internet of Things (IoT) is virtually omnipresent due to the growing number of devices that are computerized and connected. [..] In 2021, **IoT devices surpassed 13.8 billion and are projected to double by 2025** (Howarth, 2023).

This proliferation of devices results in an **extensive attack surface, significantly increasing the number of entry points for hackers** and thereby presenting security and privacy challenges for researchers and engineers. In particular, the **interconnected nature of IoT** consistently brings about substantial security issues that cannot be overlooked. It is common for IoT devices to be targeted by attackers, and this is often profitable due to the **frequently overlooked security measures**.
{% </quote> %}

to mitigate this risk, i placed my cameras on a *restricted network segment*, using my OpenWRT router's firewall to block communication to the manufacturer's servers.

this gives me peace of mind: not only are my devices blocked from phoning home (and potentially sending private information without my consent), i'm also protecting these devices from exploitation from malicious devices on my own network (which could include a friend's compromised device).

# powering the cameras

it's quite common to power cameras using an ethernet cable via [PoE (Power over Ethernet)](https://en.wikipedia.org/wiki/Power_over_Ethernet). i wanted to ensure each camera had a direct wired connection to my router anyway, so i already was planning to run some ethernet.

in order to send power over ethernet cables, you need a source that supports that power output. my router was not up to the task, so i needed to acquire a PoE-capable switch:

{{ <figure src="/img/petcam_omada_switch.webp" caption="omada 5-port gigabit easy managed switch with 4-port PoE+" alt="photo of powered omada switch" /> }}

this switch is [managed](https://en.wikipedia.org/wiki/Network_switch#Configuration_options) and runs a web interface! you can use it for troubleshooting PoE issues:

{{ <figure src="/img/petcam_omada_poe_status.webp" alt="screenshot of power status in omada switch web interface" /> }}

this also simplified network segmentation: OpenWRT will place every device connected to the switch (the IP cameras) into a restricted `camera` zone. the `camera` zone lacks WAN access, and all DHCP requests are assigned an IP in an isolated subnet.

while the switch does facilitate communication *between* cameras (which share a network segment), i didn't need that feature here. if i wanted to prevent communication between cameras on the switch, i could introduce VLANs per-camera, use port isolation on the switch, and i'd probably need to harden my router configuration in coordination as well. i chose not to do this, which kept the network topology simple to reason about.

# restricting communication

my lan gets a `192.168.1.1/24` subnet on the `br-lan` interface (254 IP addresses, `192.168.1.1` to `192.168.1.254`), with `192.168.1.1` belonging to the router:
``` 
config interface 'lan'
	option device 'br-lan'
	option proto 'static'
	list ipaddr '192.168.1.1/24'
	option ip6assign '60'
```

the cameras go on a separate `camera` interface, tied to a specific physical ethernet port (`lan5`), with a `192.168.40.1/24` subnet:
```
config interface 'camera'
	option proto 'static'
	option device 'lan5'
	list ipaddr '192.168.40.1/24'
	option multipath 'off'
```

{{ <figure src="/img/petcam_camera_zone.webp" caption="openWRT kernel logs" alt="screenshot of the camera interface kernel coming up in kernel logs" /> }}

we run DHCP for the `camera` zone so that IP addresses are automatically assigned:
```
config dhcp 'camera'
	option interface 'camera'
	option start '100'
	option limit '150'
	option leasetime '12h'
	option dhcpv4 'server'
```

i needed to add some explicit rules to allow `camera` zone devices to request IPs over DHCP:
```
config rule
	option src 'camera'
	option name 'Allow-DHCP-Camera-To-Router'
	list proto 'udp'
	option target 'ACCEPT'
	option src_port '68'
	option dest_port '67'
	option enabled '1'
```

we have explicit permission for `lan` zone hosts to access the internet:
```
config forwarding
	option src 'lan'
	option dest 'wan'
```

we do *not* have a similar rule for the `camera` zone, so the cameras cannot access `wan`.

my frigate NVR runs on my synology NAS, so i needed to give the NAS permission to reach out to the camera zone:
```
config rule
	option src 'lan'
	option dest 'camera'
	option name 'Allow-Synology-To-Cameras'
	list dest_ip '192.168.40.0/24'
	option target 'ACCEPT'
	list src_ip '192.168.1.228'
	option enabled '1'
```

i also added a similar `Allow-Mac-To-Camera`, so i could configure the cameras via their web interface, and test the RTSP streams directly.

# configuring the cameras

i needed to configure each IP camera with user accounts, main and substream camera settings, and NTP configuration:

{{ <figure src="/img/petcam_annke.webp" alt="screenshot of the ANNKE camera web interface " /> }}

i used my `admin` account to configure the camera, and created a reduced privileges `synology` account for frigate to connect with.

i muted the microphone; i don't want to accidentally record any conversations happening in my own home, and i remember what domino's meow sounds like.

because we disabled outbound internet access for these IP cameras, they were unable to set the time at boot! when running an NTP test, we can see that they fail to connect to `pool.ntp.org`:

{{ <figure src="/img/petcam_ntp_failure.webp" caption="pool.ntp.org fails because of our firewall rules" alt="screenshot of failed ntp connection using pool.ntp.org" /> }}

i run an NTP server on our OpenWRT router, so adding another `Allow-NTP-Camera-To-Router` firewall rule and changing our NTP server to `192.168.40.1` should work, after i made sure the NTP server was enabled in OpenWRT:

{{ <figure src="/img/petcam_ntp_success.webp" height="100" caption="`192.168.40.1` succeeds because of our `Allow-NTP-Camera-To-Router` rule" alt="screenshot of sucessful ntp connection using 192.168.40.1" /> }}

## main streams and substreams

this camera supports two simultaneous streams over RTSP, a *main stream*, and a *sub-stream*.

i chose to store my recordings at 1920x1080 at 6fps. domino is a very fast cat, but i think 6fps is fast enough to capture a glimpse of him at his zoomiest.

{{ <figure src="/img/petcam_domino_zoomies.webp" alt="a photograph of domino moving so fast that the camera struggles to capture it" /> }}

i chose to experiment with motion detection, with a 640x360 4fps substream. to configure this in frigate, we add two streams per camera:

```yaml

go2rtc:
  streams:
    camera_01_main:
      - rtsp://synology:{FRIGATE_CAMERA_01_PASSWORD}@192.168.40.223:554/Streaming/Channels/101
    camera_01_sub:
      - rtsp://synology:{FRIGATE_CAMERA_01_PASSWORD}@192.168.40.223:554/Streaming/Channels/102
    # camera_02_main: ...
    # camera_02_sub: ...
```

and we configure each camera with both streams (main for recording, sub for detection):
```yaml
cameras:
  camera_01:
    ffmpeg:
      inputs:
        - path: rtsp://127.0.0.1:8554/camera_01_main
          roles:
            - record
        - path: rtsp://127.0.0.1:8554/camera_01_sub
          roles:
            - detect
```

> [!CAUTION]
> i'm using RTSP to connect to my camera here, which is [unencrypted](https://security.stackexchange.com/a/279924)! anyone else on your network can [see the credentials](https://yurichev.com/blog/RTSP_auth/) that you're using (along with your video and audio), so use RTSPS for any serious setup!

i use the [free, open source, and cross-platform media player mpv](https://mpv.io/), which supports RTSP. we can view the cameras from our laptop at this point, using the `synology` user that we set up earlier, with a bit of nushell to break down each part:
```nushell
let camera = {
  user: "synology",
  password_cmd: ["pass", "show", "camera1/synology"],
  ip: "192.168.40.201",
  port: "554",
  streams: {
    main: "/Streaming/Channels/101",
    sub: "/Streaming/Channels/102"
  }
}

# username:password
let credentials = $"($camera.user):(run-external $camera.password_cmd)"
# ip:port
let endpoint = $"($camera.ip):($camera.port)"

mpv $"rtsp://($credentials)@($endpoint)/($camera.streams.main)"
```

{{ <figure src="/img/petcam_domino_rtsp.webp" alt="screenshot of mpv showing the cat domino sniffing a toy, with an origami structure in frame." /> }}

# accessing the web interface

getting `frigate.nas.djan.org` up and running was straightforward, with a bit of letsencrypt + nginx and docker-compose work:

```yaml
services:
  frigate:
    image: ghcr.io/blakeblackshear/frigate:stable
    container_name: frigate
    restart: unless-stopped
    devices:
      - /dev/dri:/dev/dri
    shm_size: "512mb"
    ports:
    - "8554:8554"
    environment:
      - FRIGATE_CAMERA_01_PASSWORD=${FRIGATE_CAMERA_01_PASSWORD}
      - FRIGATE_CAMERA_02_PASSWORD=${FRIGATE_CAMERA_02_PASSWORD}
    volumes:
      - ./config:/config
      - ./frigate:/media/frigate
      - /etc/localtime:/etc/localtime:ro
    tmpfs:
      - /tmp/cache:size=1g
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"  
```

 i registered `frigate.nas.djan.org` as an `A` record under my `djan.org` domain, which i manage with gandi: 

```bash
$ doggo frigate.nas.djan.org
NAME                   TYPE  CLASS  TTL     ADDRESS                       NAMESERVER
frigate.nas.djan.org.  A     IN     300s    100.107.193.63                192.168.1.1:53
djan.org.              SOA   IN     10800s  ns1.gandi.net.                192.168.1.1:53
                                            hostmaster.gandi.net.
                                            1796860800 10800 3600 604800
                                            10800
```

`100.107.193.63` is part of the [`100.64.0.0/10` Tailscale CGNAT](https://tailscale.com/docs/reference/reserved-ip-addresses). you can attempt to access this IP, but unless you're on my tailnet, you won't be able to access my NAS!

my routing tables take me through my tailnet:
```bash
$ tailscale status | grep 100.107.193.63
100.107.193.63   djan-nas               djanatyn@  linux    active; direct 192.168.1.228:41641, tx 60996 rx 23372

$ tailscale ping 100.107.193.63
pong from djan-nas (100.107.193.63) via 192.168.1.228:41641 in 3ms

$ route get frigate.nas.djan.org
   route to: djan-nas.tail37ea9.ts.net
destination: djan-nas.tail37ea9.ts.net
  interface: utun4
      flags: <UP,HOST,DONE,WASCLONED,IFSCOPE,IFREF>
 recvpipe  sendpipe  ssthresh  rtt,msec    rttvar  hopcount      mtu     expire
       0         0  48978342         4         1         0      1280         0

```

this traffic may traverse the [tailscale DERP servers](https://tailscale.com/docs/reference/derp-servers) when i travel, but will generally use a direct connection if available:

> Most connections between tailnet devices only use DERP servers to establish a direct connection to another tailnet device. But as a last resort, when other connection types aren't possible due to hard NAT, firewalls, or another reason, devices can communicate using a DERP server as a relay.

it certainly took a few hours of iterating through error messages, but i eventually reached a questionably stable, mostly functional DIY petcam i could access from my phone:

{{ <figure src="/img/petcam_frigate_running.webp" caption="browsing the petcam from my phone!" alt="a screenshot of an android browser visiting frigate in the browser, showing the hallway camera" /> }}

# help my NAS is crashing

after i had declared success, my SSH terminal on my NAS became alarmingly slow. `uptime` showed that my IO was out of control:
`09:23:35 up 1 day, 15:13,  2 users,  load average: 14.06, 9.18, 5.54 [IO: 13.89, 8.92, 5.18 CPU: 0.17, 0.25, 0.34]`
  
`top` indicated that there was 1.7GiB of RAM used, and 2GiB
 of swap consumed:
```
%Cpu(s):  4.7 us,  7.0 sy,  0.0 ni,  7.0 id, 81.4 wa,  0.0 hi,  0.0 si,  0.0 st
GiB Mem :    1.712 total,    0.107 free,    1.168 used,    0.438 buff/cache
GiB Swap:    3.029 total,    1.086 free,    1.943 used.    0.320 avail Mem
```

that looks like memory pressure causing excessive IO load due to swapping. this death spiral was familar, and i had known this day would come.

i didn't have enough RAM! 

i was running too many containers on this NAS, at least for the amount of resources that it had. 1.7GB was not nearly enough.

predictably, it kept getting worse:
`load average: 34.58, 37.92, 31.85 [IO: 34.03, 37.29, 31.16 CPU: 0.55, 0.62, 0.67]`

i was quite invested in running this `frigate` service on the NAS, and i knew the synology DS220+ has a memory slot for RAM.

i found a [friendly reddit thread](https://www.reddit.com/r/synology/comments/j91c9h/ds220_compatible_ram_thread/) discussing RAM that is compatible. the author said they had a good experience with [Crucial CT8G4SFS824A (DDR4, 2400 MT/s, PC4-19200, Single Rank x8, SODIMM, 260-Pin), 8GB](https://www.newegg.com/crucial-8gb-ddr4-2400-cas-latency-cl17-notebook-memory/p/N82E16820156163?item=9SIB3T1KSA7942), and it was in stock on newegg at the time, so i grabbed a stick.

this is neat, as synology only officially supports 6 GB of RAM maximum, putting 4GB in the slot. i was a bit nervous:

{{ <figure src="/img/petcam_synology_ram.webp" caption="shiny new RAM!" alt="photograph of a stick of RAM" /> }}

it took me a few reboots to get it properly seated:

{{ <figure src="/img/petcam_synology_ram_install.webp" caption="i think it's in there right" alt="photograph of the RAM inside the NAS" /> }}

i was so happy when it registered 9.6Gi of usable memory!

{{ <figure src="/img/petcam_synology_ram_terminal.webp" caption="yahoo!" alt="photograph of my terminal showing ram detected" /> }}

# testing out my system

i had a trip to NYC, so i set up my cameras, made sure frigate was running, told domino goodbye, and rode my bike in the early morning rain towards the amtrak station.

{{ <figure src="/img/petcam_bike_amtrak.webp" alt="picture of my bike at the amtrak train station" /> }}

i played mina the hollower on the train:

{{ <figure src="/img/petcam_mina.webp" alt="photograph of my laptop on the train playing mina the hollower" /> }}

the ride was calm.

{{ <figure src="/img/petcam_horseshoe_bend.webp" caption="the famous [horseshoe curve](https://en.wikipedia.org/wiki/Horseshoe_Curve_(Pennsylvania))" alt="photo of the horseshoe curve from the train" /> }}

my tailscale network stayed up, the cameras kept running, the NAS was mostly fine (albeit somewhat slow), and the memory was staying stable with no swapping.

i got to NYC safe, grabbed some [PLNT BURGER](https://www.plntburger.com/) on broadway, and made my way to my cozy hotel room:

{{ <figure src="/img/petcam_nyc_hotel.webp" alt="photograph of my bike in my small hotel room" /> }}

i checked my phone:

{{ <figure src="/img/petcam_nyc_pic.webp" alt="screenshot of domino sitting on safe and sound on frigate" /> }}

even as i write this, tears stream down my face just to know that he was safe. i think if you've ever had a pet go missing, you understand.

i love that cat so much.

---

# problems with my approach

## using plain `RTSP` instead of `RTSPS`

using unencrypted RTSP feels like a major issue with my current setup. it was trivial to capture the authorization headers being sent with a [`tshark`](https://www.wireshark.org/docs/man-pages/tshark.html) packet capture:
```bash
tshark -i en0 -f 'host 192.168.40.201' -w camera.pcap
tshark -r camera.pcap -Y rtsp -V -2 | less  
```
```wireshark
Real Time Streaming Protocol
    Request: TEARDOWN rtsp://192.168.40.201:554/Streaming/Channels/101/ RTSP/1.0\r\n
        Method: TEARDOWN
        URL: rtsp://192.168.40.201:554/Streaming/Channels/101/
    CSeq: 6
    User-Agent: libmpv\r\n
    Session: 98967539
    Authorization: Digest username="synology", realm="IP Camera(FU844)", nonce="<redacted>", uri="rtsp://192.168.40.201:554/Streaming/Channels/101/", response="<redacted>"\r\n
    \r\n
```

{{ <figure src="/img/petcam_wireshark.webp" alt="screenshot of wireshark packet capture" caption="uhoh that's me" /> }}

wireshark could decode RTP audio sent to my machine (good thing i muted the microphone!), and the RTSP Digest authentication response was visible, which can be used for offline password-cracking. the audio packets contained only silence.

i tried using [`hashcat`](https://hashcat.net/hashcat/) to crack my own password without any success (hooray?).

the packet capture above was performed on my own machine, when i was using `mpv` to connect to `rtsp`. i need to do more testing to determine whether it's possible to capture packets between my NAS and my IP camera from a *separate* device.

## maybe i should be using `OpenIPC`

there are alternative IP camera firmwares that are developed in the open, and you can sometimes replace your camera's existing firmware with it!

[`OpenIPC` seems like a strong candidate](https://openipc.org/) with an active community. it describes itself as "the open operating system for the machines that see".

i think it might have been a good idea to *start* with OpenIPC and a less expensive camera, instead of accepting the stock firmware that my IP camera comes with.

this seems great for my security posture as well. as time passes, more vulnerabilities are found, and i think it's likely that my camera has some juicy ones that would give a motivated attacker an opening. keeping my firmware (and the dependencies it contains) up to date with OpenIPC would give me peace.

## i'm not sure frigate is the best NVR for me

i get the feeling that frigate [expects you to buy some hardware for inference](https://docs.frigate.video/configuration/object_detectors), like a [google coral edge tpu](https://www.newegg.com/p/0ZR-008A-003D1). CPU detection is working fine for now, but i'd be curious what the zoneminder experience feels like, or if there's another NVR that might work for me. any ideas?
