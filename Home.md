###How to mount storage bucket on to the instance.
```
$ gcsfuse --implicit-dirs -o rw <bucket-name> <path/to/mount/point>
```
###How to unmount storage bucket.
```
$ fusermount -u <path/to/mount/point>
```
