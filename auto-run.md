# Buat service file
```
sudo nano /etc/systemd/system/expression-display.service
```
# isi dengan
```
[Unit]
Description=Expression Display Web Server
After=network.target mosquitto.service
[Service]
Type=simple
User=jetson
WorkingDirectory=/home/jetson/IntegrateSpeechExpression
ExecStart=/usr/bin/python3 -m http.server 8080
Restart=always
RestartSec=5
[Install]
WantedBy=multi-user.target
```
#lalu restart
```
sudo systemctl daemon-reload
sudo systemctl enable expression-display
sudo systemctl start expression-display
```

