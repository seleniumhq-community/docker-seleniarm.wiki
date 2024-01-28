Before running tests on the CI server, we can test images locally to make sure complicated merges from upstream have been successful:

```
cd tests
SKIP_BUILD=true NAMESPACE=seleniarm VERSION=4.16.1-20231230 sh bootstrap.sh NodeChromium
SKIP_BUILD=true NAMESPACE=seleniarm VERSION=4.16.1-20231230 sh bootstrap.sh NodeFirefox
SKIP_BUILD=true NAMESPACE=seleniarm VERSION=4.16.1-20231230 sh bootstrap.sh StandaloneChromium
SKIP_BUILD=true NAMESPACE=seleniarm VERSION=4.16.1-20231230 sh bootstrap.sh StandaloneFirefox
```

SKIP_BUILD - The tests in the docker-seleniarm repository cannot rebuild the images, so we skip this step.
NAMESPACE - Default is selenium, so we replace with seleniarm.