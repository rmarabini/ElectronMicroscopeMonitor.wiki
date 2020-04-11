## Get started with InfluxDB
### INSTALL

https://computingforgeeks.com/install-influxdb-on-ubuntu-18-04-and-debian-9
https://diyprojects.io/influxdb-tutorial-installation-ubuntu-16-04-lts/#.Xdm0GllKhpg

*  curl -sL https://repos.influxdata.com/influxdb.key | sudo apt-key add -
*  source /etc/lsb-release
*  echo "deb https://repos.influxdata.com/${DISTRIB_ID,,} ${DISTRIB_CODENAME} stable" | sudo tee /etc/apt/sources.list.d/influxdb.list
*  sudo apt-get install -y influxdb
*  sudo systemctl enable --now influxdb
*  sudo systemctl is-enabled influxdb
*  systemctl status influxdb
*  sudo apt-get install ufw
*  sudo ufw enable
*  sudo ufw allow 8086/tcp
*  sudo ufw allow ssh
*  sudo ufw status verbose
*  sudo vim /etc/influxdb/influxdb.conf 
*  curl -XPOST "http://localhost:8086/query" --data-urlencode "q=CREATE USER raspberry WITH PASSWORD 'temperature' WITH ALL PRIVILEGES"

USE
https://docs.influxdata.com/influxdb/v1.7/introduction/getting-started/

USE WITH PYTHON
https://www.influxdata.com/blog/getting-started-python-influxdb/

>>> client.query('SELECT "duration" FROM "pyexample"."autogen"."brushEvents" WHERE "user" = \'Carol\'')
ResultSet({'('brushEvents', None)': [{'time': '2018-03-28T08:01:00Z', 'duration': 127}, {'time': '2018-03-29T08:04:00Z', 'duration': 132}, {'time': '2018-03-30T08:02:00Z', 'duration': 129}]})

GRAFANA (https://grafana.com/docs/grafana/latest/installation/debian/)
 sudo apt-get install -y software-properties-common wget
 sudo add-apt-repository "deb https://packages.grafana.com/oss/deb stable main"
 wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
 sudo apt-get update
 sudo apt-get install grafana

set https: 
First create certificate 

cd /etc/grafana
openssl genrsa -out grafana.key 2048
openssl req -new -key grafana.key -out grafana.csr
openssl x509 -req -days 365 -in grafana.csr -signkey grafana.key -out grafana.crt
Set the certificate, key file ownership, and permissions so that they are accessible to Grafana.
chown ams:hadoop grafana.crt
chown ams:hadoop grafana.key
chmod 400 grafana.crt 
chmod 400 grafana.key

Then edit  grafana.ini

`#################################### Server ####################################`
`[server]`
`# Protocol (http or https)`
`protocol = https`

`# The ip address to bind to, empty will bind to all interfaces`
`http_addr = 0.0.0.0`

`# The http port  to use`
`http_port = 3000`

`# The public facing domain name used to access grafana from a browser`
`;domain = localhost`

`# Redirect to correct domain if host header does not match domain`
`# Prevents DNS rebinding attacks`
`;enforce_domain = false`

`# The full public facing url`
`;root_url = %(protocol)s://%(domain)s:%(http_port)s/`

`# Log web requests`
`;router_logging = false`

`# the path relative working path`
`;static_root_path = public`

`# enable gzip`
`;enable_gzip = false`

`# https certs & key file`
`cert_file = /etc/grafana/grafana.cer`
`cert_key = /etc/grafana/grafana.key`

 `sudo /bin/systemctl daemon-reload`
 `sudo /bin/systemctl enable grafana-server`
`### You can start grafana-server by executing`
 `sudo /bin/systemctl restart grafana-server`

 Default username is admin and default password is admin. 
When you log in for the first time you will be asked to 
change your password.
