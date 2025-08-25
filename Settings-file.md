A file called settings.yml has the following format

```
---
url: 'git@github.com:iosonoumberto/cpce_multiarea.git'

usr: 'root'

pass: 'Embe1mpls'

devices:

    - name: 'r1'

      ip: '10.49.161.194'

    - name: 'r2'

      ip: '10.49.162.165'
```

File is in YAML format and contains the following info used by the script to work properly:
* url: url of a valid existing repo in your github account
* usr: username to login into devices
* pass: username password
* devices: a list of devices in our network. For each device we set a name and the IP address