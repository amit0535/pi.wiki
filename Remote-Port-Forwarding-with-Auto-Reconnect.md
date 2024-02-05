Systemd is ideally suited for this.

Create a service file /etc/systemd/system/sshtunnel.service containing:

`[Unit]`
`Description=SSH Tunnel`
`After=network.target`

`[Service]`
`Restart=always`
`RestartSec=20`
`User=sshtunnel`
`ExecStart=/bin/ssh -NT -o ServerAliveInterval=60 -L 5900:localhost:5900 user@otherserver`

`[Install]`
`WantedBy=multi-user.target`
(Modify the ssh command to suit)

this will run as user sshtunnel so make sure that user exists first
issue systemctl enable sshtunnel to set it to start at boot time
issue systemctl start sshtunnel to start immediately