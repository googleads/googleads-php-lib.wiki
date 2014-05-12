The [ServiceUtils](https://github.com/googleads/googleads-php-lib/blob/master/src/Google/Api/Ads/Dfp/Util/ServiceUtils.php) methods [GetAllObjects](https://github.com/googleads/googleads-php-lib/blob/master/src/Google/Api/Ads/Dfp/Util/ServiceUtils.php#L76) and [GetSomeObjects](https://github.com/googleads/googleads-php-lib/blob/master/src/Google/Api/Ads/Dfp/Util/ServiceUtils.php#L123) are deprecated and should not be used. Instead, you should have handling paging of entities yourself when using any services' get*ByStatement methods.

This page provides a basic migration guide from using those utility methods to implementing paging.



All our services have examples for their respective get*ByStatement methods that you can use as a reference. For instance you can see an example of using [LineItemService.getLineItemsByStatement](https://developers.google.com/doubleclick-publishers/docs/reference/latest/LineItemService#getLineItemsByStatement) here:
https://github.com/googleads/googleads-php-lib/blob/master/examples/Dfp/v201403/LineItemService/GetAllLineItemsExample.php
