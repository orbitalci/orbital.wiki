
Add the following environment variables to your .bash_profile:  
```
export ADMIN_HOST=10.1.72.229
export ADMIN_PORT=31000
```

If your operating system is windows, the output from the client will be colorless. If you are a mac/linux user and wish to disable the colorized output, you can set the environment variable `NO_COLOR`

The ocelot client can be downloaded here: 

[**Mac**](https://s3-us-west-2.amazonaws.com/ocelotty/mac-ocelot.zip), [**Windows**](https://s3-us-west-2.amazonaws.com/ocelotty/windows-ocelot.zip), [**Linux**](https://s3-us-west-2.amazonaws.com/ocelotty/linux-ocelot.zip)

Then unzip, and move the ocelot binary to `/usr/local/bin`

#### homebrew

If you are on a mac and use `brew`, there is a tap for the ocelot client. 

```bash
 $ brew tap shankj3/ocelot
 ==> Tapping shankj3/ocelot
 Cloning into '/usr/local/Homebrew/Library/Taps/shankj3/homebrew-ocelot'...
 remote: Counting objects: 4, done.
 remote: Compressing objects: 100% (4/4), done.
 remote: Total 4 (delta 0), reused 2 (delta 0), pack-reused 0
 Unpacking objects: 100% (4/4), done.
 Tapped 1 formula (29 files, 68.8KB)
 $ brew install ocelot
 ==> Installing ocelot from shankj3/ocelot
 ==> Downloading https://s3-us-west-2.amazonaws.com/ocelotty/mac-ocelot-0.4.2.zip
 Already downloaded: /Users/jesseshank/Library/Caches/Homebrew/ocelot-0.4.2.zip
    /usr/local/Cellar/ocelot/0.4.2: 3 files, 26.2MB, built in 1 second
```

After the initial download, you can run update the ocelot client with `brew upgrade ocelot`

