# OpenLDAP + phpLDAPadmin Docker Project

## Overview

This project provides a ready-to-use Docker Compose setup for running an [OpenLDAP](https://www.openldap.org/) server with [phpLDAPadmin](https://www.phpldapadmin.org/) as a web-based LDAP administration tool. It includes:
- Persistent LDAP data and configuration
- Customizable LDIF bootstrap data
- Easy management via phpLDAPadmin

## Directory Structure

```
├── docker-compose.yml         # Docker Compose configuration
├── .gitignore                # Git ignored files and folders
├── ldap_data/                # Persistent LDAP database files (volume)
├── ldap_config/              # Persistent LDAP configuration files (volume)
├── ldif/                     # Custom LDIF files for bootstrapping data
│   └── acmecorp.ldif         # Example LDIF: OUs, users, groups
```

## Services

- **openldap**: LDAP server (osixia/openldap:1.5.0)
- **ldap-admin**: phpLDAPadmin web UI (osixia/phpldapadmin:0.9.0)

## Getting Started

### 1. Clone the Repository
```bash
git clone <this-repo-url>
cd <repo-directory>
```

### 2. Create a `.env` File
Create a `.env` file in the project root with the following variables:

```
PROJECT_NAME=ldap
LDAP_ORGANISATION=Acme Corp
LDAP_DOMAIN=acmecorp.com
LDAP_ADMIN_PASSWORD=adminpassword
LDAP_CONFIG_PASSWORD=configpassword
LDAP_READONLY_USER=true
LDAP_READONLY_USER_USERNAME=readonly
LDAP_READONLY_USER_PASSWORD=readonlypassword
```

### 3. Start the Services
```bash
docker compose up -d
```

### 4. Access phpLDAPadmin
- URL: [http://localhost:8080](http://localhost:8080)
- Login DN: `cn=admin,dc=acmecorp,dc=com` (or as per your `.env`)
- Password: as set in `LDAP_ADMIN_PASSWORD`

### 5. Stopping the Services
```bash
docker compose down
```

## Customizing LDIF Data
- Place your `.ldif` files in the `ldif/` directory.
- Example (`ldif/acmecorp.ldif`):

```
# Create organizational units
dn: ou=users,dc=acmecorp,dc=com
objectClass: organizationalUnit
ou: users

dn: ou=groups,dc=acmecorp,dc=com
objectClass: organizationalUnit
ou: groups

# Users
dn: uid=admin,ou=users,dc=acmecorp,dc=com
objectClass: inetOrgPerson
objectClass: posixAccount
objectClass: shadowAccount
uid: admin
sn: Admin
givenName: Admin
cn: Admin
displayName: Admin
uidNumber: 10001
gidNumber: 10001
userPassword: changeme
gecos: Admin
loginShell: /bin/bash
homeDirectory: /home/admin
mail: admin@acmecorp.com

# Groups
dn: cn=admins,ou=groups,dc=acmecorp,dc=com
objectClass: groupOfNames
cn: admins
description: Administrators Group
member: uid=admin,ou=users,dc=acmecorp,dc=com
```

## Volumes & Persistence
- `ldap_data/`: Persists LDAP database files
- `ldap_config/`: Persists LDAP configuration
- Both are gitignored by default

## Ports
- **389**: LDAP
- **636**: LDAPS
- **8080**: phpLDAPadmin web UI

## Notes
- Default credentials and domain are set via `.env` file.
- You can add more LDIF files to `ldif/` for custom bootstrap data.
- For production, change all default passwords and consider enabling HTTPS for phpLDAPadmin.

## References
- [osixia/openldap Docker Hub](https://hub.docker.com/r/osixia/openldap)
- [osixia/phpldapadmin Docker Hub](https://hub.docker.com/r/osixia/phpldapadmin)
- [OpenLDAP Documentation](https://www.openldap.org/doc/)
- [phpLDAPadmin Documentation](https://phpldapadmin.sourceforge.net/wiki/index.php/Main_Page)