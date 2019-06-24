<!--
Copyright (c) 2019, Rodrigo Gomes
Distributed under the terms of the MIT License.
The full license is in the file LICENSE, distributed with this software.
Created on Jun 24, 2019

@author: @alckanso
@author: @rodgomesc
-->

# Add aucc to run on System Startup in 3 steps

### step 1:

go to `/etc/systemd/system` and create a `aucc.service`

```bash
cd /etc/systemd/system/ && vi aucc.service
```

### step 2:

press i to enter in vim edit mode and paste folow:

```bash
[Unit]
Description=Avell Keyboard Configuration
[Service]
Type=oneshot
ExecStart=/usr/local/bin/aucc -c red -b 1
[Install]
WantedBy=multi-user.target
```

to write and save the content press `ESC` and hold `Shift+zz`

`aucc -c red -b 1` is a example, for more options about customize colors, brightness and styles, folow [Usage](https://github.com/rodgomesc/avell-unofficial-control-center#usage) Instructions

### step 3:

give permissions enable service and put it to work:

```bash
chmod 755 aucc.service # give permissions
systemctl enable aucc.service # enable service
systemctl daemon-reload # reload daemon for apply changes
systemctl start aucc.service # start service
systemctl status aucc.service #check status
```

reboot and enjoy :)

if you want to change something in service file dont forgot to reload the daemon and restart service:

```bash
systemctl daemon-reload
systemctl restart aucc.service
```
