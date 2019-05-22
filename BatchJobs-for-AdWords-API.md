# Overview

If you use the [BatchJobService](//developers.google.com/adwords/api/docs/reference/latest/BatchJobService)
in the AdWords API, you probably want to use an implementation of the
`BatchJobs` utility, for example,
[v201809 BatchJobs](//github.com/googleads/googleads-php-lib/blob/master/src/Google/AdsApi/AdWords/BatchJobs/v201809/BatchJobs.php)
in the client library. This utility handles the following interactions
with Google Cloud Storage for you transparently:

*   Uploading operations for a given `BatchJob` incrementally.
*   Downloading the results of a `BatchJob` once it completes.
*   Transforming the results into PHP objects.

To see the utility in action, check out the code snippets in the [Batch Processing guide](//developers.google.com/adwords/api/docs/guides/batch-jobs)
and the [code examples](//developers.google.com/adwords/api/docs/guides/batch-jobs#code_examples)
at the end of the guide.

# Key objects

## `BatchJobs`

*   Provides methods for uploading batch job operations incrementally across
    multiple requests.
*   Provides method for downloading the results of a completed batch job.
*   An implementation exists for each AdWords API version
    `Google\AdsApi\AdWords\BatchJobs\API_VERSION\BatchJobs`.

To create a new instance of `BatchJobs`, pass an `AdWordsSession` to the
constructor of `BatchJobs`:

```php
$batchJobs = new BatchJobs($adWordsSession);
```

## [BatchJobUploadStatus](//github.com/googleads/googleads-php-lib/blob/master/src/Google/AdsApi/AdWords/BatchJobs/BatchJobUploadStatus.php)

*   Stores state information of the progress of uploads for a given `BatchJob`.
