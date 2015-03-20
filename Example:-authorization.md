```php
<?php

// This example needs to be filled with proper values.
// Please read the documentation for further information.

use ContactLab\Api\Client\ClabService;
use ContactLab\Api\Client\borrowToken;

$clabService = new ClabService();
$btoken = new borrowToken();

// request an authorization token
$btoken->apiKey = {{INSERT YOUR API KEY HERE}};
$btoken->userKey = {{INSERT YOUR USER KEY HERE}};
$token = $clabService->borrowToken($btoken)->return;

// renew the token validity
$ktoken = new keepaliveToken();
$ktoken->token = $token;
$clabService->keepaliveToken($ktoken)->return;

// invalidate the token, actually closing the connection
$itoken = new invalidateToken();
$itoken->token = $token;
$clabService->invalidateToken($itoken)->return;
