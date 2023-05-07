Send to Telegram plugin
-----------------------

```
~# send2telegram.sh -h
Usage: /usr/sbin/send2telegram.sh [-t token] [-c channel] [-m message] [-p photo] [-s] [-b] [-v] [-h]
  -t token    Telegram bot token. See https://t.me/botfather if you need one.
  -c channel  Telegram channel ID. See https://gist.github.com/mraaroncruz/e76d19f7d61d59419002db54030ebe35
  -m message  Message text.
  -p photo    Path to photo file.
    -i          Send inline.
    -a          Send as attachment.
  -s          Disable notification.
  -v          Verbose output.
  -h          Show this help.
```

### Send a text message:
```
send2telegram.sh -m "text of the message"
```
![Screenshot from 2023-05-07 02-00-36](https://user-images.githubusercontent.com/37488/236660572-afe89f93-b280-49a8-b534-fe3fb725cb1d.png)

### Send a snapshot as inline photo:
```
send2telegram.sh -i
```
![Screenshot from 2023-05-07 02-02-39](https://user-images.githubusercontent.com/37488/236660605-8821d63a-d975-40c7-987c-652c7ddb64ab.png)

### Send a snapshot as file attachment:
```
send2telegram.sh -a
```
![Screenshot from 2023-05-07 02-03-19](https://user-images.githubusercontent.com/37488/236660626-3b95a39e-8115-4ce2-b0f9-7aa86e962eb1.png)

### Send an image as inline photo:
```
send2telegram.sh -a -p /path/to/image/aaa.jpg
```
![Screenshot from 2023-05-07 02-04-06](https://user-images.githubusercontent.com/37488/236660699-3580d139-8e93-4c0d-a60c-ed78265b87bf.png)

### Send an image as file attachment:
```
send2telegram.sh -i -p /path/to/image/aaa.jpg
```
![Screenshot from 2023-05-07 02-04-23](https://user-images.githubusercontent.com/37488/236660702-1bd2f491-1f24-4dbd-a0bf-b655063ad6b3.png)

### Send an image as inline photo with a message:
```
send2telegram.sh -i -p /path/to/image/aaa.jpg -m "multiword test message"
```
![Screenshot from 2023-05-07 02-06-15](https://user-images.githubusercontent.com/37488/236660736-2b76f474-f388-432c-b556-3f2f64159c4c.png)

### Send an image as file attachment with a message:
```
send2telegram.sh -a -p /path/to/image/aaa.jpg -m "multiword test message"
```
![Screenshot from 2023-05-07 02-05-59](https://user-images.githubusercontent.com/37488/236660733-ec616a2b-778d-4f04-bb19-57937960040f.png)
