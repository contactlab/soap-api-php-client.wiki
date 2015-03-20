```php
<?php

// This example needs to be filled with proper values.
// Please read the documentation for further information.

use ContactLab\Api\Client\ClabService;
use ContactLab\Api\Client\borrowToken;
use ContactLab\Api\Client\SubscriberSourceField;
use ContactLab\Api\Client\addSubscriberSource;
use ContactLab\Api\Client\SubscriberSource;
use ContactLab\Api\Client\SubscriberSourceFilter;
use ContactLab\Api\Client\addSubscriberSourceFilter;
use ContactLab\Api\Client\Sender;
use ContactLab\Api\Client\Recipients;
use ContactLab\Api\Client\EmailMessage;
use ContactLab\Api\Client\createMessageModel;

$clabService = new ClabService();
$btoken = new borrowToken();

$btoken->apiKey = {{INSERT YOUR API KEY HERE}};
$btoken->userKey = {{INSERT YOUR USER KEY HERE}};
$token = $clabService->borrowToken($btoken)->return;

$sourceField = new SubscriberSourceField();
$sourceField->type = {{a type}};   // e.g. field::STRING
$sourceField->name = {{a name}};   // e.g. "surname"
$fields[] = $sourceField;

$sourceField = new SubscriberSourceField();
$sourceField->type = {{a type}};   // e.g. field::STRING
$sourceField->name = {{a name}};   // e.g. "firstname"
$fields[] = $sourceField;

$sourceField = new SubscriberSourceField();
$sourceField->type = {{a type}};   // e.g. field::STRING
$sourceField->name = {{a name}};   // e.g. "email"
$sourceField->emailField = {{a boolean value}};   // true if you want this field to be the medium field for email deliveries
$fields[] = $sourceField;

$aSubSource = new addSubscriberSource();
$aSubSource->token = $token;
$aSubSource->subscriberSource = new SubscriberSource();
$aSubSource->subscriberSource->description = {{a description}};
$aSubSource->subscriberSource->name = {{a name}};
$aSubSource->subscriberSource->fields = $fields;

$subSourceResponse = $clabService->addSubscriberSource($aSubSource);

echo "Subscriber source: " . $subSourceResponse->return->name .
" created with id. " . $subSourceResponse->return->identifier . PHP_EOL;

$sourceFilter = new SubscriberSourceFilter();
$sourceFilter->subscriberSourceIdentifier = $subSourceResponse->return->identifier;
$sourceFilter->name = $subSourceResponse->return->name . " Filter all users";
$sourceFilter->content = {{a where condition}};   // SQL where condition, e.g. "1 = 1"
$sourceFilter->forTesting = {{true or false}};

$aSourceFilter = new addSubscriberSourceFilter();
$aSourceFilter->token = $token;
$aSourceFilter->filter  = $sourceFilter;

$sourceFilterResponse = $clabService->addSubscriberSourceFilter($aSourceFilter);

echo "Subscriber source filetr: " . $sourceFilterResponse->return->name .
" created with id " . $sourceFilterResponse->return->identifier . PHP_EOL;

$sender = new Sender();
$sender->name = {{a name}};
$sender->email = {{an e-mail address}};   // e.g. "user.name@example.org"
$sender->replyTo = {{an e-mail addres}};

$recipients = new Recipients();
$recipients->subscriberSourceIdentifier = $subSourceResponse->return->identifier;
$recipients->subscriberSourceFilterIdentifier = $sourceFilterResponse->return->identifier;

$emailMessage = new EmailMessage();
$emailMessage->sender = $sender;
$emailMessage->recipients = $recipients;
$emailMessage->subject = {{a subject}};
$emailMessage->htmlContent = {{html content}};
$emailMessage->textContent = {{text content}};
$emailMessage->charset = {{charset value}};   // e.g. charset::UTF_8

$messModel = new createMessageModel();
$messModel->token = $token;
$messModel->message = $emailMessage;
$messModel->model = $emailMessage;
$messModel = $clabService->createMessageModel($messModel);

echo "New email group created with id: " . $messModel->return->modelIdentifier . PHP_EOL;

```
