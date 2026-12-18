
Run the interactive config:
```
! rclone config
```

Type that in the prompt — it needs interactive input (browser OAuth) so it's best run directly by you. When it asks:

  1. n for new remote
  2. Name — pick something like onedrive
  3. Storage type — choose Microsoft OneDrive (number will vary, search the list)
  4. client_id / client_secret — leave blank (uses rclone's defaults)
  5. region — pick Microsoft Cloud Global (unless your company uses a national cloud)
  6. Edit advanced config — No
  7. Auto config — Yes (opens browser for login)
  8. Sign in with your corporate account in the browser
  9. Choose OneDrive Business or Personal depending on your account
  10. Confirm the drive it finds

Then if that worked you can set it to auto mount on login with something like this
```
systemctl --user daemon-reload && systemctl --user enable --now rclone-onedrive.service
```

Once done, test it works:
```
rclone ls onedrive: --max-depth 1
```

Then to mount: 
```
mkdir -p ~/OneDrive
```

  rclone mount onedrive:
```
~/OneDrive --vfs-cache-mode full
```


```
● Write(/home/joseph-testa/.config/systemd/user/rclone-onedrive.service)  
  ⎿  Wrote 15 lines to /home/joseph-testa/.config/systemd/user/rclone-onedrive.service
  
1 [Unit]  
2 Description=Mount OneDrive via rclone  
3 After=network-online.target  
4 Wants=network-online.target  
5  
6 [Service]  
7 Type=notify  
8 ExecStartPre=/bin/mkdir -p %h/Documents/OneDrive  
9 ExecStart=/usr/bin/rclone mount GS-OneDrive: %h/Documents/OneDrive --vfs-cache-mode full  
10 ExecStop=/bin/fusermount -u %h/Documents/OneDrive  
11 Restart=on-failure  
12 RestartSec=10  
13  
14 [Install]  
15 WantedBy=default.target
```
