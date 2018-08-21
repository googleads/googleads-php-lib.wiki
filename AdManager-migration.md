
## DFP to Ad Manager rebrand guide


### Overview

DoubleClick for Publishers was [recently renamed](https://www.blog.google/products/admanager/introducing-google-ad-manager/)
to Google Ad Manager. To be consistent with these changes, we've updated our
example code and refactored type names throughout this library.


### What changed?



*   The `adsapi_php.ini` configuration file had the `DFP` section renamed to
`AD_MANAGER`.
*   Namespace changes:

<table>
  <tr>
   <td>Before</td>
   <td>After</td>
  </tr>
  <tr>
   <td><code>Google\AdsApi\Dfp</code>
   </td>
   <td><code>Google\AdsApi\AdManager</code>
   </td>
  </tr>
  <tr>
   <td><code>Google\AdsApi\Dfp\Util</code>
   </td>
   <td><code>Google\AdsApi\AdManager\Util</code>
   </td>
  </tr>
</table>




*   Class name changes:

<table>
  <tr>
   <td>Before</td>
   <td>After</td>
  </tr>
  <tr>
   <td><code>DfpGuzzleLogMessageFormatterProvider</code>
   </td>
   <td><code>AdManagerGuzzleLogMessageFormatterProvider</code>
   </td>
  </tr>
  <tr>
   <td><code>DfpHeaderHandler</code>
   </td>
   <td><code>AdManagerHeaderHandler</code>
   </td>
  </tr>
  <tr>
   <td><code>DfpServiceDescriptor</code>
   </td>
   <td><code>AdManagerServiceDescriptor</code>
   </td>
  </tr>
  <tr>
   <td><code>DfpServices</code>
   </td>
   <td><code>AdManagerServices</code>
   </td>
  </tr>
  <tr>
   <td><code>DfpSession</code>
   </td>
   <td><code>AdManagerSession</code>
   </td>
  </tr>
  <tr>
   <td><code>DfpSessionBuilder</code>
   </td>
   <td><code>AdManagerSessionBuilder</code>
   </td>
  </tr>
  <tr>
   <td><code>DfpSoapLogMessageFormatterProvider</code>
   </td>
   <td><code>AdManagerSoapLogMessageFormatterProvider</code>
   </td>
  </tr>
  <tr>
   <td><code>DfpDateTimes</code>
   </td>
   <td><code>AdManagerDateTimes</code>
   </td>
  </tr>
  <tr>
   <td><code>DfpDates</code>
   </td>
   <td><code>AdManagerDates</code>
   </td>
  </tr>
</table>


Note: The Packagist name is not changing and will continue to be [googleads/googleads-php-lib](https://packagist.org/packages/googleads/googleads-php-lib).


### How to migrate

1. Update your `adsapi_php.ini` configuration file to rename the `[DFP]` section
renamed to `[AD_MANAGER]`. The new structure of the file should look like:

  ```
  [AD_MANAGER]
  ; Required Ad Manager API properties. Details can be found at:
  ; https://developers.google.com/ad-manager/docs/soap_xml
  networkCode = "INSERT_NETWORK_CODE_HERE"
  applicationName = "INSERT_APPLICATION_NAME_HERE"

  ; Optional additional Ad Manager API settings.
  ; endpoint = "https://ads.google.com/"

  [OAUTH2]
  ...

  [SOAP]
  ...

  [CONNECTION]
  ...

  [LOGGING]
  ...
  ```


Failure to make this change will cause an error like: 

  ```
  Fatal error: Uncaught InvalidArgumentException: Network code is required. in Google/AdsApi/AdManager/AdManagerSessionBuilder.php on line 358
  ```

This error is due to the fact that the `AdManagerSessionBuilder` class expects
the network code to be present under the new `[AD_MANAGER]` section in the
`adsapi_php.ini` file.

2. Change the `use` statements of the `Dfp` namespace to `AdManager`. You also
need to use the new class names in all code references. For example:

  ```php
  use Google\AdsApi\AdManager\AdManagerSession;
  use Google\AdsApi\AdManager\AdManagerSessionBuilder;
  use Google\AdsApi\AdManager\v201808\ServiceFactory;
  ```

Failure to make this change will cause an error like:

  ```
  PHP Fatal error:  Uncaught Error: Class 'Google\AdsApi\Dfp\DfpSessionBuilder' not found
  ```

This error is due to the fact that the classes and their namespaces have
changed. Please refer to the [list of namespace and class name changes](#bookmark=id.vgf3towwwfwg)
above.

For questions about this or any other API changes, reach out to us on the
[Ad Manager API forums](https://groups.google.com/forum/#!forum/google-doubleclick-for-publishers-api).
