### Manjaro not showing default themes ?

Run following commands to reset to default Manjaro look.

```
cp -r /etc/skel/.config/xfce4/panel $HOME/.config/xfce4/panel

cp /etc/skel/.config/xfce4/xfconf/xfce-perchannel-xml/xfce4-panel.xml $HOME/.config/xfce4/xfconf/xfce-perchannel-xml/xfce4-panel.xml
```

### File permission errors ?
Run following commands to fix file permission errors
```
chmod -R 755 /bin /boot /etc/ /home /lib /mnt /opt /run /sbin /srv /usr /var

chmod -R 1777 /tmp
chmod -R 555 /sys
chmod -R 700 /root
```

### Not able to run sudo commands ?
```
chown manjaro:manjaro /usr/bin/sudo && chmod 4755 /usr/bin/sudo
```

### vncserver not connecting ?
May be vncserver not closed successfully, run following to stop vncserver
```
vncserver-stop
```

If above commands didn't work then do it manually 
```
vncserver -list
vncserver -kill :1
```

Change `:1` to `:2` , `:3` if there in process listed in `-list`

Then finally start vncserver
```
vncserver 
```