### Steps

- ssh <user>@run.demo.haus
- sudo su
- certbot certonly --manual --preferred-challenges=dns --email webteam@canonical.com --server https://acme-v02.api.letsencrypt.org/directory --agree-tos -d *.run.demo.haus

- Connect to digital ocean and update value for in the DNS zone for _acmechallenge.run.demo.haus with the key provided by the script
- sudo systemctl restart apache2