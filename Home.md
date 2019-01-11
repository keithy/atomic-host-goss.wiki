### Example Spec
```
service:
  sshd:
    # required attributes
    enabled: true
    running: true
port:
  tcp:22:
    listening: true 

# checking installed packages is not yet working on rpm-ostree/atomic-host
# docker-compose is not installed as standard - layered in
command:
  docker-compose --version:
    exit-status: 0
    stdout:
    - docker-compose version 1.  
```
