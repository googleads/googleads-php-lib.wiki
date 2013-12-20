This page lists common issues that developers run into.

### PHP 5.2.x warning about ApiPropertiesUtils.php error parsing line in api.properties

PHP 5.2.x users may see a warning message in the following 

```
Warning: Error parsing .../Google/Api/Ads/AdWords/Lib/api.properties on line 15
 in .../Google/Api/Ads/Common/Util/ApiPropertiesUtils.php on line 40
```

This error is non-fatal.  To workaround this, you can comment out the following lines in the api.properties file:

```
wsdl2php.proxy=...
wsdl2php.enablePseudoNamespaces=...
wsdl2php.conflictClassmap=...
wsdl2php.classmap=...
wsdl2php.skipClassNameCheckTypes=...
```

This also assumes that you are using the Ads PHP API library as-is, without the need to regenerate PHP objects from the Ads PHP API WSDLs.

### Encoding special characters

The ads APIs require that all requests are UTF-8 encoded. Because UTF-8 is
backwards compatible with ASCII, alphanumeric and punctuation characters from
other ASCII based encodings (such as ISO 8859-1 or Windows-1252) are compatible
and don't request any conversion. However, many special characters are not
compatible between encodings and need to be manually converted before being
passed in to the client library. This can be done using the PHP function
iconv().

For example, to convert a Windows-1252 encoded string containing the euro sign
to UTF-8 you could use the following code:

    $price = iconv('WINDOWS-1252', 'UTF-8', '€40');

Alternatively you can choose to represent the special characters as XML
character entities. For example, the euro sign (€) is represented as the XML
entity "&#x20AC;". The format of the XML entity is "&#x" followed by the Unicode
hex code point for the character. You can look up the code point for a given
character using the charts on unicode.org (http://www.unicode.org/charts/).

The PHP SoapClient class, and hence the PHP client library, assumes
that the values passed in to the services are unescaped and will
automatically escape them. For XML entities like the one above this can have
the unintended consequence of escaping the ampersand, breaking the entity. To
work around this issue we recommend that you use the PHP function
html_entity_decode() to to unescape these entities before passing them in to
the client library.

For example, to unescape a string containing the XML character entity for
the euro sign to a UTF-8 string you could use the following code:

    $price = html_entity_decode('&#x20AC;40', ENT_QUOTES, 'UTF-8');

### Error messages about timezones

If you are getting warnings about setting your default timezone, you will
need to do so in your php.ini file by setting the field as follows:

    date.timezone=America/Los_Angeles

More information is available here: http://www.php.net/manual/en/timezones.php
### PHP Suhosin patch

With some PHP installations, it has been found that the Suhosin patch prevents
correct usage of the ads API PHP client library. It is believed that the patch
is catching memory leaks caused by an underlying library. Errors caught by the
Suhosin patch may look like the following:

    ALERT - canary mismatch on efree() - heap overflow detected
    (attacker 'REMOTE_ADDR not set', file '...', line ...)

At this time we recommend using versions of PHP that do not have the Suhosin
patch applied. More information about the Suhosin patch can be found here:

http://www.hardened-php.net/suhosin/index.html

Note: this patch is applied by default to many standard distributions, including
the current Ubuntu distribution - 5.2.4-2ubuntu5.7.
