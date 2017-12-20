# Installation
For the current Scenario, we will use the Docker-Container as it's easy to setup.
## PreRequisites
* Windows 10 (>1703) or Server 2016 with the "Container" feature installed
* Docker
* Internet connection to download the docker image
* Directory to store the Redis-Database and configuration Files ("D:\jaindb" in my examples)

## Setup
Get the latest Version of the jaindb image:
```
docker pull zanderr/jaindb
```

The Docker-Variable "localURL" must point to the public URL of the published container (internal Port TCP:5000). In my example, I will publish the internal Port TCP:5000 to the public Port TCP:5000, so the URl is my IP of the host on port 5000.  
If you want to [query](https://github.com/uglide/RedisDesktopManager) the Redis- DB, you should publish Port 6379 as well.  

Finally, let's redirect the internal path /app/wwwroot to an external directory d:\jaindb. This will redirect all important data to a directory on the host so we can rebuild the conatiner without loosing data...!

Configure and run the container:
```
docker run --name jaindb -d -e "localURL=http://192.168.2.146:5000" -p 5000:5000/tcp -p 6379:6379/tcp -v d:/jaindb:/app/wwwroot zanderr/jaindb
```