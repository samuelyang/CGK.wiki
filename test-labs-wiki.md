Adding an additional Hybris Instance
Create /app2  folder on the root where we will unzip the second Hybris installation.
sudo mkdir /app2
sudo chown appuser1:appadm /app2
cd /app2
for file in `ls /downloads/hybris*.zip`; do unzip $file ; done
Copy related files from your first node:
cd /app2/hybris/config
cp /apps/hybris/config/localextensions.xml .
cp /apps/hybris/config/local.properties .
cp -rf /apps/hybris/config/tomcat/conf/* tomcat/conf
cd /app2/hybris
mkdir data
cd data
cp -r /apps/hybris/data/* .
cp /apps/hybris/bin/platform/lib/dbdriver/mysql* /app2/hybris/bin/platform/lib/dbdriver
Resetting Tomcat Ports
Avoid any hardcoded ports in server.xml, so it is consistent across all nodes in the cluster. fortunately, current server.xml on each node has been using placeholder, and we will define the concrete values separately in local.properties. 