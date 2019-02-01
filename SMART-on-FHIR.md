_**WORK IN PROGRESS - DO NOT REFER TO THIS PAGE - DOCUMENTATION BOUND FOR ES 1.8**_

This page describes the usage of the [SMART on FHIR](http://docs.smarthealthit.org/) stack provided by ES.
A correctly [set-up](https://github.com/elexis/elexis-server/wiki/Installation-and-setup) ES is required.

<!-- TOC -->

- [Basics](#basics)
- [Usage](#usage)
    - [Preparing an Elexis user for web access](#preparing-an-elexis-user-for-web-access)
    - [Configuring an OAuth2 client](#configuring-an-oauth2-client)
- [Sample apps](#sample-apps)
- [Remarks](#remarks)
    - [OAuth2 client registration](#oauth2-client-registration)
    - [Demo mode login](#demo-mode-login)
    - [Deactivating the security filter](#deactivating-the-security-filter)

<!-- /TOC -->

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

## Configuring an OAuth2 client

An OAuth2 client can be either dynamically registered, or manually added via the `/openid` web interface. 

![OpenID Client Registraiont](images/openIdUserAddClient.png "OpenID User Client Registration") 

In order to use the SMART-on-FHIR api the OAuth2 client has to have the `fhir` scope being set.

# Sample apps

See [elexis-server-apps](https://github.com/elexis/elexis-server-apps) for available apps.

# Remarks 

## OAuth2 client registration

Only the administrator user is capable of specifically defining a clientId. If a normal user registers a client, the clientId will be assigned by the server and
hence has to be replaced in the resp. app for proper authentication.

## Demo mode login

2-Factor-Authentication is mandatory for remote logins. We currently support [TOTP](https://en.wikipedia.org/wiki/Time-based_One-time_Password_algorithm "Time-based_One-time_Password_algorithm") as a means for the second token. 

The default demo db users token secret for the `Administrator` user (with password `admin`) is `5JFB6PABMNHTSKFX`  

![TOTP QR Code for Administrator](images/demoDbAdministrator2FAQR.png "TOTP QR Code for Administrator")  

and `67BKANUG7EZAUS4A` for the `test` user. 

![TOTP QR Code for Test user](images/demoDBUserTest2FAQR.png "TOTP QR Code for Test user")  

The QR codes are to be used in applications like _Google Authenticator (for IOS and Android)_ (please search for them).

## Deactivating the security filter

It is possible to de-activate the web security layer altogether. This can be done by providing the `-Ddisable.web.security=true` parameter to ES.
To use this flag in docker, append ` -e DISABLE_WEB_SECURITY='true'` to the run arguments.

> ⚠️ Enabling this "feature" leaves your system completely open to any access. Perform due diligence enabling it. 