# Setup Globus Connect Personal on Lab Server

This allows for quick transfer of data between ARCH and the lab dataserver using data transfer nodes (DTN), which is the preferred method per the ARCH user guide. The steps where developed with consulation from ARCH sysadmin and Tony Pacilla. 


## Install Globus Connect Personal

* Connect to the data server

```
ssh [jhed]@10.99.95.227 #Replace [jhed] with your jhed
```

* In your home directory install Globus using the instructions found (here)[https://docs.globus.org/how-to/globus-connect-personal-linux/].
* Name the endpoint IsikLabServer-[the name of your folder in data1]
* Start the endpoint

```
cd globusconnectpersonal-x.y.z #Replace x.y.z with the installed version
./globusconnectpersonal -start
```


## Configure to access `data1`

By default, the endpoint will only be given access to your home directory on the server, but that is not where your data is stored. We need to edit the configuation file to allow access to data1.

* In your browser, navigate to the (Globus file manager)[https://app.globus.org/file-manager]
* Search to find the name of the endpoint that you just set up and connect

*This is going to make some configuration files that didn't exist previously so that you don't have to make them yourself*

* Stop Globus Connect Personal

```
./globusconnectpersonal -stop
```

* Add the `export` directory to the configuration files. More information can be found
(here)[https://docs.globus.org/how-to/globus-connect-personal-linux/#config-paths]

```
echo '/export/,0,1' >> ~/.globusonline/lta/config-paths
```

* Restart Globus Connect Personal

```
./globusconnectpersonal -start
```

* In the file manager in the browser, you should now be able to access your data in `/export/`
