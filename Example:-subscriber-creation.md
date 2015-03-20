```php
<?php

// This example needs to be filled with proper values.
// Please read the documentation for further information.

use ContactLab\Api\Client\ClabService;
use ContactLab\Api\Client\borrowToken;
use ContactLab\Api\Client\SubscriberAttribute;
use ContactLab\Api\Client\Subscriber;
use ContactLab\Api\Client\addSubscriber;

$clabService = new ClabService();
$btoken = new borrowToken();

$btoken->apiKey = {{INSERT YOUR API KEY HERE}};
$btoken->userKey = {{INSERT YOUR USER KEY HERE}};
$token = $clabService->borrowToken($btoken)->return;

$attribute = new SubscriberAttribute();
$attribute->key = {{a key name}};
$attribute->value = new SoapVar({{a value}}, XSD_ANYTYPE, 'string', 'http://www.w3.org/2001/XMLSchema', 'value');
$attributes[] = $attribute;

$attribute = new SubscriberAttribute();
$attribute->key = {{a key name}};
$attribute->value = new SoapVar({{a value}}, XSD_ANYTYPE, 'string', 'http://www.w3.org/2001/XMLSchema', 'value');
$attributes[] = $attribute;

$subscriber = new Subscriber();
$subscriber->identifier = null;
$subscriber->attributes = $attributes;

$addSub = new addSubscriber();
$addSub->token = $token;
$addSub->subscriber = $subscriber;

$addSub->sourceIdentifier = {{a source identifier}};
$ret = $clabService->addSubscriber($addSub);

echo "Subscriber " . $ret->return->attributes[0]->value . " successfully added with ID:" . $ret->return->identifier;
```
