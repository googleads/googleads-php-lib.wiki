An authorization method is a schema the client application uses to gain access to account information. AdWords, DoubleClick AdExchange Buyer and DFP APIs support several authorization methods including ClientLogin, OAuth 1.0a and OAuth 2.0. If you are still using an email address and a password to access the API, you are using the ClientLogin method which is now [deprecated and is scheduled for sunset](https://developers.google.com/accounts/docs/AuthForInstalledApps).

You can read more about the general aspects of OAuth 2.0 and its benefits in one of our previous [blog posts](http://googleadsdeveloper.blogspot.com/2012/08/oauth-in-ads-apis.html) we've made. You can also watch a YouTube video about OAuth 2.0 and Ads APIs [here](http://www.youtube.com/watch?v=KetKPhxY4Js).

### Creating an application identifier

In order to use the OAuth 2.0 authorization with Google services, you need to create an application identifier and secret (also known as client ID and client secret). 

Visit [Google Cloud Console](https://cloud.google.com/console) and:

1. Click **CREATE PROJECT** to create a new project.
1. Enter the Project Name (and optionally, choose your own Project ID), and 
   click **Create**.
1. The newly created project should automatically open. Click **APIs & auth** to 
   expand the menu, and then click **Credentials**.
1. Click **CREATE NEW CLIENT ID** to create a new client identifier and client 
   secret.
1. Choose either **Installed application** or **Web application** depending on 
   the style of your application
    * If you wish to use our sample code 
      [generate_offline_credentials.pl](https://github.com/googleads/googleads-perl-lib/blob/master/examples/oauth/generate_offline_credentials.pl) 
      to generate a refresh token, then you have to choose **Installed 
      application**.
    * If you choose **Web application**, you will also need to write your own 
      web application that can complete the OAuth 2.0 flow.
1. Click **CREATE CLIENT ID** to complete the registration.  Client ID and 
   client secret will be created and displayed.

<img src="https://developers.google.com/adwords/api/images/oauth2-client-id-secret.png" />

The client ID and client secret values are the parameters you will need in the next step.

### Setting up the client library

All required settings can be configured via the relevant configuration file, for example [AdWords](https://github.com/googleads/googleads-php-lib/blob/master/src/Google/Api/Ads/AdWords/auth.ini). You can also pass them as a Hash in the constructor if this is the way you initialize the library.

The required parameters are:

    [OAUTH2]

    ; If you do not have a client ID or secret, please create one of type
    ; "installed application" in the Google API console:
    ; https://cloud.google.com/console
    client_id = "INSERT_OAUTH2_CLIENT_ID_HERE"
    client_secret = "INSERT_OAUTH2_CLIENT_SECRET_HERE"

    ...

There is a recommended parameter, the `refresh_token`, but we recommend running the [GetRefreshToken.php example](https://github.com/googleads/googleads-php-lib/blob/master/examples/AdWords/Auth/GetRefreshToken.php) to get the correct value. See the [OAuth 2.0](https://developers.google.com/accounts/docs/OAuth2InstalledApp) documentation for more details.


### Running the OAuth 2.0 example

Each of our [client libraries](https://developers.google.com/adwords/api/docs/clientlibraries) provides a simple example of how to execute a request with OAuth 2.0 authentication. For PHP see the [GetRefreshToken.php example](https://github.com/googleads/googleads-php-lib/blob/master/examples/AdWords/Auth/GetRefreshToken.php). The example requires ‘Installed App’ application type client identification.

Provided the configuration file was set up correctly, you will get an authentication URL and a  prompt for the verification string when running this example from the command line. Copy and paste the auth URL into a browser to obtain the verification string. You will need to log in with your account credentials.

<img src="https://lh3.googleusercontent.com/-JT98Oob54ro/UGBKTDeCjkI/AAAAAAAAAHM/oU7D0D1nJc0/s716/blog1.png" />

Once you type (or copy) the verification string back to the example, you should see the query result. With this result, you should be able to update your [auth.ini](https://github.com/googleads/googleads-php-lib/blob/master/src/Google/Api/Ads/AdWords/auth.ini) with the correct `refresh_token`.
