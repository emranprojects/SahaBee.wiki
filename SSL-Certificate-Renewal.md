Sahabee currently uses [Let's Encrypt](https://letsencrypt.org/) for establishing a secure SSL connection.  
Let's Encrypt currently issues 3-month certificates as a free plan. So it's necessary to keep the certificates up to date every 3 months (or more frequently) by going through the renewal process.  
## Privilege
The renewal procedure needs access to DNS panel, which currently is just granted to Sahab IT Service Desk. To update DNS records, keep in touch with them.
## Renewal Procedure
Here are the steps to renew `sahabee.ir` certificates in production:
- Make sure the [certbot](https://certbot.eff.org/) is installed in your local machine.
- Run `sudo certbot certonly --preferred-challenges dns --manual` and keep going on with the interactive procedure.
  - Make sure you enter both `sahabee.ir` and `api.sahabee.ir` when requested.
- Certbot will ask you to add a specific TEXT record into the [DNS settings](https://npanel.arvancloud.com/cdn/sahabee.ir/dns) of `sahabee.ir`.
- After adding the record just continue the certbot procedure to finish out. The certbot will generate `fullchain.pem` and `privkey.pem` files alongside some other files.
- Update the [SSL_FULL_CHAIN_FILE](https://github.com/emranprojects/SahaBee/settings/secrets/actions/SSL_FULL_CHAIN) and [SSL_PRIVATE_KEY_FILE](https://github.com/emranprojects/SahaBee/settings/secrets/actions/SSL_PRIVATE_KEY) environment variables with the content of new `fullchain.pem` and `privkey.pem` files, respectively.
- Run the [Update SSL certs](https://github.com/emranprojects/SahaBee/actions/workflows/update_ssl_certs.yml) workflow. It will replace the new certificates at Nemo server.