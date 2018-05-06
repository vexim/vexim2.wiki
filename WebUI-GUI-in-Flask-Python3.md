This Page contains Ideas about a new WebUI/GUI implementation in Flask/Python3.

# Requirements
- Flask/Python3
- Bootstrap
- Fontawesome

# Already implemented
- Full login support for Siteadmin, Postmaster and Users with a role System.
- Intelligent login: try first given login, then add domain from actual URI and try to strip subdomain parts (one by one)
- List-Views for Domains and Accounts.
- View for add/edit Alias Domain
- Enable/Disable for Domains and Accounts.
- Add/Edit Domain
- Add/Edit Local Account

# Wishlist
- Views for different kinds of accounts, add/edit accounts
- Flexible config system
- REST API

# Needed changes
- Add role field to `user` table
- Add enabled field to `domainalias` table

# Screenshots
## Domainlist
![Domainlist](https://github.com/runout-at/vexim2-2016/blob/runout-at-veximpy/veximpy/veximpy-domainlist.png)
## Accountlist
![Accountlist](https://github.com/runout-at/vexim2-2016/blob/runout-at-veximpy/veximpy/veximpy-accountlist.png)
## Add/edit domain
![Accountlist](https://github.com/runout-at/vexim2-2016/blob/runout-at-veximpy/veximpy/veximpy-domain_add.png)