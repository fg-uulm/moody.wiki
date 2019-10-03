- Login via ssh
- Use `raspi-config` to enable camera interface
- `sudo apt-get install motion -y` for motion software package
- Edit /etc/motion.conf accordingly

# Not only camera anymore, documenting all steps taken on the pi from here on:

- `sudo apt-get install nodejs npm node-semver` (node.js, npm, semantic versioning)

- `npm install --save gphoto2` (gphoto2 for particular node project)

- `sudo apt-get install mumble-server` (Mumble voice server)
- `sudo apt-get install ola` (OLA light control server)

- `sudo npm install pm2 -g` (PM2 process manager, because PM2 always makes life easier)

- `sudo npm install -g nodemon` (Nodemon for dev)

- `sudo apt-get install python3-pip`

- `pip3 install instax-api`

# Audio-Jack-Experiments (mumble is not suitable)

- `sudo apt-get --no-install-recommends install jackd2`

- `echo -n performance | sudo tee /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor` (disables CPU clock scaling)

`ffmpeg -ar 8000 -f alsa -i default:CARD=Mic -acodec mp2 -ac 1 -f rtp rtp://234.5.5.5:1234 2> /tmp/mylog.log &` (works for streaming to vlc, 500msec latency)