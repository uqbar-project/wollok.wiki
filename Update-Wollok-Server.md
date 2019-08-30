# How to deploy a new version of the Wollok Server

* Connect by ssh to the production server using the deploy user.
```ssh -i "~/.ssh/deploy-ec2" deploy@ec2-52-43-212-35.us-west-2.compute.amazonaws.com```

  To do this you need ssh keys, please contact Pablo Tesone or Nicolás Passerini to obtain these keys.

* The installation is in `/var/wollok` 
```cd /var/wollok```

  This is the production server in port `8080`. 
  There is also a test server listening in port `9090` in the directory `/var/wollok2`.

* Kill the hava server process.

  You can look for it using `netstat -tulnp` | grep java`. 
  Or you can just `killall java` to kill both servers.

* Download the latest wollok product
```wget https://wollokserverrepo.s3-us-west-2.amazonaws.com/master/org.uqbar.project.wollok.launch-1.8.4-wdk.zip```

* Delete the `lib` directory. 
```rm -rf lib```

  > **Warning** do not delete the `bin` directory (see below).

* And unzip the product
```unzip org.uqbar.project.wollok.launch-1.8.4-wdk.zip```

* Then you can run the new server
```bin/server.sh```

  > **Warning:** the current product generation has a bug and does not include the bin directory. So the only way to run the server right now is to obtain it from elsewhere. If you just do not delete it, it can work using already existent files, otherwise you have to get the manually from the wollok repository.

* Test
If you hit `http://ec2-52-43-212-35.us-west-2.compute.amazonaws.com:8080/` with your browser you should see the updated version.
