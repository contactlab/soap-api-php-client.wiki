```php
<?php

// This example needs to be filled with proper values.
// Please read the documentation for further information.

use ContactLab\Api\Client\ClabService;
use ContactLab\Api\Client\borrowToken;
use ContactLab\Api\Client\triggerDeliveryById;

$clabService = new ClabService();
$btoken = new borrowToken();

$btoken->apiKey = {{INSERT YOUR API KEY HERE}};
$btoken->userKey = {{INSERT YOUR USER KEY HERE}};
$token = $clabService->borrowToken($btoken)->return;

$campaignId = {{a campaign id}};
$subscriberId = {{a subscriber id}};

$triggered = new triggerDeliveryById();

$triggered->token = $token;
$triggered->campaignIdentifier = $campaignId;
$triggered->subscriberIdentifier = $subscriberId;

$ret = $clabService->triggerDeliveryById($triggered);
```
