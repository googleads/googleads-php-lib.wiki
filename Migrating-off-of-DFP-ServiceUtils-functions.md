The [ServiceUtils](https://github.com/googleads/googleads-php-lib/blob/master/src/Google/Api/Ads/Dfp/Util/ServiceUtils.php) methods [GetAllObjects](https://github.com/googleads/googleads-php-lib/blob/master/src/Google/Api/Ads/Dfp/Util/ServiceUtils.php#L76) and [GetSomeObjects](https://github.com/googleads/googleads-php-lib/blob/master/src/Google/Api/Ads/Dfp/Util/ServiceUtils.php#L123) are deprecated and should not be used. Instead, you should handle paging of entities yourself when using any services' `get*ByStatement` methods.

This page provides a basic migration guide from using those utility methods to implementing paging.

For example, if you have been doing the following:

    // Get the CompanyService.
    $companyService = $user->GetService('CompanyService', 'v201403');

    $companies = ServiceUtils::GetAllObjects($companyService, 'getCompaniesByStatement');

    $i = 0;
    foreach ($companies as $company) {
      printf("%d) Company with ID '%d', name '%s', and type '%s' was found.\n",
          $i++, $company->id, $company->name, $company->type);
    }

We recommend that you refactor this to page through results so that you have more control and can [recover more easily from failures](http://googleadsdeveloper.blogspot.com/2014/04/troubleshooting-and-error-handling_11.html). Your refactored code will look something like this:

    // Get the CompanyService.
    $companyService = $user->GetService('CompanyService', 'v201403');

    // Set defaults for page and statement.
    $page = new CompanyPage();
    $filterStatement = new Statement();
    $offset = 0;

    do {
      // Create a statement to get all companies.
      $filterStatement->query = 'LIMIT 500 OFFSET ' . $offset;

      // Get companies by statement.
      $page = $companyService->getCompaniesByStatement($filterStatement);

      // Display results.
      if (isset($page->results)) {
        $i = $page->startIndex;
        foreach ($companies as $company) {
          printf("%d) Company with ID '%d', name '%s', and type '%s' was found.\n",
            $i++, $company->id, $company->name, $company->type);
          }
        }
      }

      $offset += 500;
    } while ($offset < $page->totalResultSetSize);

All our services have examples for their respective get*ByStatement methods that you can use as a reference. For instance you can see an example of using [LineItemService.getLineItemsByStatement](https://developers.google.com/doubleclick-publishers/docs/reference/latest/LineItemService#getLineItemsByStatement) here:
https://github.com/googleads/googleads-php-lib/blob/master/examples/Dfp/v201403/LineItemService/GetAllLineItemsExample.php
