https://certbot.eff.org/

https://certbot.eff.org/lets-encrypt/debianstretch-apache

For Ubuntu 16.04 LTS
```
 sudo apt-get update
 sudo apt-get install software-properties-common
 sudo add-apt-repository ppa:certbot/certbot -y
 sudo apt-get update
 sudo apt-get install python-certbot-apache -y
 sudo certbot --apache run -d guo.place --register-unsafely-without-email --agree-tos -n
```
If running out of rate, try with "--staging" parameter for certbot with a root certificate that is not present in browser.

# get the current machine's external IP address:
  `curl http://api.ipify.org` or `curl http://api.ipify.org?format=json`
# update the godaddy DNS record:
   `curl -X PATCH https://api.godaddy.com/v1/domains/{domainname}/records   -H 'Authorization: sso-key key:secret'   -H 'Content-Type: application/json'   --data '[{"type": "A","name": "@","data": "192.1.2.13","ttl": 3600}]'`