```php
<?php

// This example needs to be filled with proper values.
// Please read the documentation for further information.

use ContactLab\Api\Client\ClabService;
use ContactLab\Api\Client\borrowToken;
use ContactLab\Api\Client\sendCampaign;
use ContactLab\Api\Client\getCampaignDeliveryStatus;

$clabService = new ClabService();
$btoken = new borrowToken();

$btoken->apiKey = {{INSERT YOUR API KEY HERE}};
$btoken->userKey = {{INSERT YOUR USER KEY HERE}};
$token = $clabService->borrowToken($btoken)->return;
$campaignId = {{a campaign ID}};

$sendCampaign = new sendCampaign();
$sendCampaign->token = $token;
$sendCampaign->campaignIdentifier= $campaignId;

$ret = $clabService->sendCampaign($sendCampaign);
$requestId = $ret->return;

$cmpDeliveryStatus = new getCampaignDeliveryStatus();
$cmpDeliveryStatus->campaignIdentifier = $campaignId;
$cmpDeliveryStatus->token = $token;

$status = $clabService->getCampaignDeliveryStatus($cmpDeliveryStatus);

echo "Campaign status: " . $status->return . PHP_EOL;
```
