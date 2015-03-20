```php
<?php

// This example needs to be filled with proper values.
// Please read the documentation for further information.

use ContactLab\Api\Client\ClabService;
use ContactLab\Api\Client\borrowToken;
use ContactLab\Api\Client\getCampaign;

$clabService = new ClabService();
$btoken = new borrowToken();

$btoken->apiKey = {{INSERT YOUR API KEY HERE}};
$btoken->userKey = {{INSERT YOUR USER KEY HERE}};
$token = $clabService->borrowToken($btoken)->return;

$getCamp = new getCampaign();
$getCamp->campaignIdentifier = {{campaign identifier}};
$getCamp->token = $token;
$camp = $clabService->getCampaign($getCamp);

echo "---------- getCampaign -----------------------------------\n";
echo "Campaign ID     : " . $camp->return->identifier . PHP_EOL;
echo "Campaign Name   : " . $camp->return->name . PHP_EOL;
echo "Campaign Sender : " . $camp->return->message->sender->name . " " .
                            $camp->return->message->sender->email . PHP_EOL;
```
