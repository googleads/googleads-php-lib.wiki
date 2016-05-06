> **For experimental branch ONLY**

> This documentation only applies if you're using the Google Ads API PHP Client Library (BETA)
> from the experimental branch. If you're not, please see the stable version's [README instead](https://github.com/googleads/googleads-php-lib/blob/master/README.md#getting-started).

This guide will walk you through how to setup OAuth2 for API access using your own credentials using [server to server flow](https://developers.google.com/identity/protocols/OAuth2#serviceaccount). These steps only need to be done once, unless you revoke or delete your OAuth2 credentials.

### Step 1 - Creating OAuth2 credentials

Follow the steps for the product you're using to generate a **service account with a JSON key file**, then come back to this page.

> If you're an AdWords user, please note that this flow requires a [Google Apps Domain](https://apps.google.com).

* [AdWords](https://devsite.googleplex.com/adwords/api/docs/guides/authentication#setting_up_service_account_access)
* [DFP](https://developers.google.com/doubleclick-publishers/docs/authentication#service)

### Step 2 - Setting up the client library

Under the **[OAUTH2]** section of your **adsapi_php.ini** file, insert the path to your JSON key file and set the scope for the ads API you're accessing.

```
jsonKeyFilePath = "****"
scopes = "****"
```