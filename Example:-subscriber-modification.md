```php
<?php

// This example needs to be filled with proper values.
// Please read the documentation for further information.

use ContactLab\Api\Client\ClabService;
use ContactLab\Api\Client\borrowToken;
use ContactLab\Api\Client\getSubscriber;
use ContactLab\Api\Client\updateSubscriber;
use ContactLab\Api\Client\updateSubscriber;

$clabService = new ClabService();
$btoken = new borrowToken();

$btoken->apiKey = {{INSERT YOUR API KEY HERE}};
$btoken->userKey = {{INSERT YOUR USER KEY HERE}};
$token = $clabService->borrowToken($btoken)->return;

$getSub = new getSubscriber();
$getSub->subscriberIdentifier = {{a subscriber identifier}};
$getSub->sourceIdentifier = {{{a source identifier}};
$getSub->token = $token;

$sub = $clabService->getSubscriber($getSub);

echo "Current name: " . $sub->return->attributes[0]->value . PHP_EOL;

$sub->return->attributes[0]->value = new SoapVar({{en -email address}}, XSD_ANYTYPE, 'string', 'http://www.w3.org/2001/XMLSchema', 'value');
$updSub = new updateSubscriber();
$updSub->subscriber = $sub->return;
$updSub->sourceIdentifier = 1;
$updSub->token = $token;

$sub = $clabService->updateSubscriber($updSub);
echo "New name: " . $sub->return->attributes[0]->value . PHP_EOL;
```
