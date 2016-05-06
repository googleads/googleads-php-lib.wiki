> **For experimental branch ONLY**

> This documentation only applies if you're using the Google Ads API PHP Client Library (BETA)
> from the experimental branch. If you're not, please see the stable version's [README instead](https://github.com/googleads/googleads-php-lib/blob/master/README.md#getting-started).

This guide will walk you through how to setup OAuth2 for API access on behalf of your clients using [web flow](https://developers.google.com/identity/protocols/OAuth2#webserver).

### Step 1 - Creating OAuth2 credentials

Follow the steps for the product you're using to generate a **client ID and secret**, then come back to this page.

* [AdWords](https://developers.google.com/adwords/api/docs/guides/authentication#webapp)
* [DFP](https://developers.google.com/doubleclick-publishers/docs/authentication#webapp)

### Step 2 - Setting up the client library

The following is an example of web application code using a single PHP file that shows how to ask a user for their permission for your application to access their AdWords or DFP account on their behalf. This client library uses the [Google Auth library](https://github.com/google/google-auth-library-php) to handle OAuth2.

1. First, create an `OAuth2` instance. You will need to fill in the **redirectUri**, **clientId**, and **clientSecret** you created in Step 1 above, as well as the OAuth2 scope of the ads API you're using.

  ```php
  use Google\Auth\OAuth2;

  session_start();

  $oauth2 = new OAuth2([
      'authorizationUri' => 'https://accounts.google.com/o/oauth2/v2/auth',
      'tokenCredentialUri' => 'https://www.googleapis.com/oauth2/v4/token',
      'redirectUri' => '****',
      'clientId' => '****',
      'clientSecret' => '****',
      'scope' => '****'
  ]);
  ```

1. Direct the user to a consent screen where they can authorize your app.

  ```php
  if (!isset($_GET['code'])) {
    // Create a 'state' token to prevent request forgery.
    // Store it in the session for later validation.
    $oauth2->setState(sha1(openssl_random_pseudo_bytes(1024)));
    $_SESSION['oauth2state'] = $oauth2->getState();

    // Redirect the user to the authorization URL.
    $config = [
      // Set to 'offline' if you require offline access.
      'access_type' => 'online'
    ];
    header('Location: ' . $oauth2->buildFullAuthorizationUri($config));
    exit;
  }
  ```

  ![Consent screen allow](https://developers.google.com/ads/images/oauth2-consent-allow.png)

1. Assuming you've set the **redirectUri** to come back to this same page, first validate the state, and then use the authorization code to get an access token (and a refresh token if you requested offline access).

  ```php
  // Check given state against previously stored one to mitigate CSRF attack.
  } elseif (empty($_GET['state'])
      || ($_GET['state'] !== $_SESSION['oauth2state'])) {
    unset($_SESSION['oauth2state']);
    exit('Invalid state.');
  } else {
    $oauth2->setCode($_GET['code']);
    $authToken = $oauth2->fetchAuthToken();

    // Store the refresh token for your user in your local storage if you
    // requested offline access.
    $refreshToken = $authToken['refresh_token'];
    ...
  }
  ```

1. You can now use the `OAuth2` object to make calls using the client library.

  ```php
  use Google\AdsApi\AdWords\AdWordsServices;
  use Google\AdsApi\AdWords\AdWordsSessionBuilder;
  use Google\AdsApi\Common\OAuth2TokenBuilder;

  $session = (new AdWordsSessionBuilder())
      ->fromFile()
      ->withOAuth2Credential($oauth2)
      ->build();

  $adWordsServices = new AdWordsServices();

  $campaignService =
      $adWordsServices->get($session, 'CampaignService', 'v201603', 'cm');

  // Make calls using $campaignService.
  ```