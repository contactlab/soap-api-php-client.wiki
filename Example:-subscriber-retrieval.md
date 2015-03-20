```php
<?php

// This example needs to be filled with proper values.
// Please read the documentation for further information.

use ContactLab\Api\Client\ClabService;
use ContactLab\Api\Client\borrowToken;
use ContactLab\Api\Client\getSubscriber;

$clabService = new ClabService();
$btoken = new borrowToken();

$btoken->apiKey = {{INSERT YOUR API KEY HERE}};
$btoken->userKey = {{INSERT YOUR USER KEY HERE}};
$token = $clabService->borrowToken($btoken)->return;

$getSub = new getSubscriber();
$getSub->subscriberIdentifier = {{subscriber identifier}};
$getSub->sourceIdentifier = {{source identifier}};
$getSub->token = $token;

$sub = $clabService->getSubscriber($getSub);

foreach ($sub->return->attributes as $attribute) {
    echo $attribute->key . " = " . $attribute->value . PHP_EOL;
}
```
