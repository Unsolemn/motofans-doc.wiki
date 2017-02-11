###How to configure new Hugo static-generator instance.
1. Create instance
1. Install docker
1. Add user into the docker groups
1. Install bash-hugo-runner
1. Create new site with Hugo
1. Mount content storage bucket
1. Mount public storage bucket
1. Run hugo-server

###How to mount storage bucket on to the instance.
```
$ gcsfuse --implicit-dirs -o rw <bucket-name> <path/to/mount/point>
```
###How to unmount storage bucket.
```
$ fusermount -u <path/to/mount/point>
```
###How to transfer file to the bucket with gsutil.
```
$ gsutil -m cp -r dir gs://my-bucket
```
###How to set write permissions for bucket recursively.
```

```