```php
<?php

// This example needs to be filled with proper values.
// Please read the documentation for further information.

use ContactLab\Api\Client\ClabService;
use ContactLab\Api\Client\borrowToken;
use ContactLab\Api\Client\Sender;
use ContactLab\Api\Client\Recipients;
use ContactLab\Api\Client\EmailMessage;
use ContactLab\Api\Client\createMessageModel;
use ContactLab\Api\Client\Campaign;
use ContactLab\Api\Client\createCampaign;

$clabService = new ClabService();
$btoken = new borrowToken();

$btoken->apiKey = {{INSERT YOUR API KEY HERE}};
$btoken->userKey = {{INSERT YOUR USER KEY HERE}};
$token = $clabService->borrowToken($btoken)->return;

$sender = new Sender();
$sender->name = {{a name}};
$sender->email ={{an e-mail address}};   // e.g. "user.name@example.org"

$recipients = new Recipients();
$recipients->subscriberSourceIdentifier = {{a source identifier}};

$text = {{text content}};
$html = {{html content}};

$emailMessage = new EmailMessage();
$emailMessage->sender = $sender;
$emailMessage->recipients = $recipients;
$emailMessage->subject = {{a subject}};
$emailMessage->htmlContent = $html;
$emailMessage->textContent = $text;
$emailMessage->charset = {{charset value}};   // e.g. charset::UTF_8
$emailMessage->prefAttachmentCount = 0;
$emailMessage->minAttachmentCount  = 0;
$emailMessage->maxAttachmentCount  = 0;
$emailMessage->preferredContent = {{a preferred content}};   // e.g. PreferredContent::BOTH
$emailMessage->communicationCategoryIdentifier = {{id of the communication category}};

$msgModel = new createMessageModel();
$msgModel->token = $token;
$msgModel->model = $emailMessage;
$msgModel = $clabService->createMessageModel($msgModel);

$newCampaign = new Campaign();
$newCampaign->name = {{a name}};
$newCampaign->message = $msgModel->return;
$newCampaign->modifier = {{a modifier}};   // e.g. CampaignType::TRIGGERED

$crtCampaign = new createCampaign();
$crtCampaign->campaign = $newCampaign;
$crtCampaign->token = $token;

$newCampaign = $clabService->createCampaign($crtCampaign);

echo "Campaign : " . $newCampaign->return->name .
     " created with Id: " . $newCampaign->return->identifier . PHP_EOL;
```
