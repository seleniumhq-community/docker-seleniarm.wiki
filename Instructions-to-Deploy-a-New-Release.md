This documentation is intended for maintainers in order to sync changes from upstream and then deploy a new release.

## Initial Setup

- Make sure docker-seleniarm is cloned

```
git clone https://github.com/SeleniumHQ-community/docker-seleniarm.git
```

- Add the docker-selenium upstream repo as a remote

```
git remote add upstream https://github.com/SeleniumHQ/docker-selenium.git
```

Once this is done, you won't need to do this again, unless you delete the workspace completely and do a fresh clone. Once the remote is added, it will remain added. Verify the remote is added with the following command, and you should see the following output:

```
$ git remote -v
origin	git@github.com:seleniumhq-community/docker-seleniarm.git (fetch)
origin	git@github.com:seleniumhq-community/docker-seleniarm.git (push)
upstream	https://github.com/SeleniumHQ/docker-selenium.git (fetch)
upstream	https://github.com/SeleniumHQ/docker-selenium.git (push)
```

## Sync from upstream

- Before pulling from upstream, make sure the working copy is up to date from the fork:

```
git pull
```

- Create a temporary branch to pull upstream changes into:

```
git checkout -b tmp
```

- Pull the upstream changes

```
git pull upstream trunk
```


- Now, pull changes from the upstream repo

```
git pull upstream tmp
```

- Resolve any conflicts using `git add`

- Commit the changes and push

```
git commit -am "Merging from upstream"
git push origin tmp
```

