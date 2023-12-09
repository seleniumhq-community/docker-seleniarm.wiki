The normal build process, the one that uses `make`, builds the images for all 3 supported platforms. Docker doesn't support building multi-architecture images locally and can only build and push them to a repository, such as Docker Hub.  In order to test locally, we'll build only for our platform, and we'll use the `build-locally.sh` script.

## Build the Base image

```
VERSION=4.16.0 bash build-locally.sh base_multi
```

