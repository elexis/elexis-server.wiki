_**WORK IN PROGRESS - DO NOT REFER TO THIS PAGE - DOCUMENTATION BOUND FOR ES 1.6**_

This page describes the usage of the [SMART on FHIR](http://docs.smarthealthit.org/) stack provided by ES.
A correctly [set-up](https://github.com/elexis/elexis-server/wiki/Installation-and-setup) ES is required.

# Basics

The SMART-on-FHIR API, available at the `/fhir` location of the server, requires authentication to be accessed.
The authentication system being used is OAuth2, as specified by the SMART on FHIR stack.

# Usage

Accessing the API requires an Elexis user with the proper rights, and an OAuth2 client with the proper scopes.

## Preparing an Elexis user for web access

To configure a user for ES SMART-on-FHIR web access, he has to own the `fhir` role. This role is currently
not part of the default Elexis installation, and hence has to be manually created, and subsequently assigned
to the respective user. 

Please refer to the [Elexis documentation on roles and rights](https://wiki.elexis.info/Ch.elexis.core.ui.feature.feature.group#Benutzer.2C_Rollen_und_Rechte) for resp. details.

## Configuring an OAuth client


# Sample apps

See [elexis-server-apps](https://github.com/elexis/elexis-server-apps) for available apps.


## Patient list


https://bitbucket.org/hspconsortium/patient-data-manager

1. Clone git location
2. Add server location to src/launch.html
3. Get dynamic registration manifest `wget http://localhost:8096/.well-known/smart/manifest.json`
4. Register app `curl -X POST --header "Content-Type:application/json" -d @manifest.json http://localhost:8380/openid/register`
5. Overwrite client_id
6. Add fhir scope to client

--> Requires launch / patient selector

