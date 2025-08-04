# Unknown Documentation Export
Source: https://trading-api.readme.io/reference/getting-started
Platform: Unknown (confidence: 0.0)
Exported: 2025-07-03 17:31:34
Total Pages: 56
Failed Pages: 14

================================================================================

## Table of Contents

1. [Welcome!](https://trading-api.readme.io/reference)
2. [GetOrderQueuePosition Endpoint Added](https://trading-api.readme.io/changelog)
3. [Making Your First Request](https://trading-api.readme.io/reference/get-started-on-kalshi)
4. [Test In The Demo Environment](https://trading-api.readme.io/reference/creating-a-demo-account)
5. [API Keys](https://trading-api.readme.io/reference/api-keys)
6. [Rate Limits and Tiers](https://trading-api.readme.io/reference/tiers-and-rate-limits-1)
7. [Changelog Instructions](https://trading-api.readme.io/reference/keeping-up-with-the-changelog)
8. [Kalshi Glossary](https://trading-api.readme.io/reference/terms)
9. [Market Data Feed](https://trading-api.readme.io/reference/ws)
10. [GetApiVersion](https://trading-api.readme.io/reference/getapiversion)
11. [GetCommunicationsID](https://trading-api.readme.io/reference/getcommunicationsid-1)
12. [GetQuotes](https://trading-api.readme.io/reference/getquotes-1)
13. [CreateQuote](https://trading-api.readme.io/reference/createquote-1)
14. [GetQuote](https://trading-api.readme.io/reference/getquote-1)
15. [DeleteQuote](https://trading-api.readme.io/reference/deletequote-1)
16. [AcceptQuote](https://trading-api.readme.io/reference/acceptquote-1)
17. [ConfirmQuote](https://trading-api.readme.io/reference/confirmquote-1)
18. [GetRFQs](https://trading-api.readme.io/reference/getrfqs-1)
19. [CreateRFQ](https://trading-api.readme.io/reference/createrfq-1)
20. [GetRFQ](https://trading-api.readme.io/reference/getrfq-1)
21. [DeleteRFQ](https://trading-api.readme.io/reference/deleterfq-1)
22. [GetEvents](https://trading-api.readme.io/reference/getevents-1)
23. [GetEvent](https://trading-api.readme.io/reference/getevent-1)
24. [GetMarkets](https://trading-api.readme.io/reference/getmarkets-1)
25. [GetTrades](https://trading-api.readme.io/reference/gettrades-1)
26. [GetMarket](https://trading-api.readme.io/reference/getmarket-1)
27. [GetMarketOrderbook](https://trading-api.readme.io/reference/getmarketorderbook-1)
28. [GetSeriesList](https://trading-api.readme.io/reference/getserieslist)
29. [GetSeries](https://trading-api.readme.io/reference/getseries-1)
30. [GetMarketCandlesticks](https://trading-api.readme.io/reference/getmarketcandlesticks-1)
31. [GetExchangeAnnouncements](https://trading-api.readme.io/reference/getexchangeannouncements-1)
32. [GetExchangeSchedule](https://trading-api.readme.io/reference/getexchangeschedule-1)
33. [GetExchangeStatus](https://trading-api.readme.io/reference/getexchangestatus-1)
34. [GetUserDataTimestamp](https://trading-api.readme.io/reference/getuserdatatimestamp)
35. [GetMilestones](https://trading-api.readme.io/reference/getmilestones-1)
36. [GetMilestone](https://trading-api.readme.io/reference/getmilestone-1)
37. [GetMultivariateEventCollections](https://trading-api.readme.io/reference/getmultivariateeventcollections-1)
38. [GetMultivariateEventCollection](https://trading-api.readme.io/reference/getmultivariateeventcollection-1)
39. [CreateMarketInMultivariateEventCollection](https://trading-api.readme.io/reference/createmarketinmultivariateeventcollection-1)
40. [GetMultivariateEventCollectionLookupHistory](https://trading-api.readme.io/reference/getmultivariateeventcollectionlookuphistory-1)
41. [LookupTickersForMarketInMultivariateEventCollection](https://trading-api.readme.io/reference/lookuptickersformarketinmultivariateeventcollection-1)
42. [GetBalance](https://trading-api.readme.io/reference/getbalance-1)
43. [GetFills](https://trading-api.readme.io/reference/getfills-1)
44. [GetOrders](https://trading-api.readme.io/reference/getorders-1)
45. [CreateOrder](https://trading-api.readme.io/reference/createorder-1)
46. [BatchCreateOrders](https://trading-api.readme.io/reference/batchcreateorders-1)
47. [BatchCancelOrders](https://trading-api.readme.io/reference/batchcancelorders-1)
48. [GetOrder](https://trading-api.readme.io/reference/getorder-1)
49. [CancelOrder](https://trading-api.readme.io/reference/cancelorder-1)
50. [AmendOrder](https://trading-api.readme.io/reference/amendorder-1)
51. [DecreaseOrder](https://trading-api.readme.io/reference/decreaseorder-1)
52. [GetPositions](https://trading-api.readme.io/reference/getpositions-1)
53. [GetOrderQueuePosition](https://trading-api.readme.io/reference/getorderqueueposition-1)
54. [GetPortfolioRestingOrderTotalValue](https://trading-api.readme.io/reference/getportfoliorestingordertotalvalue-1)
55. [GetSettlements](https://trading-api.readme.io/reference/getsettlements-1)
56. [GetStructuredTarget](https://trading-api.readme.io/reference/getstructuredtarget-1)

================================================================================

# Welcome!

Source: https://trading-api.readme.io/reference
Extraction Method: playwright

# Welcome!
resources, libraries, walkthroughs and more

Welcome to Kalshi exchange's trader and developer documentation. This guide outlines exchange functionality, market details and API architecture.

By continuing to use or access Kalshi's API, you are agreeing to be bound to the terms of the Kalshi Developer Agreement

Updated 7 months ago

What’s Next
• Creating a demo account

Did this page help you?YesNo

================================================================================

# GetOrderQueuePosition Endpoint Added

Source: https://trading-api.readme.io/changelog
Extraction Method: playwright

# GetOrderQueuePosition Endpoint Added
9 days ago by ReadMe API
# GetOrderQueuePosition Endpoint Added
removed
# Breaking Changes to Order Struct
24 days ago by ReadMe APIThis is a breaking change to the Order struct that is returned several places in the API. The following fields are being deprecated:

fixed
# Breaking Changes to Max Order Cost
24 days ago by ReadMe APIThis is a breaking change to the Max Order Cost field in CreateOrder.

added
# Websocket Upgrades
about 2 months ago by ReadMe APInew channels are added - ticker_v2 and market_lifecycle_v2 that are slightly different from their previous iterations and preparing
the older versions to be retired soon (~1-2 weeks) with a new version release

added
# Websocket Upgrades
3 months ago by ReadMe APIdelta messages in orderbook_delta will now "updated_ts" and, when the update is caused by your order, a "client_order_id" field be populated as well.

added
# Adding GetUserDataTimestamp
4 months ago by ReadMe APIAdding GetUserDataTimestamp endpoint.

improved
# Undo Certain 2.0.1 Changes
4 months ago by ReadMe APIDue to the api log being new, some users were not able to prepare for the upcoming changes. We are releasing API version 2.0.2 on Friday March 7th 2025 to undo the changes in

improved
# GetMilestone PageSize -> Limit
4 months ago by ReadMe APIConsistent with our API conventions, GetMilestone now returns limit instead of page_size

removed
# Removed Fields From GetMarket(s)
4 months ago by ReadMe APIGetMarket(s) will no longer return fields Title, Subtitle, NoSubTitle, FeeWaiverExpirationTime, RiskLimitCents
Orders will no longer contain QueuePosition
OrderConfirmations, returned on create endpoints, will no longer contain SelfTradePreventionType

added
# GetApiVersion
4 months ago by ReadMe APIAdded an endpoint that will give the current API version. This can be used to synchronize with changelog updates.

1 of 2

================================================================================

# Making Your First Request

Source: https://trading-api.readme.io/reference/get-started-on-kalshi
Extraction Method: playwright

# Making Your First Request
To make your request we recommend testing a public endpoint like GetMarkets. As you explore our other endpoints, you'll notice some endpoints return an authentication_error. If you want to experiment with these endpoints, you will need to get API Keys. You may also want to sign up for a demo account to test without real funds.

The following resources might help you on your journey to exploring Kalshi's markets:

• Python starter code bare-bones API interactions with authentication examples (also see API Keys)
• Python starter code 2 this Python client is not maintained, but you may still find it useful as a reference for how to call certain endpoints
• Discord and check out #dev and #support

Updated 4 months ago

What’s Next
• Tiers and rate limits

Did this page help you?YesNo

================================================================================

# Test In The Demo Environment

Source: https://trading-api.readme.io/reference/creating-a-demo-account
Extraction Method: playwright

# Test In The Demo Environment
For testing purposes, Kalshi offers a demo environment with mock funds. You can access the Demo environment at https://demo.kalshi.co/. For safety, credentials are not shared between this environment and production.

To set up a Kalshi Demo account, follow this step-by-step tutorial.

Demo's API root ishttps://demo-api.kalshi.co/trade-api/v2.

Updated about 1 month ago

What’s Next
• Making your first request

Did this page help you?YesNo

================================================================================

# API Keys

Source: https://trading-api.readme.io/reference/api-keys
Extraction Method: playwright
Components: code_block(4)

# API Keys
API Key usage

This process is the same for the demo or production environment.

### Generating an API Key

#### Access the Account Settings Page:**
Log in to your account and navigate to the “Account Settings” page. You can typically find this option by clicking on your profile picture or account icon in the top-right corner of the application.

#### Generate a New API Key
In the “Profile Settings” page https://kalshi.com/account/profile, locate the “API Keys” section. Click on the “Create New API Key” button. This action will generate a new API key in the RSA_PRIVATE_KEY format.

#### Store Your API Key and Key ID:
After generating the key, you will be presented with:
•	Private Key: This is your secret key in RSA_PRIVATE_KEY format.
•	Key ID: This is a unique identifier associated with your private key.

Important: For security reasons, the private key will not be stored by our service, and you will not be able to retrieve it again once this page is closed. Please make sure to securely copy and save the private key immediately. The key will also be downloaded as txt file with the name provided.

### Using a API Key **
Each request to Kalshi trading api will need to be signed with the private key generated above.

The following header values will need to be provided with each request:

KALSHI-ACCESS-KEY- the Key ID

KALSHI-ACCESS-TIMESTAMP - the request timestamp in ms

KALSHI-ACCESS-SIGNATURE- request hash signed with private key

The above signature is generated by signing a concatenation of the timestamp, the HTTP method and the path.

Sample code for generating the required headers is below (alternatively use our example code here):

Python

Load the private key stored in a file

```
from cryptography.hazmat.primitives import serialization
from cryptography.hazmat.backends import default_backend

def load_private_key_from_file(file_path):
    with open(file_path, "rb") as key_file:
        private_key = serialization.load_pem_private_key(
            key_file.read(),
            password=None,  # or provide a password if your key is encrypted
            backend=default_backend()
        )
    return private_key
```

Sign text with private key

```
import base64
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import padding, rsa
from cryptography.exceptions import InvalidSignature

def sign_pss_text(private_key: rsa.RSAPrivateKey, text: str) -> str:
    # Before signing, we need to hash our message.
    # The hash is what we actually sign.
    # Convert the text to bytes
    message = text.encode('utf-8')

    try:
        signature = private_key.sign(
            message,
            padding.PSS(
                mgf=padding.MGF1(hashes.SHA256()),
                salt_length=padding.PSS.DIGEST_LENGTH
            ),
            hashes.SHA256()
        )
        return base64.b64encode(signature).decode('utf-8')
    except InvalidSignature as e:
        raise ValueError("RSA sign PSS failed") from e
```

Send request

```
import requests
import datetime

# Get the current time
current_time = datetime.datetime.now()

# Convert the time to a timestamp (seconds since the epoch)
timestamp = current_time.timestamp()

# Convert the timestamp to milliseconds
current_time_milliseconds = int(timestamp * 1000)
timestampt_str = str(current_time_milliseconds)

# Load the RSA private key
private_key = load_private_key_from_file('kalshi-key-2.key')

method = "GET"
base_url = 'https://demo-api.kalshi.co'
path='/trade-api/v2/portfolio/balance'

msg_string = timestampt_str + method + path

sig = sign_pss_text(private_key, msg_string)

headers = {
        'KALSHI-ACCESS-KEY': 'a952bafb-12dd-4955-9e7c-3895265e812d',
        'KALSHI-ACCESS-SIGNATURE': sig,
        'KALSHI-ACCESS-TIMESTAMP': timestampt_str
    }
response = requests.get(base_url + path, headers=headers)
print("Status Code:", response.status_code)
print("Response Body:", response.text)
```

JS

```
const fs = require('fs');
const crypto = require('crypto');
const axios = require('axios');

function loadPrivateKeyFromFile(filePath) {
    const keyData = fs.readFileSync(filePath, 'utf8');
    const privateKey = crypto.createPrivateKey({
        key: keyData,
        format: 'pem',
        // If your key is encrypted, you'd need to provide a passphrase here
        // passphrase: 'your-passphrase'
    });
    return privateKey;
}

function signPssText(privateKey, text) {
    // Before signing, we need to hash our message.
    // The hash is what we actually sign.
    // Convert the text to bytes
    const message = Buffer.from(text, 'utf-8');

    try {
        const signature = crypto.sign(
            'sha256',
            message,
            {
                key: privateKey,
                padding: crypto.constants.RSA_PKCS1_PSS_PADDING,
                saltLength: crypto.constants.RSA_PSS_SALTLEN_DIGEST
            }
        );
        return signature.toString('base64');
    } catch (error) {
        throw new Error("RSA sign PSS failed: " + error.message);
    }
}

// Get the current time
const currentTime = new Date();

// Convert the time to a timestamp (milliseconds since the epoch)
const currentTimeMilliseconds = currentTime.getTime();
const timestampStr = currentTimeMilliseconds.toString();

// Load the RSA private key
const privateKey = loadPrivateKeyFromFile('baseKey.txt');

const method = "POST";
const baseUrl = 'https://demo-api.kalshi.co';
const path = '/trade-api/v2/portfolio/orders';
const body = {"action": "buy", "client_order_id": "1fa1be86-3f8e-49be-8c1e-1e46ea490d59", "count": 3, "side": "yes", "ticker": "HOMEUSY-24-T4", "type": "limit", "yes_price": 30};

const msgString = timestampStr + method + path;

console.log(msgString);

const sig = signPssText(privateKey, msgString);

const headers = {
    'KALSHI-ACCESS-KEY': '164c4e3e-f653-4847-b962-bc4975b91ddc',
    'KALSHI-ACCESS-SIGNATURE': sig,
    'KALSHI-ACCESS-TIMESTAMP': timestampStr,
    'Content-Type': 'application/json'
};

axios.post(baseUrl + path, body, { headers })
    .then(response => {
        console.log("Status Code:", response.status);
        console.log("Response Body:", response.data);
    })
    .catch(error => {
        console.error("Error:", error.message);
        console.log(error.response.data);
    });
```

Updated 4 months ago

[Test In The Demo Environment](/reference/creating-a-demo-account)[Rate Limits and Tiers](/reference/tiers-and-rate-limits-1)Did this page help you?YesNo

================================================================================

# Rate Limits and Tiers

Source: https://trading-api.readme.io/reference/tiers-and-rate-limits-1
Extraction Method: playwright
Components: table(1)

# Rate Limits and Tiers

### Access tiers:

Tier | Read | Write
--- | --- | ---
Basic | 10 per second | 5 per second
Advanced | 30 per second | 30 per second
Premier | 100 per second | 100 per second
Prime | 100 per second | 400 per second

• Qualification for tiers

Basic: Completing signup
Advanced: Completing https://forms.gle/iMhGvPZ1yU173jk2A
Premier: 3.75% of exchange traded volume in a given month
Prime: 7.5% of exchange traded volume in a given month
• In addition to the volume targets, technical competency is a requirement for Premier/Prime access. Before providing access to the Premier/Prime tiers, the Exchange will establish that the trader/trading entity has the following requirements met:

Knowledge of common security practices for API usage.
Proficiency in setting up monitoring for API usage, and ability to monitor API usage in near real-time.
Understanding and implementation of rate limiting and throttling mechanisms imposed by the API, and the ability to self-limit load.
Awareness of legal and compliance aspects related to API usage.
• Only the following APIs fall under the write limit, for the batch APIs, each item in the batch is considered 1 transaction with the sole exception of BatchCancelOrders, where each cancel counts as 0.2 transactions. 

BatchCreateOrders
BatchCancelOrders
CreateOrder
CancelOrder
AmendOrder
DecreaseOrder
• We reserve the right to downgrade your API rate limit tier from Prime and Premier when you have shown lack of activity in the previous period

Updated 3 months ago

What’s Next
• Best practices and references

Did this page help you?YesNo

================================================================================

# Changelog Instructions

Source: https://trading-api.readme.io/reference/keeping-up-with-the-changelog
Extraction Method: playwright

# Changelog Instructions
You can subscribe to the rss changelog at https://trading-api.readme.io/changelog.rss if you'd like to stay ahead of breaking changes.

You can reference the pending API spec under the "version" dropdown menu at the top left. When the actual API is upgraded to this new version, you will see the version marked as "Stable" in the drop-down menu and become the new default on the landing page.

This changelog is a work in progress. As always, we welcome any feedback in our Discord #dev channel!

Updated 4 months ago

[Rate Limits and Tiers](/reference/tiers-and-rate-limits-1)[Kalshi Glossary](/reference/terms)Did this page help you?YesNo

================================================================================

# Kalshi Glossary

Source: https://trading-api.readme.io/reference/terms
Extraction Method: playwright

# Kalshi Glossary
Here are some core terminologies used in Kalshi exchange

• Market:A single binary market. This is a low level object which rarely will need to be exposed on its own to members. The usage of the term “market” here is consistent with how it’s used in the backend and API.
• Event: An event is a collection of markets and the basic unit that members should interact with on Kalshi.
• Series:A series is a collection of related events. The following should hold true for events that make up a series:

Each event should look at similar data for determination, but translated over another, disjoint time period.
Series should never have a logical outcome dependency between events.
Events in a series should have the same ticker prefix.
• Please see the "Timeline and Payout" dropdown on a market's page to find the Market, Event, and Series tickers.  Note that the market ticker will depend on which market you are looking at on that page. For example, Trump  and Harris are each their own market.

Updated 4 months ago

What’s Next
• market

Did this page help you?YesNo

================================================================================

# Market Data Feed

Source: https://trading-api.readme.io/reference/ws
Extraction Method: playwright
Components: code_block(57)

# Market Data Feed
Receive websockets notifications for updates on Kalshi.

# Protocol overview
Our websockets api is only served over an encrypted connection.

There is a single endpoint to establish WS connections: wss://api.elections.kalshi.com/trade-api/ws/v2.

We provide multiple channels of information over a single connection. So after establishing a WS connection, the client has the freedom to chose which channels they are interested in at any given moment. To express the intention of receiving messages for a specific channel the client has to send subscription messages that will be defined latter on in this document.

This endpoint only can be used by signed-up users (private channels only).

The communication between the user (client) and Kalshi's backend (server) is async. All the messages exchanged should be encoded in JSON format.

We call messages in the client -> server direction commands, these commands specify the set of message types and specific markets the client is interested on.

Typically, the client starts the connection and sends commands to the server and eventually receives messages related to the commands whenever there is an update on the server.

Example:

```
(cli => srv)
(srv => cli)

=> cmd1
=> cmd2
<= msg_related_to_cmd_2
<= msg_related_to_cmd_1
<= msg_related_to_cmd_2
...
```

# Connecting
You can connect to our PROD websocket api at wss://api.elections.kalshi.com/trade-api/ws/v2 by using API key authentication.

Note that since user-password authentication is no longer supported the /trade-api/v2/login endpoint is not needed when connecting to the websocket api.

# Commands
The initial version of the protocol provides only subscription commands.

Eventually, we may want to offer a complete trading API through WebSocket, but, for now, you should continue using the REST API for trading, while the WS interface provides a stream of notifications/updates.

Without WS, you would have to be constantly polling the GET end-points from api v2 to keep yourself up to date with what is going on in the markets.

Each command uses the following format:

JSON
```
{
	"id": <int>,     // Unique ID of the command request.
	"cmd": <string>, // Command name: "subscribe" or "update_subscription" or "unsubscribe".
	"params": {...}  // Params that are specific to the given cmd.
}
```

Given that our protocol is async, we use the id field to correlate commands with further data messages from the server. When the client includes an id in a command, the server returns that id value in messages related to that command, just so you could recognize them in the message stream. The id is generated by the client and should be unique within a WS session.

The simplest way to use it would be to start from 1 and then increment the value for every new command sent to the server. If the id is set to 0, the server treats it the same way as if there was no id.

## Command "subscribe"
Subscription to one or many channels. Example:

JSON
```
{"id": 1,"cmd": "subscribe","params": {"channels": ["orderbook_delta", "ticker"], "market_ticker": "CPI-22DEC-TN0.1"}}
```

If the subscription is successful, the client will receive a separate "subscribed" message for each channel in the "channels" param field of the "subscribe" message. These are confirmation messages to indicate that the subscription was accepted successfully. The order of those messages is not guaranteed, as the protocol is async.

Note that the ID will be the same in both message, as they "respond" to the same command.

JSONJSON
```
{
	"id": 1,
	"type": "subscribed",
	"msg": {
		"channel": "orderbook_delta",
		"sid": 1
	}
}
```

```
{
	"id": 1,
	"type": "subscribed",
	"msg": {
		"channel": "ticker",
		"sid": 2
	}
}
```

Important notes:

• You can only subscribe a single time to any channel.
• Some channels support subscribing to all markets, which is indicated by not passing any market ticket (more details will be provided in next sections).

If you retry the subscription message in the beginning of this section, but using "id": 2. Then you should get the error below as a response:

JSON
```
{"type":"error","id":2,"msg":{"code":6,"msg":"Already subscribed"}}
```

Each established subscription is identified by another ID (sid) returned by the server.

This subscription ID can later be used by the client to cancel the subscription (equals to unsubscribe) or to update the subscription adding or removing markets.

The subscription id (sid) is also used in messages sent by the server within each subscription so you can identify which message belong to which subscription when you receive them.

One or both of the subscription attempts can fail. For every failure, the server returns an error message, the format of which is described later on this page.

### Subscription Modes
The subscribe command allows for three different subscription modes:

• All markets: Do not pass "market_ticker" or "market_tickers". You will get all fills for you account.
• List of markets: Pass the list of markets on "market_tickers". You will get updates only for this list of markets.
• Single market: Pass a single market ticker on "market_ticker". You will get updates only for this market.

Important notes:

• Availability of the "All markets" mode will depend on the specific channel, this is disclosed in the specific channel sections latter on.
• When the "All markets" mode is supported it will automatically track new markets that happen to open after your subscription was initiated.

## Command "unsubscribe"
The client can cancel more than one or more subscriptions at once:

JSON
```
{"id": 124,"cmd": "unsubscribe","params": {"sids": [1, 2]}}
```

Confirmation messages are sent to the client independently, and, again, the order is not guaranteed:

JSONJSON
```
{
	"sid": 2,
	"type": "unsubscribed"
}
```

```
{
	"sid": 1,
	"type": "unsubscribed"
}
```

## Command "update_subscription"
The client can update an existing subscription. The update action should be specified in params in the “action” field.

All the channels (besides the "fill" channel) allow updates and supports two types of actions: add_markets and delete_markets.

Updating a subscription to include new markets is preferred over starting new subscriptions.

JSON
```
{
	"id": 124,
	"cmd": "update_subscription",
	"params": {
		"sids": [456], // Exactly one sid is required, even though it is an array
		"market_tickers": ["<string>", ..., "<string>"], // market_ticker is also supported for a single market
		"action": "add_markets|delete_markets"
	}
}
```

In case of success an "ok" message will be received containing the list of market tickers after the update:

JSON
```
{
	"id": 123,
	"sid": 456,
	"seq": 222,
	"type": "ok",
    "market_tickers": ["<string>", ..., "<string>"] // full list of market_tickers this subscription is tracking
}
```

# Client-Side Recovery
The client should handle unexpected behavior in the following manner:

• Connection Closed:
Attempt to reconnect periodically. After successful reconnect, immediately resubscribe to all previously subscribed channels. Also, re-send all subscription commands from before the disconnection.
• Server-Forced Unsubscription
Immediately attempt to re-subscribe to channel. If response is an error, handle it .
• Subscribe Command Not Confirmed by Server
If the client does not receive a confirmation during a predefined window, it should close the connection and attempt to reconnect.
• Connection Health Deteriorates
At any indication of an unhealthy connection, the client will close the connection and attempt to reconnect as described above.

# Server messages
All specific message types are described in detail below and later in the "Subscription Channels" section.

## Server message format
This section describes the general structure of messages.

The fields market as Required should be sent when responding to client commands or sending messages in subscription channels.

JSON
```
{
	"id": <int>,      // Optional command ID
	"sid": <int>,     // Optional subscription ID (described below)
	"seq": <int>,     // Optional sequence number (described below)
	"type": <string>, // Required message type (described below)
	"msg": {...}      // Required body of the message
}
```

The id field is optional and only included in a server message if the client provided it in the corresponding command.

When a channel subscription is established, messages within the channel will not have the id field. Instead, we use sid to identify the channel.

## Error messages
Sometimes commands can't be executed on the server.

For example, a client cannot subscribe to a channel if the client is already subscribed to that channel (besides the fill channel where that is allowed). Or, symmetrically, it's impossible to cancel a non-existent subscription.

Here is an example error message that the server returns upon an attempt to open a second subscription to the same channel:

JSON
```
{
	"id": 123,
	"type": "error",
	"msg": {
		"code": 6,
		"msg": "Already subscribed"
	},
}
```

# Subscription Channels
A subscription channel is a feed of logically related messages. It can include, for example, all trades on a specific market, or all orderbook offers on a specific market.

We are free to define channels and their logic however we see fit. Though, it's easier to reason about a channel if its purpose is clearly defined.

Below is a provisional list of channels. New channels will be added progressively.

Channels for a signed in user:

• orderbook_delta: price level updates on a market.
• ticker: market price ticks.
• trade: public trades.
• fill: user fills.

Important observation: We standardize the channels with singular name form.

If you try to subscribe to an unexisting channel you should receive this message:

JSON
```
{
	"id": 123,
	"type": "error",
	"msg": {
		"code": 8,
		"msg": "Unknown channel name"
	},
}
```

## Snapshot + Deltas
Some channels have to provide data in a highly reliable way so that the client could build a correct and consistent view from the received messages at any time.

Take, for example, the orderbook_delta channel (which is going to be detailed in the next section). There are two types of messages that can be received from the server in an orderbook_delta subscription.

• A "snapshot": a complete view of the order book.
• A "delta": an update to be applied to the current view of the order book.

Any missed "delta" message can result in a wrong state of the world on the client. To avoid the problem, we use sequential numbering for all snapshots and updates. The number is included as seq field in every message.

The server ensures that, within a channel, messages are sent strictly sequentially. So the client would receive the snapshot in a message with seq: 1, then an update message with seq: 2, then all other updates with seq values 3, 4, 5, etc. When the client detects a gap in the numbering, it has to re-subscribe to the channel and start again from a snapshot. Otherwise, the client might see wrong info.

If we don't need a snapshot for a particular channel and don't care if any message is accidentally lost, then you don't have to use the seq feature. Whether a channel is seq-enabled or not will be explicitly noted below.

## Order Book channel
Channel: orderbook_delta

Purpose: A complete view of the order book's aggregated price levels on a given market and all further updates to it.

Subscription command (client => server)

Schema:

JSON
```
{
	"id": <int>, // Required: Sequential command id maintained by the client.
	"cmd": "subscribe", // Required: Specifies the subscription operation.
	"params": {
		"channels": ["orderbook_delta"], // Required: Specifies the orderbook_delta channel.
		"market_tickers": ["<string>", "<string>", ...] // Required: Specifies the list of markets you wanna listen to.
    }
}
```

This channel does not support the "All Markets" mode, it only supports "List of Markets" mode. So you always have to pass the list of markets you are subscribing to.

Example:

JSON
```
{"id": 23,"cmd": "subscribe","params": {"channels": ["orderbook_delta"], "market_tickers": ["FED-23DEC-T3.00", "CORIVER-2024-T1030"]}}
```

After the subscription is established, first, the client receives a snapshot. An example for the orderbook_snapshot message is shown below:

Ordebook snapshot message (server => client)

Schema:

JSON
```
{
	"sid": <int>, // Required: Id of the subscription.
	"type": "orderbook_snapshot", // Required: Message identifier, what you use to recognize this message type that arrive in your websocket connection.
	"seq": 1, // Required: Sequential number, should be checked if you wanna guarantee you received all the messages.
	"msg": {
        "market_ticker": <string>, // Required: Market_ticker string, what you use to differentiate updates for different markets.
		"yes": [ 
			// Optional: This key will not exist if there is no Yes offers in the orderbook.
			// In case it exists there will be many price levels, so for compactness, every element in the list is 
			// an array, with two integers not an object.
			[<int>, <int>], // [Price in cents, Number of resting contracts]
			...        
			[<int>, <int>]
		],
		"no": [ 
			... // Optional. Same format as "yes" but for the NO side of the orderbook.
		]
	}
}
```

Example:

JSON
```
{
	"type": "orderbook_snapshot",
	"sid": 2,
	"seq": 2,
	"msg": {
		"market_ticker": "FED-23DEC-T3.00",
		"yes": [
			[8, 300],
			[22, 333]
		],
		"no": [
			[54, 20],
			[56, 146]
		]
	}
}
```

The client is expected to store the orderbook_snapshot and then keep listening for incoming "orderbook_delta" messages.

Orderbook delta message (server => client)

Schema:

JSON
```
{
	"type": "orderbook_delta", // Required: Message identifier, what you use to recognize the message type for messages that arrive in your websocket connection.
	"sid": <int>, // Required: Id of the subscription.
	"seq": <int>, // Required: Sequential number, should be checked if you wanna guarantee you received all the messages.
	"msg": {
		"market_ticker": <string>, // Required: Market_ticker string, what you use to differentiate updates on different markets.
		"price": <int>, // Required: Indicates the price level that is being changed in cents
		"delta": <int>, // Required: Positive means increase, negative means decrease
		"side": <string> // Required: "yes" or "no" to indicate the side of the orderbook that changed
	}
}
```

Example:

JSON
```
{
	"type": "orderbook_delta",
	"sid": 2,
	"seq": 3,
	"msg": {
		"market_ticker": "FED-23DEC-T3.00",
		"price": 96,
		"delta": -54,
		"side": "yes"
	}
}
```

The message above signals that the number of resting contracts at price 23 for Yes contracts on this market is now 88 contracts, which is 100 - 22.

Important note: You should still be tracking "orderbook_snapshot" messages as the subscription can update the server can resend the full state of the orderbook in case there are multiple changes at the same avoid. It can pack multiple delta messages in a single "orderbook_snapshot" message. In that case you should throw away whatever view of the orderbook you had and use the content of the message as the current state.

## [DEPRECATED] Ticker channel
Channel: ticker

Purpose: The list price ticker for a given market.

No snapshot is required. The server just sends the last price on the market when the price changes. On an active market, when the price changes a few times per second, only the most recent change is sent for that second.

Subscription command (client => server)

Schema:

JSON
```
{
	"id": <int>, // Required: Sequential command id maintained by the client.
	"cmd": "subscribe", // Required: Specifies the subscription operation.
	"params": {
		"channels": ["ticker"], // Required: Specifies the ticker channel.
		"market_tickers": ["<string>", ..., "<string>"] // Not required: If you do not pass this field it will subscribe to ticker updates on all markets. If you do it will only send updates for the list of markets provided.
	}
}
```

This channel supports two subscription modes:

List of markets mode:

JSON
```
{
	"id": 2,
	"cmd": "subscribe",
	"params": {
		"channels": ["ticker"],
		"market_tickers": ["FED-23DEC-T3.00", "CORIVER-2024-T1030"]
	}
}
```

All markets mode:

JSON
```
{
	"id": 2,
	"cmd": "subscribe",
	"params": {
		"channels": ["ticker"]
	}
}
```

Ticker message (server => client)

A message with a ticker update from the server:

Schema:

JSON
```
{
	"type": "ticker", // Required: Message identifier, what you use to recognize this message type that arrive in your websocket connection.
 	"sid": <int>, // Required: Id of the subscription.
 	"msg": {
		"market_ticker": <string>, // Required: Market_ticker string, what you use to differentiate updates for different markets.
		"price": <int>, // Between 1 and 99 (inclusive)
		"yes_bid": <int>, // Between 1 and 99 (inclusive)
		"yes_ask": <int>, // Between 1 and 99 (inclusive)
		"volume": <int>, // Number of individual contracts traded on the market so far YES and NO count separately
		"open_interest": <int>, // Number of active contracts in the market currently
		"dollar_volume": <int>, // Number of dollars traded in the market so far
		"dollar_open_interest": <int>, // Number of dollars positioned in the market currently
		"ts": <int> // Unix timestamp for when the update happened (in seconds)
	}
}
```

Example:

JSON
```
{
	"type": "ticker",
	"sid": 11,
	"msg": {
		"market_ticker": "FED-23DEC-T3.00",
		"price": 48,
		"yes_bid": 45,
		"yes_ask": 53,
		"volume": 33896,
		"open_interest": 20422,
		"dollar_volume": 16948,
		"dollar_open_interest": 10211,
		"ts": 1669149841
	}
}
```

A ticker message also will be sent whenever there is a new trade or the bid / ask values move on any of the markets tracked by the subscription.

## Ticker V2 channel
Channel: ticker_v2

Purpose: Update the client with the latest bid/ask, price, volume, open interest changes.

The difference from the older version (ticker) is that it only emits fields that have changed and the trade based fields are delta-based.

To initiatialize the state, you should call our REST API to retrieve it.

Subscription command (client => server)

Schema:

JSON
```
{
	"id": <int>, // Required: Sequential command id maintained by the client.
	"cmd": "subscribe", // Required: Specifies the subscription operation.
	"params": {
		"channels": ["ticker_v2"], // Required: Specifies the ticker_v2 channel.
		"market_tickers": ["<string>", ..., "<string>"] // Not required: If you do not pass this field it will subscribe to ticker updates on all markets. If you do it will only send updates for the list of markets provided.
	}
}
```

This channel supports two subscription modes:

List of markets mode:

JSON
```
{
	"id": 2,
	"cmd": "subscribe",
	"params": {
		"channels": ["ticker_v2"],
		"market_tickers": ["FED-23DEC-T3.00", "CORIVER-2024-T1030"]
	}
}
```

All markets mode:

JSON
```
{
	"id": 2,
	"cmd": "subscribe",
	"params": {
		"channels": ["ticker_v2"]
	}
}
```

Ticker V2 message (server => client)

A message with a ticker_v2 update from the server:

Schema:

JSON
```
{
	"type": "ticker_v2", // Required: Message identifier, what you use to recognize this message type that arrive in your websocket connection.
 	"sid": <int>, // Required: Id of the subscription.
 	"msg": {
		"market_ticker": <string>, // Required: Market_ticker string, what you use to differentiate updates for different markets.
		"price": <int>, // Optional: Only emitted when there has been a trade since the last message. Between 1 and 99 (inclusive)
		"yes_bid": <int>, // Optional: Only emitted when there has been a bid/ask change since the last message. Between 1 and 99 (inclusive)
		"yes_ask": <int>, // Optional: Only emitted when there has been a bid/ask change since the last message. Between 1 and 99 (inclusive)
		"volume_delta": <int>, // Optional: Only emitted when there has been a trade since the last message. Delta of individual contracts traded on the market so far YES and NO count separately
		"open_interest_delta": <int>, // Optional: Only emitted when there has been a trade since the last message. Delta of active contracts in the market currently
		"dollar_volume_delta": <int>, // Optional: Only emitted when there has been a trade since the last message. Delta of number of dollars traded in the market so far
		"dollar_open_interest_delta": <int>, // Optional: Only emitted when there has been a trade since the last message. Delta of number of dollars positioned in the market currently
		"ts": <int> // Unix timestamp for when the update happened (in seconds)
	}
}
```

Example:

JSON
```
{
	"type": "ticker",
	"sid": 11,
	"msg": {
		"market_ticker": "FED-23DEC-T3.00",
		"price": 48,
		"yes_bid": 45,
		"yes_ask": 53,
		"volume_delta": 33896,
		"open_interest_delta": 20422,
		"dollar_volume_delta": 16948,
		"dollar_open_interest_delta": 10211,
		"ts": 1669149841
	}
}
```

## Trade channel
Channel: trade

Purpose: Update the client with the most recent trades that occur in the markets that the client is interested on.

The subscription process is similar to the ticker channel, the client subscription specifying the market_tickers he is interested on and the server will start sending trade data messages.

Subscription command (client => server)

Schema:

JSON
```
{
	"id": <int>, // Required: Sequential command id maintained by the client.
	"cmd": "subscribe", // Required: Specifies the subscription operation.
	"params": {
		"channels": ["trade"], // Required: Specifies the trade channel.
		"market_tickers": [<string>, ..., <string>]   // Not required: If you do not pass this field it will subscribe to trade updates on all markets. If you do it will only send updates for the list of markets provided.
	}
}
```

This channel supports two subscription modes:

List of markets mode:

JSON
```
{
	"id": 2,
	"cmd": "subscribe",
	"params": {
		"channels": ["trade"],
		"market_tickers": ["FED-23DEC-T3.00", "HIGHNY-22DEC23-B53.5"]
  	}
}
```

All markets mode:

JSON
```
{
	"id": 2,
	"cmd": "subscribe",
	"params": {
		"channels": ["trade"]
  	}
}
```

Trade message (server => client)

A trade message will be sent for each trade that happens on the server for the markets included in the subscription. Regardless of whether you participated in the trade or not, this channel exposes public trades.

For security reason, fields that could be used to potentially identify the users or orders involved in the trades like user, order or trade ids are intentionally removed from the response.

Each trade message is equivalent to an entry in the GetTrades endpoint from the trade api.

Schema:

JSON
```
{
	"type": "trade", // Required: Message identifier, what you use to recognize this message type that arrive in your websocket connection.
 	"sid": <int>, // Required: Id of the subscription.
 	"msg": {
		"market_ticker": <string>, // Ticker for the market that this trade belongs to. This is what you use to differentiate updates for different markets.
		"yes_price": <int>, // Price for the yes side. Between 1 and 99 (inclusive).
		"no_price": <int>, // Price for the no side. Between 1 and 99 (inclusive).
		"count": <int>, // Number of contracts traded.
		"taker_side": <string>, // Side of the taker user on this trade. Either "yes" or "no".
		"ts": <int> // Unix timestamp for when the update happened (in seconds).
	}
}
```

Example:

JSON
```
{
	"type": "trade",
	"sid": 11,
	"msg": {
		"market_ticker": "HIGHNY-22DEC23-B53.5",
		"yes_price": 36,
		"no_price": 64,
		"count": 136,
		"taker_side": "no",
		"ts": 1669149841
	}
}
```

## Fill channel
Channel: fill

Purpose: Update the client with the most recent fills, that means trades in that occur in the markets that the client is interested on.

The subscription process is similar to the ticker channel, the client subscription specifying the market_tickers he is interested on and the server will start sending trade data messages.

Subscription command (client => server)

Schema:

JSON
```
{
	"id": <int>, // Required: Sequential command id maintained by the client.
	"cmd": "subscribe", // Required: Specifies the subscription operation.
	"params": {
		"channels": ["fill"], // Required: Specifies the fill channel.
		"market_ticker": <string>,  // Not required: If you do not pass this field it will. If you do it specifies a single market to be subscribed to.
		"market_tickers": <string> // Not required: If you do not pass this field it will subscribe to ticker updates on all markets. If you do it will only send updates for the list of markets provided.
	}
}
```

This channel supports all subscription modes:

Single market mode:

JSON
```
{
	"id": 2,
	"cmd": "subscribe",
	"params": {
		"channels": ["fill"],
		"market_ticker": "CPI-22DEC-TN0.1"
	}
}
```

List of markets mode:

JSON
```
{
	"id": 2,
	"cmd": "subscribe",
	"params": {
		"channels": ["fill"],
		"market_tickers": ["CPI-22DEC-TN0.1", "INXY-23DEC29-T2700"]
	}
}
```

All markets mode:

JSON
```
{
	"id": 2,
	"cmd": "subscribe",
	"params": {
		"channels": ["fill"]
	}
}
```

Fill message (server => client)

A fill message will be sent for each trade that happens for your account on the server limited to the markets that are included in the subscription.

Since this channel is private it will have all the identifiers so you can uniquely recognize each trade.

Each fill message is equivalent to an entry in the GetFills endpoint from the trade api.

Schema:

JSON
```
{
	"type": "fill", // Required: Message identifier, what you use to recognize this message type that arrive in your websocket connection.
 	"sid": <int>,   // Required: Id of the subscription.
 	"msg": {
		"trade_id": <string>, // Unique identifier for fills. This is what you use to differentiate fills.
		"order_id": <string>, // Unique identifier for orders. This is what you use to differentiate fills for different orders.
		"market_ticker": <string>, // Unique identifier for markets. This is what you use to differentiate fills for different markets.
		"is_taker": <bool>, // If you were a taker on this fill.
		"side": <string>, // Side of your fill. Either "yes" or "no".
		"yes_price": <int>, // Price for the yes side of the fill. Between 1 and 99 (inclusive).
		"no_price": <int>, // Price for the no side of the fill. Between 1 and 99 (inclusive).
		"count": <int>, // Number of contracts filled.
		"action": <string>, // Action that initiated the fill. Either "buy" or "sell".
		"ts": <int> // Unix timestamp for when the update happened (in seconds).
	}
}
```

Example:

JSON
```
{
	"type": "fill",
	"sid": 13,
	"msg": {
		"trade_id": "d91bc706-ee49-470d-82d8-11418bda6fed",
		"order_id": "ee587a1c-8b87-4dcf-b721-9f6f790619fa",
		"market_ticker": "HIGHNY-22DEC23-B53.5",
		"is_taker": true,
		"side": "yes",
		"yes_price": 75,
		"no_price": 25,
		"count": 278,
		"action": "buy",
		"ts": 1671899397
	}
}
```

## Market Lifecycle V2 channel
Channel: market_lifecycle_v2

Purpose: Update the client with new market lifecycle events of the following types: open, (un-)pause, close, determination and settlement with corresponding details for each event.

The difference from the older version (market_lifecycle) is that it only emits fields that correspond to the event_type and does not repeatedly remit fields that did not change for the market.

Subscription command (client => server)

Schema:

JSON
```
{
	"id": <int>, // Required: Sequential command id maintained by the client.
	"cmd": "subscribe", // Required: Specifies the subscription operation.
	"params": {
		"channels": ["market_lifecycle_v2"] // Required: Specifies the market_lifecycle_v2 channel.
	}
}
```

This channel only supports the All markets mode:

JSON
```
{
	"id": 2,
	"cmd": "subscribe",
	"params": {
		"channels": ["market_lifecycle_v2"]
	}
}
```

market_lifecycle_v2 message (server => client)

A market_lifecycle_v2 message will be sent for every market on each of the following events:

1. (event_type: created) When a new market is created. For this case, an additional field named additional_metadata containing the market metadata will be emitted.
The fields here directly map to the ones in They directly map to the fields on https://trading-api.readme.io/reference/getmarket
2. (event_type: deactivated) When a market's trading is paused
3. (event_type: activated) When a market's trading is un-paused
4. (event_type: close_date_updated) When a market's close date is updated (early close)
5. (event_type: determined) When a market is determined
6. (event_type: settled) When a market is settled

Schema:

JSON
```
{
	"type": "market_lifecycle_v2", // Required: Message identifier, what you use to recognize this message type that arrive in your websocket connection.
 	"sid": <int>,   // Required: Id of the subscription.
 	"msg": {
		"event_type": <string>, // Field to annotate which of the event type this event is for
		"market_ticker": <string>, // Unique identifier for markets. This is what you use to differentiate updates for different markets.
		"open_ts": <int>, // Optional: This key will ONLY exist when the market is created. Unix timestamp for when the market opened (in seconds).
		"close_ts": <int>, // Optional: This key will ONLY exist when the market is created OR when the close date is updated. Unix timestamp for when the market is scheduled to close (in seconds). Will be updated in case of early determination markets.
		"result": <string>, // Optional: This key will ONLY exist when the market is determined. Result of the market.
		"determination_ts": <int>, // Optional: This key will ONLY exist when the market is determined. Unix timestamp for when the market is determined (in seconds).
		"settled_ts": <int>, // Optional: This key will ONLY exist when the market is settled. Unix timestamp for when the market is settled (in seconds).
		"is_deactivated": <bool>, // Optional: This key will ONLY exist when the market is paused/ unpaused. Boolean flag to indicate if trading is paused on an open market. This should only be interpreted for an open market.
		"additional_metadata": { // Optional: This key will only be emitted when the market is created.
			"name": <string>, 
			"title": <string>,
			"yes_sub_title": <string>,
			"no_sub_title": <string>,
			"rules_primary": <string>,
			"rules_secondary": <string>,
			"can_close_early": <bool>,
			"expected_expiration_ts": <int>,
			"strike_type": <string>,
			"floor_strike": <string>,
			"cap_strike": <bool>,
			"custom_strike": <object>,    
        }    
    }
}
```

Example:

JSON
```
{
	"type": "market_lifecycle_v2",
	"sid": 13,
	"msg": {
		"market_ticker": "INXD-23SEP14-B4487",
		"event_type": "created",
		"open_ts": 1694635200,
		"close_ts": 1694721600
    }
}
```

event_lifecycle message (server => client)

An event_lifecycle message will be sent for when the event is created.

Schema:

JSON
```
{
	"type": "event_lifecycle", // Required: Message identifier, what you use to recognize this message type that arrive in your websocket connection.
 	"sid": <int>,   // Required: Id of the subscription.
 	"msg": {
		"event_ticker": <string>, // Unique identifier for the event being created.
		"title": <string>, // Title of event
		"sub_title": <string>, // Subtitle of event
		"collateral_return_type": <string>, // Collateral return type, MECNET or DIRECNET of the event. Empty if there is no collateral return scheme for the event.
		"series_ticker": <string>, // Series ticker for the event.
		"strike_date": <int> // Optional: String to indicate the strike period of the event if there is one.
		"strike_period": <string> // Optional: String to indicate the strike period of the event if there is one.
    }
}
```

Example:

JSON
```
{
	"type": "event_lifecycle",
	"sid": 5,
	"msg": {
		"event_ticker": "INXD-23SEP14", 
		"title": "INX title",
		"sub_title": "INX subtitle",
		"collateral_return_type": "DIRECNET",
		"series_ticker": "INXD",
		"strike_date": 1694721600
    }
}
```

## [DEPRECATED] Market Lifecycle channel
Channel: market_lifecycle

Purpose: Update the client with new market lifecycle events of the following types: open, pause, close, determination and settlement with corresponding details for each event.

Subscription command (client => server)

Schema:

JSON
```
{
	"id": <int>, // Required: Sequential command id maintained by the client.
	"cmd": "subscribe", // Required: Specifies the subscription operation.
	"params": {
		"channels": ["market_lifecycle"] // Required: Specifies the market lifecycle channel.
	}
}
```

This channel only supports the All markets mode:

JSON
```
{
	"id": 2,
	"cmd": "subscribe",
	"params": {
		"channels": ["market_lifecycle"]
	}
}
```

market_lifecycle message (server => client)

A market_lifecycle message will be sent for every market on each of the following events:

1. When a new market is created. For this case, an additional field named additional_metadata containing the market metadata will be emitted.
The fields here directly map to the ones in They directly map to the fields on https://trading-api.readme.io/reference/getmarket
2. When a market's trading is paused
3. When a market's close date is updated (early close)
4. When a market is determined
5. When a market is settled

Schema:

JSON
```
{
	"type": "market_lifecycle", // Required: Message identifier, what you use to recognize this message type that arrive in your websocket connection.
 	"sid": <int>,   // Required: Id of the subscription.
 	"msg": {
		"market_ticker": <string>, // Unique identifier for markets. This is what you use to differentiate updates for different markets.
		"open_ts": <int>, // Unix timestamp for when the market opened (in seconds).
		"close_ts": <int>, // Unix timestamp for when the market is scheduled to close (in seconds). Will be updated in case of early determination markets.
		"determination_ts": <int>, // Optional: This key will not exist before the market is determined. Unix timestamp for when the market is determined (in seconds).
		"settled_ts": <int>, // Optional: This key will not exist before the market is settled. Unix timestamp for when the market is settled (in seconds).
		"result": <string>, // Optional: This key will not exist before the market is determined. Result of the market.
		"is_deactivated": <bool>, // Boolean flag to indicate if trading is paused on an open market. This should only be interpreted for an open market.
		"additional_metadata": { // Optional: This key will only be emitted when the market is created.
			"name": <string>, 
			"title": <string>,
			"yes_sub_title": <string>,
			"no_sub_title": <string>,
			"rules_primary": <string>,
			"rules_secondary": <string>,
			"can_close_early": <bool>,
			"expected_expiration_ts": <int>,
			"strike_type": <string>,
			"floor_strike": <string>,
			"cap_strike": <bool>,
			"custom_strike": <object>,    
        }    
    }
}
```

Example:

JSON
```
{
	"type": "market_lifecycle",
	"sid": 13,
	"msg": {
		"market_ticker": "INXD-23SEP14-B4487", 
		"open_ts": 1694635200,
		"close_ts": 1694721600,
		"determination_ts": 1694722100,
		"settled_ts": 0,
		"result": "no",
		"is_deactivated": false
    }
}
```

event_lifecycle message (server => client)

An event_lifecycle message will be sent for when the event is created.

Schema:

JSON
```
{
	"type": "event_lifecycle", // Required: Message identifier, what you use to recognize this message type that arrive in your websocket connection.
 	"sid": <int>,   // Required: Id of the subscription.
 	"msg": {
		"event_ticker": <string>, // Unique identifier for the event being created.
		"title": <string>, // Title of event
		"sub_title": <string>, // Subtitle of event
		"collateral_return_type": <string>, // Collateral return type, MECNET or DIRECNET of the event. Empty if there is no collateral return scheme for the event.
		"series_ticker": <string>, // Series ticker for the event.
		"strike_date": <int> // Optional: String to indicate the strike period of the event if there is one.
		"strike_period": <string> // Optional: String to indicate the strike period of the event if there is one.
    }
}
```

Example:

JSON
```
{
	"type": "event_lifecycle",
	"sid": 5,
	"msg": {
		"event_ticker": "INXD-23SEP14", 
		"title": "INX title",
		"sub_title": "INX subtitle",
		"collateral_return_type": "DIRECNET",
		"series_ticker": "INXD",
		"strike_date": 1694721600
    }
}
```

## Multivariate channel
Channel: multivariate

Purpose: Update the client with new multivariate collection lookups

Subscription command (client => server)

Schema:

JSON
```
{
	"id": <int>, // Required: Sequential command id maintained by the client.
	"cmd": "subscribe", // Required: Specifies the subscription operation.
	"params": {
		"channels": ["multivariate"] // Required: Specifies the multivariate channel.
	}
}
```

This channel only supports the All markets mode:

JSON
```
{
	"id": 2,
	"cmd": "subscribe",
	"params": {
		"channels": ["multivariate"]
	}
}
```

multivariate_lookup message (server => client)

A multivariate_lookup message will be sent whenever there is a lookup on a multivariate market. Note that this channel is eventually consistent with the
market_lifecycle channel. The first time a lookup is recorded, you might receive the lookup message before the market_lifecycle message that corresponds to
the market creation.

Schema:

JSON
```
{
	"type": "multivariate_lookup", // Required: Message identifier, what you use to recognize this message type that arrive in your websocket connection.
 	"sid": <int>,   // Required: Id of the subscription.
 	"msg": {
		"collection_ticker": <string>,
		"event_ticker": <string>,
		"market_ticker": <string>, 
		"selected_markets": [
			{
				"event_ticker": <string>,
				"event_ticker": <string>,
				"side": <string>,
			}
        ]    
    }
}
```

Example:

JSON
```
{
	"type": "multivariate_lookup",
	"sid": 13,
	"msg": {
		"collection_ticker": "KXOSCARWINNERS-25",
		"event_ticker": "KXOSCARWINNERS-25C0CE5",
		"market_ticker": "KXOSCARWINNERS-25C0CE5-36353",
		"selected_markets": [
			{
				"event_ticker": "KXOSCARACTO-25",
				"market_ticker": "KXOSCARACTO-25-AB",
				"side": "yes"
			},
			{
				"event_ticker": "KXOSCARACTR-25",
				"market_ticker": "KXOSCARACTR-25-DM",
				"side": "yes"
			},
			{
				"event_ticker": "KXOSCARANIMATED-25",
				"market_ticker": "KXOSCARANIMATED-25-TWR",
				"side": "yes"
			}
		]
	}
}
```

# Heartbeats
We need a way to detect broken connections both on the client and the server sides. The WS protocol has standard ping/pong frames specifically for this purpose.

Server-side:
The server will send PING messages every 10 seconds to check for the connectivity with your client. Your client should respond with a PONG message or else the connection will be dropped on the server side.

Client-side:
The client should also send PING messages every 10 seconds to avoid trusting a stale connection in the client side. The programming languages usually support enabling heartbeat in the client, in such a way that you don't have to write the heartbeat messages yourself, if your programming language supports this we recommend that you enable it in order to have a reliable connection.

# For reference

• The Websocket Protocol (RFC 6455)
• Websocat CLI Tool

Updated about 2 months ago

[Kalshi Glossary](/reference/terms)[public](/reference/public)Did this page help you?YesNo

================================================================================

# GetApiVersion

Source: https://trading-api.readme.io/reference/getapiversion
Extraction Method: playwright

# GetApiVersion
gethttps://api.elections.kalshi.com/trade-api/v2/api_versionEndpoint for getting the current API version.

Response
# 200
Response bodyobjectversionstringrequiredAPI version.

Updated 3 months ago

[Market Data Feed](/reference/ws)[communications](/reference/communications-1)Did this page help you?YesNo

================================================================================

# GetCommunicationsID

Source: https://trading-api.readme.io/reference/getcommunicationsid-1
Extraction Method: playwright

# GetCommunicationsID
gethttps://api.elections.kalshi.com/trade-api/v2/communications/idEndpoint for getting the communications ID of the logged-in user.

Responses
# 200
Response bodyobjectcommunications_idstring
# 403Generic structure for API error responses.
Headersobjectcodestringdetailsstringmessagestring
# 500Generic structure for API error responses.
HeadersobjectcodestringdetailsstringmessagestringUpdated 5 months ago

[GetApiVersion](/reference/getapiversion)[GetQuotes](/reference/getquotes-1)Did this page help you?YesNo

================================================================================

# GetQuotes

Source: https://trading-api.readme.io/reference/getquotes-1
Extraction Method: playwright

# GetQuotes
gethttps://api.elections.kalshi.com/trade-api/v2/communications/quotesEndpoint for getting quotes

Query Paramscursorstringlimitint32market_tickerstringevent_tickerstringstatusstringquote_creator_user_idstringrfq_creator_user_idstringrfq_idstringResponses
# 200
Response bodyobjectcursorstringquotesarray of objectsquotesobjectaccepted_sidestringaccepted_tsdate-timecancellation_reasonstringcancelled_tsdate-timeconfirmed_tsdate-timecontractsint64created_tsdate-timecreator_idstringcreator_order_iduuidcreator_user_idstringexecuted_tsdate-timeidstringmarket_tickerstringno_bidint64rest_remainderbooleanPrivate Fields - included only when creator is the quoter

rfq_creator_idstringrfq_creator_order_iduuidPrivate Fields - included only when creator is the RFQ creator

rfq_creator_user_idstringrfq_idstringstatusstringupdated_tsdate-timeyes_bidint64
# 400Generic structure for API error responses.
Headersobjectcodestringdetailsstringmessagestring
# 403Generic structure for API error responses.
Headersobjectcodestringdetailsstringmessagestring
# 500Generic structure for API error responses.
HeadersobjectcodestringdetailsstringmessagestringUpdated 5 months ago

[GetCommunicationsID](/reference/getcommunicationsid-1)[CreateQuote](/reference/createquote-1)Did this page help you?YesNo

================================================================================

# CreateQuote

Source: https://trading-api.readme.io/reference/createquote-1
Extraction Method: playwright

# CreateQuote
posthttps://api.elections.kalshi.com/trade-api/v2/communications/quotesEndpoint for creating a quote in response to an RFQ

Query Paramsrfq_idstringyes_bidint64no_bidint64rest_remainderbooleantruefalseResponses
# 201
Response bodyobjectidstring
# 400Generic structure for API error responses.
Headersobjectcodestringdetailsstringmessagestring
# 500Generic structure for API error responses.
HeadersobjectcodestringdetailsstringmessagestringUpdated 5 months ago

[GetQuotes](/reference/getquotes-1)[GetQuote](/reference/getquote-1)Did this page help you?YesNo

================================================================================

# GetQuote

Source: https://trading-api.readme.io/reference/getquote-1
Extraction Method: playwright

# GetQuote
gethttps://api.elections.kalshi.com/trade-api/v2/communications/quotes/{quote_id}Endpoint for getting a particular quote

Path Paramsquote_idstringrequiredThe ID of the quote to get.

Responses
# 200
Response bodyobjectquoteobjectaccepted_sidestringaccepted_tsdate-timecancellation_reasonstringcancelled_tsdate-timeconfirmed_tsdate-timecontractsint64created_tsdate-timecreator_idstringcreator_order_iduuidcreator_user_idstringexecuted_tsdate-timeidstringmarket_tickerstringno_bidint64rest_remainderbooleanPrivate Fields - included only when creator is the quoter

rfq_creator_idstringrfq_creator_order_iduuidPrivate Fields - included only when creator is the RFQ creator

rfq_creator_user_idstringrfq_idstringstatusstringupdated_tsdate-timeyes_bidint64
# 400Generic structure for API error responses.
Headersobjectcodestringdetailsstringmessagestring
# 403Generic structure for API error responses.
Headersobjectcodestringdetailsstringmessagestring
# 404Generic structure for API error responses.
Headersobjectcodestringdetailsstringmessagestring
# 500Generic structure for API error responses.
HeadersobjectcodestringdetailsstringmessagestringUpdated 5 months ago

[CreateQuote](/reference/createquote-1)[DeleteQuote](/reference/deletequote-1)Did this page help you?YesNo

================================================================================

# DeleteQuote

Source: https://trading-api.readme.io/reference/deletequote-1
Extraction Method: playwright

# DeleteQuote
deletehttps://api.elections.kalshi.com/trade-api/v2/communications/quotes/{quote_id}Endpoint for deleting a quote, which means it can no longer be accepted.

Path Paramsquote_idstringrequiredThe ID of the quote to delete.

Responses``204No fields are returned on the response.

# 400Generic structure for API error responses.
Headersobjectcodestringdetailsstringmessagestring
# 403Generic structure for API error responses.
Headersobjectcodestringdetailsstringmessagestring
# 404Generic structure for API error responses.
Headersobjectcodestringdetailsstringmessagestring
# 500Generic structure for API error responses.
HeadersobjectcodestringdetailsstringmessagestringUpdated 5 months ago

[GetQuote](/reference/getquote-1)[AcceptQuote](/reference/acceptquote-1)Did this page help you?YesNo

================================================================================

# AcceptQuote

Source: https://trading-api.readme.io/reference/acceptquote-1
Extraction Method: playwright

# AcceptQuote
puthttps://api.elections.kalshi.com/trade-api/v2/communications/quotes/{quote_id}/acceptEndpoint for accepting a quote. This will require the quoter to confirm

Path Paramsquote_idstringrequiredThe quote being accepted.

Body Paramsaccepted_sidestringResponses``204No fields are returned on the response.

# 400Generic structure for API error responses.
Headersobjectcodestringdetailsstringmessagestring
# 403Generic structure for API error responses.
Headersobjectcodestringdetailsstringmessagestring
# 404Generic structure for API error responses.
Headersobjectcodestringdetailsstringmessagestring
# 500Generic structure for API error responses.
HeadersobjectcodestringdetailsstringmessagestringUpdated 5 months ago

[DeleteQuote](/reference/deletequote-1)[ConfirmQuote](/reference/confirmquote-1)Did this page help you?YesNo

================================================================================

# ConfirmQuote

Source: https://trading-api.readme.io/reference/confirmquote-1
Extraction Method: playwright

# ConfirmQuote
puthttps://api.elections.kalshi.com/trade-api/v2/communications/quotes/{quote_id}/confirmEndpoint for confirming a quote. This will start a timer for order execution

Path Paramsquote_idstringrequiredThe ID of the quote to confirm.

Responses``204No fields are returned on the response.

# 400Generic structure for API error responses.
Headersobjectcodestringdetailsstringmessagestring
# 403Generic structure for API error responses.
Headersobjectcodestringdetailsstringmessagestring
# 404Generic structure for API error responses.
Headersobjectcodestringdetailsstringmessagestring
# 500Generic structure for API error responses.
HeadersobjectcodestringdetailsstringmessagestringUpdated 5 months ago

[AcceptQuote](/reference/acceptquote-1)[GetRFQs](/reference/getrfqs-1)Did this page help you?YesNo

================================================================================

# GetRFQs

Source: https://trading-api.readme.io/reference/getrfqs-1
Extraction Method: playwright

# GetRFQs
gethttps://api.elections.kalshi.com/trade-api/v2/communications/rfqsEndpoint for getting RFQs

Query Paramscursorstringlimitint32market_tickerstringevent_tickerstringstatusstringcreator_user_idstringResponses
# 200
Response bodyobjectcursorstringrfqsarray of objectsrfqsobjectcancellation_reasonstringcancelled_tsdate-timecontractsint64created_tsdate-timecreator_idstringcreator_user_idstringidstringmarket_tickerstringrest_remainderbooleanPrivate Fields - included only when creator is the requester

statusstringupdated_tsdate-time
# 400Generic structure for API error responses.
Headersobjectcodestringdetailsstringmessagestring
# 403Generic structure for API error responses.
Headersobjectcodestringdetailsstringmessagestring
# 500Generic structure for API error responses.
HeadersobjectcodestringdetailsstringmessagestringUpdated 5 months ago

[ConfirmQuote](/reference/confirmquote-1)[CreateRFQ](/reference/createrfq-1)Did this page help you?YesNo

================================================================================

# CreateRFQ

Source: https://trading-api.readme.io/reference/createrfq-1
Extraction Method: playwright

# CreateRFQ
posthttps://api.elections.kalshi.com/trade-api/v2/communications/rfqsEndpoint for creating a new RFQ

Query Paramsmarket_tickerstringcontractsint64rest_remainderbooleantruefalseResponses
# 200
Response bodyobjectidstring
# 400Generic structure for API error responses.
Headersobjectcodestringdetailsstringmessagestring
# 403Generic structure for API error responses.
Headersobjectcodestringdetailsstringmessagestring
# 409Generic structure for API error responses.
Headersobjectcodestringdetailsstringmessagestring
# 500Generic structure for API error responses.
HeadersobjectcodestringdetailsstringmessagestringUpdated 5 months ago

[GetRFQs](/reference/getrfqs-1)[GetRFQ](/reference/getrfq-1)Did this page help you?YesNo

================================================================================

# GetRFQ

Source: https://trading-api.readme.io/reference/getrfq-1
Extraction Method: playwright

# GetRFQ
gethttps://api.elections.kalshi.com/trade-api/v2/communications/rfqs/{rfq_id}Endpoint for getting a single RFQ by id

Path Paramsrfq_idstringrequiredThe unique ID of the RFQ to get.

Responses
# 200
Response bodyobjectrfqobjectcancellation_reasonstringcancelled_tsdate-timecontractsint64created_tsdate-timecreator_idstringcreator_user_idstringidstringmarket_tickerstringrest_remainderbooleanPrivate Fields - included only when creator is the requester

statusstringupdated_tsdate-time
# 400Generic structure for API error responses.
Headersobjectcodestringdetailsstringmessagestring
# 404Generic structure for API error responses.
Headersobjectcodestringdetailsstringmessagestring
# 500Generic structure for API error responses.
HeadersobjectcodestringdetailsstringmessagestringUpdated 5 months ago

[CreateRFQ](/reference/createrfq-1)[DeleteRFQ](/reference/deleterfq-1)Did this page help you?YesNo

================================================================================

# DeleteRFQ

Source: https://trading-api.readme.io/reference/deleterfq-1
Extraction Method: playwright

# DeleteRFQ
deletehttps://api.elections.kalshi.com/trade-api/v2/communications/rfqs/{rfq_id}Endpoint for deleting an RFQ by ID

Path Paramsrfq_idstringrequiredThe ID of the RFQ to delete.

Responses``204No fields are returned on the response.

# 403Generic structure for API error responses.
Headersobjectcodestringdetailsstringmessagestring
# 404Generic structure for API error responses.
Headersobjectcodestringdetailsstringmessagestring
# 409Generic structure for API error responses.
Headersobjectcodestringdetailsstringmessagestring
# 500Generic structure for API error responses.
HeadersobjectcodestringdetailsstringmessagestringUpdated 5 months ago

[GetRFQ](/reference/getrfq-1)[market](/reference/market-1)Did this page help you?YesNo

================================================================================

# GetEvents

Source: https://trading-api.readme.io/reference/getevents-1
Extraction Method: playwright

# GetEvents
gethttps://api.elections.kalshi.com/trade-api/v2/eventsEndpoint for getting data about all events.

Query Paramslimitint641 to 200Parameter to specify the number of results per page. Defaults to 100.

cursorstringThe Cursor represents a pointer to the next page of records in the pagination.
So this optional parameter, when filled, should be filled with the cursor string returned in a previous request to this end-point.
Filling this would basically tell the api to get the next page containing the number of records passed on the limit parameter.
On the other side not filling it tells the api you want to get the first page for another query.
The cursor does not store any filters, so if any filter parameters like series_ticker was passed in the original query they must be passed again.

statusstringRestricts the events to those with certain statuses, as a comma separated list.
The following values are accepted: unopened, open, closed, settled.

series_tickerstringSeries ticker to retrieve contracts for.

with_nested_marketsbooleanIf the markets belonging to the events should be added in the response as a nested field in this event.

truefalseResponse
# 200
Response bodyobjectcursorstringThe Cursor represents a pointer to the next page of records in the pagination.
Use the value returned here in the cursor query parameter for this end-point to get the next page containing limit records.
An empty value of this field indicates there is no next page.

eventsarray of objectsrequiredevents*objectcategorystringrequiredDeprecated: Event category. Use the series level property instead.

collateral_return_typestringrequiredevent_tickerstringrequiredUnique identifier for events.

marketsarray of objectsThe markets that are linked to this event. Will be filled only if the query parameter "with_nested_markets" is equal "true".

marketsobjectcan_close_earlybooleanrequiredIf true then this market can close earlier then the time provided on close_time.

cap_strikenumbercategorystringrequiredDeprecated: Category for this market.

close_timedate-timerequiredDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

custom_strikeobjectExpiration value for each target that leads to a YES settlement.

Filled only if "strike_type" is "custom" or "structured".

Has additional fieldsevent_tickerstringrequiredUnique identifier for events.

expected_expiration_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

expiration_timedate-timerequiredDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

expiration_valuestringrequiredThe value that was considered for the settlement.

fee_waiver_expiration_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

floor_strikenumberfunctional_strikestringMapping from expiration values to settlement values of the YES/LONG side, in centi-cents.

Filled only if "market_type" is "scalar" and "strike_type" is "functional".

Ex. f(x) = max(0, min(10000, 500 * x))

A scalar market with this functional strike and an expiration value of 10 would have a settlement value on the YES/LONG side of 5000 centi cents.

last_priceint64requiredPrice for the last traded yes contract on this market.

latest_expiration_timedate-timerequiredDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

liquidityint64requiredValue for current offers in this market in cents.

market_typestringrequiredIdentifies the type of market, which affects its payout and structure.

binary: Every binary market has two sides, YES and NO. If the market's "payout criterion" is satisfied, it pays out the notional value to holders of YES. Otherwise, it pays out the notional value to holders of NO.

scalar: Every scalar market has two sides, LONG and SHORT (although these might be referred to as YES/NO in some API endpoints). At settlement, each contract's notional value is split between LONG and SHORT as described in the market rules.

no_askint64requiredPrice for the lowest NO sell offer on this market.

no_bidint64requiredPrice for the highest NO buy offer on this market.

no_sub_titlestringrequiredShortened title for the no side of this market.

notional_valueint64requiredThe total value of a single contract at settlement.

open_interestint64requiredNumber of contracts bought on this market disconsidering netting.

open_timedate-timerequiredDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

previous_priceint64requiredPrice for the last traded yes contract on this market a day ago.

previous_yes_askint64requiredPrice for the lowest YES sell offer on this market a day ago.

previous_yes_bidint64requiredPrice for the highest YES buy offer on this market a day ago.

response_price_unitsstringrequiredThe units used to express all price related fields in this response, including: prices, bids/asks, liquidity, notional and settlement values.
usd_cent MONEY_UNIT_USD_CENT
usd_centi_cent MONEY_UNIT_USD_CENTI_CENT

usd_cent usd_centi_cent

resultstringrequiredSettlement result for this market. Filled only after determination. Omitted for scalar markets.
MARKET_RESULT_NO_RESULT
yes MARKET_RESULT_YES
no MARKET_RESULT_NO
void MARKET_RESULT_VOID
scalar MARKET_RESULT_SCALAR
all_no RANGED_MARKET_RESULT_ALL_NO
all_yes RANGED_MARKET_RESULT_ALL_YES

yes no void scalar all_no all_yes

risk_limit_centsint64requiredDeprecated: Risk limit for this market in cents.

rules_primarystringrequiredA plain language description of the most important market terms.

rules_secondarystringrequiredA plain language description of secondary market terms.

settlement_timer_secondsint32requiredThe amount of time after determination that the market settles (pays out).

settlement_valueint64The settlement value of the YES/LONG side of the contract. Only filled after determination.

statusstringrequiredRepresents the current status of a market.

strike_typestringStrike type defines how the market strike (expiration value) is defined and evaluated.

greater: It will be a single number. For YES outcome the expiration value should be greater than "floor_strike".

greater_or_equal: It will be a single number. For YES outcome the expiration value should be greater OR EQUAL than "floor_strike".

less: It will be a single number. For YES outcome the expiration value should be less than "cap_strike".

less_or_equal: It will be a single number. For YES outcome the expiration value should be less OR EQUAL than "cap_strike".

between: It will be two numbers. For YES outcome the expiration value should be between inclusive "floor_strike" and "cap_strike", that means expiration value needs to be greater or equal "floor_strike" and less or equal "cap_strike".

functional: For scalar markets only. A mapping from expiration values to settlement values of the YES/LONG side will be in "functional_strike".

custom: It will be one or more non-numerical values. For YES outcome the expiration values should be equal to the values in "custom_strike".

structured: A key value map from relationship -> structured target IDs. Metadata for these structured targets can be fetched via the /structured_targets endpoints.
unknown MarketStrikeTypeUnknown
greater MarketStrikeTypeGreater
less MarketStrikeTypeLess
greater_or_equal MarketStrikeTypeGreaterOrEqual
less_or_equal MarketStrikeTypeLessOrEqual
between MarketStrikeTypeBetween
functional MarketStrikeTypeFunctional
custom MarketStrikeTypeCustom
structured MarketStrikeTypeStructured

unknown greater less greater_or_equal less_or_equal between functional custom structured

subtitlestringrequiredDeprecated: Shortened title for this market. Use "yes_sub_title" or "no_sub_title" instead.

tick_sizeint64requiredThe minimum price movement in the market. All limit order prices must be in denominations of the tick size.

tickerstringrequiredUnique identifier for markets.

titlestringFull title describing this market.

volumeint64requiredNumber of contracts bought on this market.

volume_24hint64requiredNumber of contracts bought on this market in the past day.

yes_askint64requiredPrice for the lowest YES sell offer on this market.

yes_bidint64requiredPrice for the highest YES buy offer on this market.

yes_sub_titlestringrequiredShortened title for the yes side of this market.

mutually_exclusivebooleanrequiredIf true then the event is mutually exclusive.

series_tickerstringrequiredUnique identifier for series.

strike_datedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

strike_periodstringThe strike period for this event. This will be filled when the event strike is not a date.
If it is a date then the 'strike_date' field should be filled instead.

sub_titlestringrequiredShortened title.

titlestringEvent title.

Deprecated: true

Updated 5 months ago

[DeleteRFQ](/reference/deleterfq-1)[GetEvent](/reference/getevent-1)Did this page help you?YesNo

================================================================================

# GetEvent

Source: https://trading-api.readme.io/reference/getevent-1
Extraction Method: playwright

# GetEvent
gethttps://api.elections.kalshi.com/trade-api/v2/events/{event_ticker}Endpoint for getting data about an event by its ticker.

Path Paramsevent_tickerstringrequiredShould be filled with the ticker of the event.

Query Paramswith_nested_marketsbooleanIf the markets belonging to the events should be added in the response as a nested field in this event.

truefalseResponse
# 200
Response bodyobjecteventobjectrequiredcategorystringrequiredDeprecated: Event category. Use the series level property instead.

collateral_return_typestringrequiredevent_tickerstringrequiredUnique identifier for events.

marketsarray of objectsThe markets that are linked to this event. Will be filled only if the query parameter "with_nested_markets" is equal "true".

marketsobjectcan_close_earlybooleanrequiredIf true then this market can close earlier then the time provided on close_time.

cap_strikenumbercategorystringrequiredDeprecated: Category for this market.

close_timedate-timerequiredDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

custom_strikeobjectExpiration value for each target that leads to a YES settlement.

Filled only if "strike_type" is "custom" or "structured".

Has additional fieldsevent_tickerstringrequiredUnique identifier for events.

expected_expiration_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

expiration_timedate-timerequiredDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

expiration_valuestringrequiredThe value that was considered for the settlement.

fee_waiver_expiration_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

floor_strikenumberfunctional_strikestringMapping from expiration values to settlement values of the YES/LONG side, in centi-cents.

Filled only if "market_type" is "scalar" and "strike_type" is "functional".

Ex. f(x) = max(0, min(10000, 500 * x))

A scalar market with this functional strike and an expiration value of 10 would have a settlement value on the YES/LONG side of 5000 centi cents.

last_priceint64requiredPrice for the last traded yes contract on this market.

latest_expiration_timedate-timerequiredDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

liquidityint64requiredValue for current offers in this market in cents.

market_typestringrequiredIdentifies the type of market, which affects its payout and structure.

binary: Every binary market has two sides, YES and NO. If the market's "payout criterion" is satisfied, it pays out the notional value to holders of YES. Otherwise, it pays out the notional value to holders of NO.

scalar: Every scalar market has two sides, LONG and SHORT (although these might be referred to as YES/NO in some API endpoints). At settlement, each contract's notional value is split between LONG and SHORT as described in the market rules.

no_askint64requiredPrice for the lowest NO sell offer on this market.

no_bidint64requiredPrice for the highest NO buy offer on this market.

no_sub_titlestringrequiredShortened title for the no side of this market.

notional_valueint64requiredThe total value of a single contract at settlement.

open_interestint64requiredNumber of contracts bought on this market disconsidering netting.

open_timedate-timerequiredDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

previous_priceint64requiredPrice for the last traded yes contract on this market a day ago.

previous_yes_askint64requiredPrice for the lowest YES sell offer on this market a day ago.

previous_yes_bidint64requiredPrice for the highest YES buy offer on this market a day ago.

response_price_unitsstringrequiredThe units used to express all price related fields in this response, including: prices, bids/asks, liquidity, notional and settlement values.
usd_cent MONEY_UNIT_USD_CENT
usd_centi_cent MONEY_UNIT_USD_CENTI_CENT

usd_cent usd_centi_cent

resultstringrequiredSettlement result for this market. Filled only after determination. Omitted for scalar markets.
MARKET_RESULT_NO_RESULT
yes MARKET_RESULT_YES
no MARKET_RESULT_NO
void MARKET_RESULT_VOID
scalar MARKET_RESULT_SCALAR
all_no RANGED_MARKET_RESULT_ALL_NO
all_yes RANGED_MARKET_RESULT_ALL_YES

yes no void scalar all_no all_yes

risk_limit_centsint64requiredDeprecated: Risk limit for this market in cents.

rules_primarystringrequiredA plain language description of the most important market terms.

rules_secondarystringrequiredA plain language description of secondary market terms.

settlement_timer_secondsint32requiredThe amount of time after determination that the market settles (pays out).

settlement_valueint64The settlement value of the YES/LONG side of the contract. Only filled after determination.

statusstringrequiredRepresents the current status of a market.

strike_typestringStrike type defines how the market strike (expiration value) is defined and evaluated.

greater: It will be a single number. For YES outcome the expiration value should be greater than "floor_strike".

greater_or_equal: It will be a single number. For YES outcome the expiration value should be greater OR EQUAL than "floor_strike".

less: It will be a single number. For YES outcome the expiration value should be less than "cap_strike".

less_or_equal: It will be a single number. For YES outcome the expiration value should be less OR EQUAL than "cap_strike".

between: It will be two numbers. For YES outcome the expiration value should be between inclusive "floor_strike" and "cap_strike", that means expiration value needs to be greater or equal "floor_strike" and less or equal "cap_strike".

functional: For scalar markets only. A mapping from expiration values to settlement values of the YES/LONG side will be in "functional_strike".

custom: It will be one or more non-numerical values. For YES outcome the expiration values should be equal to the values in "custom_strike".

structured: A key value map from relationship -> structured target IDs. Metadata for these structured targets can be fetched via the /structured_targets endpoints.
unknown MarketStrikeTypeUnknown
greater MarketStrikeTypeGreater
less MarketStrikeTypeLess
greater_or_equal MarketStrikeTypeGreaterOrEqual
less_or_equal MarketStrikeTypeLessOrEqual
between MarketStrikeTypeBetween
functional MarketStrikeTypeFunctional
custom MarketStrikeTypeCustom
structured MarketStrikeTypeStructured

unknown greater less greater_or_equal less_or_equal between functional custom structured

subtitlestringrequiredDeprecated: Shortened title for this market. Use "yes_sub_title" or "no_sub_title" instead.

tick_sizeint64requiredThe minimum price movement in the market. All limit order prices must be in denominations of the tick size.

tickerstringrequiredUnique identifier for markets.

titlestringFull title describing this market.

volumeint64requiredNumber of contracts bought on this market.

volume_24hint64requiredNumber of contracts bought on this market in the past day.

yes_askint64requiredPrice for the lowest YES sell offer on this market.

yes_bidint64requiredPrice for the highest YES buy offer on this market.

yes_sub_titlestringrequiredShortened title for the yes side of this market.

mutually_exclusivebooleanrequiredIf true then the event is mutually exclusive.

series_tickerstringrequiredUnique identifier for series.

strike_datedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

strike_periodstringThe strike period for this event. This will be filled when the event strike is not a date.
If it is a date then the 'strike_date' field should be filled instead.

sub_titlestringrequiredShortened title.

titlestringEvent title.

Deprecated: true

marketsarray of objectsrequiredData for the markets in this event.
This field is deprecated in favour of the "markets" field inside the event.
Which will be filled with the same value if you use the query parameter "with_nested_markets=true".

markets*objectcan_close_earlybooleanrequiredIf true then this market can close earlier then the time provided on close_time.

cap_strikenumbercategorystringrequiredDeprecated: Category for this market.

close_timedate-timerequiredDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

custom_strikeobjectExpiration value for each target that leads to a YES settlement.

Filled only if "strike_type" is "custom" or "structured".

Has additional fieldsevent_tickerstringrequiredUnique identifier for events.

expected_expiration_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

expiration_timedate-timerequiredDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

expiration_valuestringrequiredThe value that was considered for the settlement.

fee_waiver_expiration_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

floor_strikenumberfunctional_strikestringMapping from expiration values to settlement values of the YES/LONG side, in centi-cents.

Filled only if "market_type" is "scalar" and "strike_type" is "functional".

Ex. f(x) = max(0, min(10000, 500 * x))

A scalar market with this functional strike and an expiration value of 10 would have a settlement value on the YES/LONG side of 5000 centi cents.

last_priceint64requiredPrice for the last traded yes contract on this market.

latest_expiration_timedate-timerequiredDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

liquidityint64requiredValue for current offers in this market in cents.

market_typestringrequiredIdentifies the type of market, which affects its payout and structure.

binary: Every binary market has two sides, YES and NO. If the market's "payout criterion" is satisfied, it pays out the notional value to holders of YES. Otherwise, it pays out the notional value to holders of NO.

scalar: Every scalar market has two sides, LONG and SHORT (although these might be referred to as YES/NO in some API endpoints). At settlement, each contract's notional value is split between LONG and SHORT as described in the market rules.

no_askint64requiredPrice for the lowest NO sell offer on this market.

no_bidint64requiredPrice for the highest NO buy offer on this market.

no_sub_titlestringrequiredShortened title for the no side of this market.

notional_valueint64requiredThe total value of a single contract at settlement.

open_interestint64requiredNumber of contracts bought on this market disconsidering netting.

open_timedate-timerequiredDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

previous_priceint64requiredPrice for the last traded yes contract on this market a day ago.

previous_yes_askint64requiredPrice for the lowest YES sell offer on this market a day ago.

previous_yes_bidint64requiredPrice for the highest YES buy offer on this market a day ago.

response_price_unitsstringrequiredThe units used to express all price related fields in this response, including: prices, bids/asks, liquidity, notional and settlement values.
usd_cent MONEY_UNIT_USD_CENT
usd_centi_cent MONEY_UNIT_USD_CENTI_CENT

usd_cent usd_centi_cent

resultstringrequiredSettlement result for this market. Filled only after determination. Omitted for scalar markets.
MARKET_RESULT_NO_RESULT
yes MARKET_RESULT_YES
no MARKET_RESULT_NO
void MARKET_RESULT_VOID
scalar MARKET_RESULT_SCALAR
all_no RANGED_MARKET_RESULT_ALL_NO
all_yes RANGED_MARKET_RESULT_ALL_YES

yes no void scalar all_no all_yes

risk_limit_centsint64requiredDeprecated: Risk limit for this market in cents.

rules_primarystringrequiredA plain language description of the most important market terms.

rules_secondarystringrequiredA plain language description of secondary market terms.

settlement_timer_secondsint32requiredThe amount of time after determination that the market settles (pays out).

settlement_valueint64The settlement value of the YES/LONG side of the contract. Only filled after determination.

statusstringrequiredRepresents the current status of a market.

strike_typestringStrike type defines how the market strike (expiration value) is defined and evaluated.

greater: It will be a single number. For YES outcome the expiration value should be greater than "floor_strike".

greater_or_equal: It will be a single number. For YES outcome the expiration value should be greater OR EQUAL than "floor_strike".

less: It will be a single number. For YES outcome the expiration value should be less than "cap_strike".

less_or_equal: It will be a single number. For YES outcome the expiration value should be less OR EQUAL than "cap_strike".

between: It will be two numbers. For YES outcome the expiration value should be between inclusive "floor_strike" and "cap_strike", that means expiration value needs to be greater or equal "floor_strike" and less or equal "cap_strike".

functional: For scalar markets only. A mapping from expiration values to settlement values of the YES/LONG side will be in "functional_strike".

custom: It will be one or more non-numerical values. For YES outcome the expiration values should be equal to the values in "custom_strike".

structured: A key value map from relationship -> structured target IDs. Metadata for these structured targets can be fetched via the /structured_targets endpoints.
unknown MarketStrikeTypeUnknown
greater MarketStrikeTypeGreater
less MarketStrikeTypeLess
greater_or_equal MarketStrikeTypeGreaterOrEqual
less_or_equal MarketStrikeTypeLessOrEqual
between MarketStrikeTypeBetween
functional MarketStrikeTypeFunctional
custom MarketStrikeTypeCustom
structured MarketStrikeTypeStructured

unknown greater less greater_or_equal less_or_equal between functional custom structured

subtitlestringrequiredDeprecated: Shortened title for this market. Use "yes_sub_title" or "no_sub_title" instead.

tick_sizeint64requiredThe minimum price movement in the market. All limit order prices must be in denominations of the tick size.

tickerstringrequiredUnique identifier for markets.

titlestringFull title describing this market.

volumeint64requiredNumber of contracts bought on this market.

volume_24hint64requiredNumber of contracts bought on this market in the past day.

yes_askint64requiredPrice for the lowest YES sell offer on this market.

yes_bidint64requiredPrice for the highest YES buy offer on this market.

yes_sub_titlestringrequiredShortened title for the yes side of this market.

Updated 5 months ago

[GetEvents](/reference/getevents-1)[GetMarkets](/reference/getmarkets-1)Did this page help you?YesNo

================================================================================

# GetMarkets

Source: https://trading-api.readme.io/reference/getmarkets-1
Extraction Method: playwright

# GetMarkets
gethttps://api.elections.kalshi.com/trade-api/v2/marketsEndpoint for listing and discovering markets on Kalshi.

Query Paramslimitint641 to 1000Parameter to specify the number of results per page. Defaults to 100.

cursorstringThe Cursor represents a pointer to the next page of records in the pagination.
So this optional parameter, when filled, should be filled with the cursor string returned in a previous request to this end-point.
Filling this would basically tell the api to get the next page containing the number of records passed on the limit parameter.
On the other side not filling it tells the api you want to get the first page for another query.
The cursor does not store any filters, so if any filter parameters like tickers, max_ts or min_ts were passed in the original query they must be passed again.

event_tickerstringEvent ticker to retrieve markets for.

series_tickerstringSeries ticker to retrieve contracts for.

max_close_tsint64Restricts the markets to those that are closing in or before this timestamp.

min_close_tsint64Restricts the markets to those that are closing in or after this timestamp.

statusstringRestricts the markets to those with certain statuses, as a comma separated list.
The following values are accepted: unopened, open, closed, settled.

tickersstringRestricts the markets to those with certain tickers, as a comma separated list.

Response
# 200
Response bodyobjectcursorstringThe Cursor represents a pointer to the next page of records in the pagination.
Use the value returned here in the cursor query parameter for this end-point to get the next page containing limit records.
An empty value of this field indicates there is no next page.

marketsarray of objectsrequiredmarkets*objectcan_close_earlybooleanrequiredIf true then this market can close earlier then the time provided on close_time.

cap_strikenumbercategorystringrequiredDeprecated: Category for this market.

close_timedate-timerequiredDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

custom_strikeobjectExpiration value for each target that leads to a YES settlement.

Filled only if "strike_type" is "custom" or "structured".

Has additional fieldsevent_tickerstringrequiredUnique identifier for events.

expected_expiration_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

expiration_timedate-timerequiredDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

expiration_valuestringrequiredThe value that was considered for the settlement.

fee_waiver_expiration_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

floor_strikenumberfunctional_strikestringMapping from expiration values to settlement values of the YES/LONG side, in centi-cents.

Filled only if "market_type" is "scalar" and "strike_type" is "functional".

Ex. f(x) = max(0, min(10000, 500 * x))

A scalar market with this functional strike and an expiration value of 10 would have a settlement value on the YES/LONG side of 5000 centi cents.

last_priceint64requiredPrice for the last traded yes contract on this market.

latest_expiration_timedate-timerequiredDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

liquidityint64requiredValue for current offers in this market in cents.

market_typestringrequiredIdentifies the type of market, which affects its payout and structure.

binary: Every binary market has two sides, YES and NO. If the market's "payout criterion" is satisfied, it pays out the notional value to holders of YES. Otherwise, it pays out the notional value to holders of NO.

scalar: Every scalar market has two sides, LONG and SHORT (although these might be referred to as YES/NO in some API endpoints). At settlement, each contract's notional value is split between LONG and SHORT as described in the market rules.

no_askint64requiredPrice for the lowest NO sell offer on this market.

no_bidint64requiredPrice for the highest NO buy offer on this market.

no_sub_titlestringrequiredShortened title for the no side of this market.

notional_valueint64requiredThe total value of a single contract at settlement.

open_interestint64requiredNumber of contracts bought on this market disconsidering netting.

open_timedate-timerequiredDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

previous_priceint64requiredPrice for the last traded yes contract on this market a day ago.

previous_yes_askint64requiredPrice for the lowest YES sell offer on this market a day ago.

previous_yes_bidint64requiredPrice for the highest YES buy offer on this market a day ago.

response_price_unitsstringrequiredThe units used to express all price related fields in this response, including: prices, bids/asks, liquidity, notional and settlement values.
usd_cent MONEY_UNIT_USD_CENT
usd_centi_cent MONEY_UNIT_USD_CENTI_CENT

usd_cent usd_centi_cent

resultstringrequiredSettlement result for this market. Filled only after determination. Omitted for scalar markets.
MARKET_RESULT_NO_RESULT
yes MARKET_RESULT_YES
no MARKET_RESULT_NO
void MARKET_RESULT_VOID
scalar MARKET_RESULT_SCALAR
all_no RANGED_MARKET_RESULT_ALL_NO
all_yes RANGED_MARKET_RESULT_ALL_YES

yes no void scalar all_no all_yes

risk_limit_centsint64requiredDeprecated: Risk limit for this market in cents.

rules_primarystringrequiredA plain language description of the most important market terms.

rules_secondarystringrequiredA plain language description of secondary market terms.

settlement_timer_secondsint32requiredThe amount of time after determination that the market settles (pays out).

settlement_valueint64The settlement value of the YES/LONG side of the contract. Only filled after determination.

statusstringrequiredRepresents the current status of a market.

strike_typestringStrike type defines how the market strike (expiration value) is defined and evaluated.

greater: It will be a single number. For YES outcome the expiration value should be greater than "floor_strike".

greater_or_equal: It will be a single number. For YES outcome the expiration value should be greater OR EQUAL than "floor_strike".

less: It will be a single number. For YES outcome the expiration value should be less than "cap_strike".

less_or_equal: It will be a single number. For YES outcome the expiration value should be less OR EQUAL than "cap_strike".

between: It will be two numbers. For YES outcome the expiration value should be between inclusive "floor_strike" and "cap_strike", that means expiration value needs to be greater or equal "floor_strike" and less or equal "cap_strike".

functional: For scalar markets only. A mapping from expiration values to settlement values of the YES/LONG side will be in "functional_strike".

custom: It will be one or more non-numerical values. For YES outcome the expiration values should be equal to the values in "custom_strike".

structured: A key value map from relationship -> structured target IDs. Metadata for these structured targets can be fetched via the /structured_targets endpoints.
unknown MarketStrikeTypeUnknown
greater MarketStrikeTypeGreater
less MarketStrikeTypeLess
greater_or_equal MarketStrikeTypeGreaterOrEqual
less_or_equal MarketStrikeTypeLessOrEqual
between MarketStrikeTypeBetween
functional MarketStrikeTypeFunctional
custom MarketStrikeTypeCustom
structured MarketStrikeTypeStructured

unknown greater less greater_or_equal less_or_equal between functional custom structured

subtitlestringrequiredDeprecated: Shortened title for this market. Use "yes_sub_title" or "no_sub_title" instead.

tick_sizeint64requiredThe minimum price movement in the market. All limit order prices must be in denominations of the tick size.

tickerstringrequiredUnique identifier for markets.

titlestringFull title describing this market.

volumeint64requiredNumber of contracts bought on this market.

volume_24hint64requiredNumber of contracts bought on this market in the past day.

yes_askint64requiredPrice for the lowest YES sell offer on this market.

yes_bidint64requiredPrice for the highest YES buy offer on this market.

yes_sub_titlestringrequiredShortened title for the yes side of this market.

Updated 5 months ago

[GetEvent](/reference/getevent-1)[GetTrades](/reference/gettrades-1)Did this page help you?YesNo

================================================================================

# GetTrades

Source: https://trading-api.readme.io/reference/gettrades-1
Extraction Method: playwright

# GetTrades
gethttps://api.elections.kalshi.com/trade-api/v2/markets/tradesEndpoint for getting all trades for all markets.

Query ParamscursorstringThe Cursor represents a pointer to the next page of records in the pagination.
So this optional parameter, when filled, should be filled with the cursor string returned in a previous request to this end-point.
Filling this would basically tell the api to get the next page containing the number of records passed on the limit parameter.
On the other side not filling it tells the api you want to get the first page for another query.
The cursor does not store any filters, so if any filter parameters like ticker, max_ts or min_ts were passed in the original query they must be passed again.

limitint321 to 1000Parameter to specify the number of results per page. Defaults to 100.

tickerstringParameter to specify a specific market to get trades from.

min_tsint64Restricts the response to trades after a unix timestamp.

max_tsint64Restricts the response to trades before a unix timestamp.

Response
# 200
Response bodyobjectcursorstringThe Cursor represents a pointer to the next page of records in the pagination.
Use the value returned here in the cursor query parameter for this end-point to get the next page containing limit records.
An empty value of this field indicates there is no next page.

tradesarray of objectsrequiredtrades*objectcountint32requiredNumber of contracts to be bought or sold.

created_timedate-timerequiredDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

no_priceint64requiredNo price for this trade in cents.

taker_sidestringrequiredSide for the taker of this trade.
yes SIDE_YES
no SIDE_NO
SIDE_UNSET

yes no

tickerstringrequiredUnique identifier for markets.

trade_iduuidrequiredUnique identifier for this trade.

yes_priceint64requiredYes price for this trade in cents.

Updated 5 months ago

[GetMarkets](/reference/getmarkets-1)[GetMarket](/reference/getmarket-1)Did this page help you?YesNo

================================================================================

# GetMarket

Source: https://trading-api.readme.io/reference/getmarket-1
Extraction Method: playwright

# GetMarket
gethttps://api.elections.kalshi.com/trade-api/v2/markets/{ticker}Endpoint for getting data about a specific market.

The value for the ticker path parameter should match the ticker of the target market.

Path ParamstickerstringrequiredMarket ticker for the market being retrieved.

Response
# 200
Response bodyobjectmarketobjectrequiredContains information about a market. Note: for some fields, you should not assume a fixed structure.

can_close_earlybooleanrequiredIf true then this market can close earlier then the time provided on close_time.

cap_strikenumbercategorystringrequiredDeprecated: Category for this market.

close_timedate-timerequiredDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

custom_strikeobjectExpiration value for each target that leads to a YES settlement.

Filled only if "strike_type" is "custom" or "structured".

Has additional fieldsevent_tickerstringrequiredUnique identifier for events.

expected_expiration_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

expiration_timedate-timerequiredDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

expiration_valuestringrequiredThe value that was considered for the settlement.

fee_waiver_expiration_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

floor_strikenumberfunctional_strikestringMapping from expiration values to settlement values of the YES/LONG side, in centi-cents.

Filled only if "market_type" is "scalar" and "strike_type" is "functional".

Ex. f(x) = max(0, min(10000, 500 * x))

A scalar market with this functional strike and an expiration value of 10 would have a settlement value on the YES/LONG side of 5000 centi cents.

last_priceint64requiredPrice for the last traded yes contract on this market.

latest_expiration_timedate-timerequiredDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

liquidityint64requiredValue for current offers in this market in cents.

market_typestringrequiredIdentifies the type of market, which affects its payout and structure.

binary: Every binary market has two sides, YES and NO. If the market's "payout criterion" is satisfied, it pays out the notional value to holders of YES. Otherwise, it pays out the notional value to holders of NO.

scalar: Every scalar market has two sides, LONG and SHORT (although these might be referred to as YES/NO in some API endpoints). At settlement, each contract's notional value is split between LONG and SHORT as described in the market rules.

no_askint64requiredPrice for the lowest NO sell offer on this market.

no_bidint64requiredPrice for the highest NO buy offer on this market.

no_sub_titlestringrequiredShortened title for the no side of this market.

notional_valueint64requiredThe total value of a single contract at settlement.

open_interestint64requiredNumber of contracts bought on this market disconsidering netting.

open_timedate-timerequiredDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

previous_priceint64requiredPrice for the last traded yes contract on this market a day ago.

previous_yes_askint64requiredPrice for the lowest YES sell offer on this market a day ago.

previous_yes_bidint64requiredPrice for the highest YES buy offer on this market a day ago.

response_price_unitsstringrequiredThe units used to express all price related fields in this response, including: prices, bids/asks, liquidity, notional and settlement values.
usd_cent MONEY_UNIT_USD_CENT
usd_centi_cent MONEY_UNIT_USD_CENTI_CENT

usd_cent usd_centi_cent

resultstringrequiredSettlement result for this market. Filled only after determination. Omitted for scalar markets.
MARKET_RESULT_NO_RESULT
yes MARKET_RESULT_YES
no MARKET_RESULT_NO
void MARKET_RESULT_VOID
scalar MARKET_RESULT_SCALAR
all_no RANGED_MARKET_RESULT_ALL_NO
all_yes RANGED_MARKET_RESULT_ALL_YES

yes no void scalar all_no all_yes

risk_limit_centsint64requiredDeprecated: Risk limit for this market in cents.

rules_primarystringrequiredA plain language description of the most important market terms.

rules_secondarystringrequiredA plain language description of secondary market terms.

settlement_timer_secondsint32requiredThe amount of time after determination that the market settles (pays out).

settlement_valueint64The settlement value of the YES/LONG side of the contract. Only filled after determination.

statusstringrequiredRepresents the current status of a market.

strike_typestringStrike type defines how the market strike (expiration value) is defined and evaluated.

greater: It will be a single number. For YES outcome the expiration value should be greater than "floor_strike".

greater_or_equal: It will be a single number. For YES outcome the expiration value should be greater OR EQUAL than "floor_strike".

less: It will be a single number. For YES outcome the expiration value should be less than "cap_strike".

less_or_equal: It will be a single number. For YES outcome the expiration value should be less OR EQUAL than "cap_strike".

between: It will be two numbers. For YES outcome the expiration value should be between inclusive "floor_strike" and "cap_strike", that means expiration value needs to be greater or equal "floor_strike" and less or equal "cap_strike".

functional: For scalar markets only. A mapping from expiration values to settlement values of the YES/LONG side will be in "functional_strike".

custom: It will be one or more non-numerical values. For YES outcome the expiration values should be equal to the values in "custom_strike".

structured: A key value map from relationship -> structured target IDs. Metadata for these structured targets can be fetched via the /structured_targets endpoints.
unknown MarketStrikeTypeUnknown
greater MarketStrikeTypeGreater
less MarketStrikeTypeLess
greater_or_equal MarketStrikeTypeGreaterOrEqual
less_or_equal MarketStrikeTypeLessOrEqual
between MarketStrikeTypeBetween
functional MarketStrikeTypeFunctional
custom MarketStrikeTypeCustom
structured MarketStrikeTypeStructured

unknown greater less greater_or_equal less_or_equal between functional custom structured

subtitlestringrequiredDeprecated: Shortened title for this market. Use "yes_sub_title" or "no_sub_title" instead.

tick_sizeint64requiredThe minimum price movement in the market. All limit order prices must be in denominations of the tick size.

tickerstringrequiredUnique identifier for markets.

titlestringFull title describing this market.

volumeint64requiredNumber of contracts bought on this market.

volume_24hint64requiredNumber of contracts bought on this market in the past day.

yes_askint64requiredPrice for the lowest YES sell offer on this market.

yes_bidint64requiredPrice for the highest YES buy offer on this market.

yes_sub_titlestringrequiredShortened title for the yes side of this market.

Updated 5 months ago

[GetTrades](/reference/gettrades-1)[GetMarketOrderbook](/reference/getmarketorderbook-1)Did this page help you?YesNo

================================================================================

# GetMarketOrderbook

Source: https://trading-api.readme.io/reference/getmarketorderbook-1
Extraction Method: playwright

# GetMarketOrderbook
gethttps://api.elections.kalshi.com/trade-api/v2/markets/{ticker}/orderbookEndpoint for getting the orderbook for a market.

Path ParamstickerstringrequiredMarket ticker.

Query Paramsdepthint32Depth specifies the maximum number of orderbook price levels you want to see for either side.
Only the highest (most relevant) price level are kept.

Response
# 200
Response bodyobjectorderbookobjectrequiredContains the number of pending resting order for each price on a specific market.

noarray of arrays of int32srequiredno*array of int32syesarray of arrays of int32srequiredyes*array of int32sUpdated 5 months ago

[GetMarket](/reference/getmarket-1)[GetSeriesList](/reference/getserieslist)Did this page help you?YesNo

================================================================================

# GetSeriesList

Source: https://trading-api.readme.io/reference/getserieslist
Extraction Method: playwright

# GetSeriesList
gethttps://api.elections.kalshi.com/trade-api/v2/series/Endpoint for getting data about multiple series with specified filters

Query ParamscategorystringShould be filled with the category of the series to filter on.

Required: yes

include_product_metadatabooleanIndicate if you want to include product metadata in response.

truefalseResponse
# 200
Response bodyobjectseriesarray of objectsData for the series.

Required: yes

seriesobjectcategorystringrequiredCategory specifies the category which this series belongs to.

contract_urlstringrequiredContractUrl provides a direct link to contract terms which govern the series.

frequencystringrequiredDescription of the frequency of the series. There is no fixed value set here, but will be something human-readable like: weekly, daily, one-off.

product_metadataobjectrequiredHas additional fieldssettlement_sourcesarray of objectsrequiredSettlementSources specifies the official sources used for the determination of markets within the series. Methodology is defined in the rulebook.

settlement_sources*objectnamestringThe official name of the settlement source

urlstringThe URL of the settlement source

tagsarray of stringsrequiredTags specifies the subjects that this series relates to, multiple series from different categories can have the same tags.

tags*tickerstringrequiredTicker that identifies this series.

titlestringrequiredTitle describing the series. For full context use you should use this field with the title field of the events belonging to this series.

Updated 3 months ago

[GetMarketOrderbook](/reference/getmarketorderbook-1)[GetSeries](/reference/getseries-1)Did this page help you?YesNo

================================================================================

# GetSeries

Source: https://trading-api.readme.io/reference/getseries-1
Extraction Method: playwright

# GetSeries
gethttps://api.elections.kalshi.com/trade-api/v2/series/{series_ticker}Endpoint for getting data about a series by its ticker.

Path Paramsseries_tickerstringrequiredShould be filled with the ticker of the series.

Response
# 200
Response bodyobjectseriesobjectRepresents a group of events that have the same underlying source.

For example: Fed interest rate hikes is a series with multiple events, one for each FOMC meeting.

categorystringrequiredCategory specifies the category which this series belongs to.

contract_urlstringrequiredContractUrl provides a direct link to contract terms which govern the series.

frequencystringrequiredDescription of the frequency of the series. There is no fixed value set here, but will be something human-readable like: weekly, daily, one-off.

product_metadataobjectrequiredHas additional fieldssettlement_sourcesarray of objectsrequiredSettlementSources specifies the official sources used for the determination of markets within the series. Methodology is defined in the rulebook.

settlement_sources*objectnamestringThe official name of the settlement source

urlstringThe URL of the settlement source

tagsarray of stringsrequiredTags specifies the subjects that this series relates to, multiple series from different categories can have the same tags.

tags*tickerstringrequiredTicker that identifies this series.

titlestringrequiredTitle describing the series. For full context use you should use this field with the title field of the events belonging to this series.

Updated 5 months ago

[GetSeriesList](/reference/getserieslist)[GetMarketCandlesticks](/reference/getmarketcandlesticks-1)Did this page help you?YesNo

================================================================================

# GetMarketCandlesticks

Source: https://trading-api.readme.io/reference/getmarketcandlesticks-1
Extraction Method: playwright

# GetMarketCandlesticks
gethttps://api.elections.kalshi.com/trade-api/v2/series/{series_ticker}/markets/{ticker}/candlesticksEndpoint for getting the historical candlesticks for a market.

The values for the series_ticker and ticker path parameters should match the series_ticker and ticker of the target market.
The start_ts parameter will restrict candlesticks to those ending on or after provided timestamp.
The end_ts parameter will restrict candlesticks to those ending on or before provided timestamp.
The period_interval parameter determines the time period length of each candlestick.

Path ParamstickerstringrequiredUnique identifier for the market.

series_tickerstringrequiredUnique identifier for the series.

Query Paramsstart_tsint64requiredRestricts the candlesticks to those covering time periods that end on or after this timestamp.

end_tsint64requiredRestricts the candlesticks to those covering time periods that end on or before this timestamp.
Must be within 5000 period_intervals after start_ts.

period_intervalint32requiredSpecifies the length of each candlestick period, in minutes. Must be one minute, one hour, or one day.

Response
# 200
Response bodyobjectcandlesticksarray of objectsrequiredUnique identifier for the market.

candlesticks*objectend_period_tsint64requiredUnix timestamp for the inclusive end of the candlestick period.

open_interestint64requiredNumber of contracts bought on the market by end of the candlestick period (end_period_ts).

priceobjectrequiredprice objectvolumeint64requiredNumber of contracts bought on the market during the candlestick period.

yes_askobjectrequiredyes_ask objectyes_bidobjectrequiredyes_bid objecttickerstringrequiredUnique identifier for the market.

Updated 5 months ago

[GetSeries](/reference/getseries-1)[exchange](/reference/exchange-1)Did this page help you?YesNo

================================================================================

# GetExchangeAnnouncements

Source: https://trading-api.readme.io/reference/getexchangeannouncements-1
Extraction Method: playwright

# GetExchangeAnnouncements
gethttps://api.elections.kalshi.com/trade-api/v2/exchange/announcementsEndpoint for getting all exchange-wide announcements.

Response
# 200
Response bodyobjectannouncementsarray of objectsrequiredA list of exchange-wide announcements.

announcements*objectdelivery_timedate-timerequiredThe time the announcement was delivered.

messagestringrequiredThe message contained within the announcement.

statusstringrequiredThe current status of this announcement.
info AnnouncementTypeInfo
warning AnnouncementTypeWarning
error AnnouncementTypeError
AnnouncementTypeUnknown

info warning error

typestringrequiredThe type of the announcement.
info AnnouncementTypeInfo
warning AnnouncementTypeWarning
error AnnouncementTypeError
AnnouncementTypeUnknown

info warning error

Updated 5 months ago

[GetMarketCandlesticks](/reference/getmarketcandlesticks-1)[GetExchangeSchedule](/reference/getexchangeschedule-1)Did this page help you?YesNo

================================================================================

# GetExchangeSchedule

Source: https://trading-api.readme.io/reference/getexchangeschedule-1
Extraction Method: playwright

# GetExchangeSchedule
gethttps://api.elections.kalshi.com/trade-api/v2/exchange/scheduleEndpoint for getting the exchange schedule.

Response
# 200
Response bodyobjectscheduleobjectrequiredmaintenance_windowsarray of objectsrequiredScheduled maintenance windows, during which the exchange may be unavailable.

maintenance_windows*objectend_datetimedate-timestart_datetimedate-timestandard_hoursarray of objectsrequiredThe standard operating hours of the exchange. All times are expressed in ET.
Outside of these times trading will be unavailable.

standard_hours*objectend_timedate-timefridayarray of objectsfridayobjectclose_timestringopen_timestringmondayarray of objectsmondayobjectclose_timestringopen_timestringsaturdayarray of objectssaturdayobjectclose_timestringopen_timestringstart_timedate-timesundayarray of objectssundayobjectclose_timestringopen_timestringthursdayarray of objectsthursdayobjectclose_timestringopen_timestringtuesdayarray of objectstuesdayobjectclose_timestringopen_timestringwednesdayarray of objectswednesdayobjectclose_timestringopen_timestringUpdated 5 months ago

[GetExchangeAnnouncements](/reference/getexchangeannouncements-1)[GetExchangeStatus](/reference/getexchangestatus-1)Did this page help you?YesNo

================================================================================

# GetExchangeStatus

Source: https://trading-api.readme.io/reference/getexchangestatus-1
Extraction Method: playwright

# GetExchangeStatus
gethttps://api.elections.kalshi.com/trade-api/v2/exchange/statusEndpoint for getting the exchange status.

Response
# 200
Response bodyobjectexchange_activebooleanrequiredFalse if the core Kalshi exchange is no longer taking any state changes at all. This includes but is not limited to trading, new users, and transfers. True unless we are under maintenance.

exchange_estimated_resume_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

trading_activebooleanrequiredTrue if we are currently permitting trading on the exchange. This is true during trading hours and false outside exchange hours. Kalshi reserves the right to pause at any time in case issues are detected.

Updated 5 months ago

[GetExchangeSchedule](/reference/getexchangeschedule-1)[GetUserDataTimestamp](/reference/getuserdatatimestamp)Did this page help you?YesNo

================================================================================

# GetUserDataTimestamp

Source: https://trading-api.readme.io/reference/getuserdatatimestamp
Extraction Method: playwright

# GetUserDataTimestamp
gethttps://api.elections.kalshi.com/trade-api/v2/exchange/user_data_timestampThere is typically a short delay before exchange events are reflected in the API endpoints. Whenever possible, combine API responses to PUT/POST/DELETE requests with websocket data to obtain the most accurate view of the exchange state. This endpoint provides an approximate indication of when the data from the following endpoints was last validated.
GetBalance, GetOrder(s), GetFills, GetPositions

Response
# 200
Response bodyobjectas_of_timedate-timerequiredDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

Updated 3 months ago

[GetExchangeStatus](/reference/getexchangestatus-1)[milestone](/reference/milestone-1)Did this page help you?YesNo

================================================================================

# GetMilestones

Source: https://trading-api.readme.io/reference/getmilestones-1
Extraction Method: playwright

# GetMilestones
gethttps://api.elections.kalshi.com/trade-api/v2/milestones/Endpoint for getting data about milestones with optional filtering.

Query Paramsminimum_start_datedate-timeMinimum start date to filter milestones

categorystringFilter by category

typestringFilter by type

related_event_tickerstringFilter by related event ticker

limitint64required1 to 500Number of items to return per page

cursorstringCursor for pagination

Response
# 200
Response bodyobjectcursorstringCursor for pagination

milestonesarray of objectsrequiredList of milestones

milestones*objectcategorystringrequiredCategory of the milestone

detailsobjectrequiredHas additional fieldsend_datedate-timeEnd date of the milestone, if any

idstringrequiredUnique identifier for the milestone

notification_messagestringrequiredNotification message for the milestone

related_event_tickersarray of stringsrequiredList of event tickers related to this milestone

related_event_tickers*source_idstringSource id of milestone if available

start_datedate-timerequiredStart date of the milestone

titlestringrequiredTitle of the milestone

typestringrequiredType of the milestone

Updated 5 months ago

[GetUserDataTimestamp](/reference/getuserdatatimestamp)[GetMilestone](/reference/getmilestone-1)Did this page help you?YesNo

================================================================================

# GetMilestone

Source: https://trading-api.readme.io/reference/getmilestone-1
Extraction Method: playwright

# GetMilestone
gethttps://api.elections.kalshi.com/trade-api/v2/milestones/{milestone_id}Endpoint for getting data about a specific milestone by its ID.

Path Paramsmilestone_idstringrequiredThe ID of the milestone to get.

Response
# 200
Response bodyobjectmilestoneobjectrequiredcategorystringrequiredCategory of the milestone

detailsobjectrequiredHas additional fieldsend_datedate-timeEnd date of the milestone, if any

idstringrequiredUnique identifier for the milestone

notification_messagestringrequiredNotification message for the milestone

related_event_tickersarray of stringsrequiredList of event tickers related to this milestone

related_event_tickers*source_idstringSource id of milestone if available

start_datedate-timerequiredStart date of the milestone

titlestringrequiredTitle of the milestone

typestringrequiredType of the milestone

Updated 5 months ago

[GetMilestones](/reference/getmilestones-1)[collection](/reference/collection-1)Did this page help you?YesNo

================================================================================

# GetMultivariateEventCollections

Source: https://trading-api.readme.io/reference/getmultivariateeventcollections-1
Extraction Method: playwright

# GetMultivariateEventCollections
gethttps://api.elections.kalshi.com/trade-api/v2/multivariate_event_collections/Endpoint for getting data about multivariate event collections.

Query ParamsstatusstringOnly return collections of a certain status. Can be unopened, open, or closed

associated_event_tickerstringOnly return collections associated with a particular event ticker.

series_tickerstringOnly return collections with a particular series ticker.

limitint641 to 200Specify the maximum number of results.

cursorstringThe Cursor represents a pointer to the next page of records in the pagination.
This optional parameter, when filled, should be filled with the cursor string returned in a previous request to
this end-point.

Response
# 200
Response bodyobjectcursorstringThe Cursor represents a pointer to the next page of records in the pagination.
Use the value returned here in the cursor query parameter for this end-point to get the next page containing limit records.
An empty value of this field indicates there is no next page.

multivariate_contractsarray of objectsrequiredmultivariate_contracts*objectassociated_event_tickersarray of stringsrequiredA list of events associated with the collection. Markets in these events can be
passed as inputs to the Lookup and Create endpoints.

associated_event_tickers*close_datedate-timerequiredThe close date of the collection. After this time, the collection cannot be
interacted with.

collection_tickerstringrequiredUnique identifier for the collection.

descriptionstringrequiredShort description of the collection.

functional_descriptionstringrequiredA functional description of the collection describing how inputs affect the output.

is_all_yesbooleanrequiredWhether the collection requires that only the market side of 'yes' may be used.

is_orderedbooleanrequiredWhether the collection is ordered. If true, the order of markets passed into Lookup/Create
affects the output. If false, the order does not matter.

is_single_market_per_eventbooleanrequiredWhether the collection accepts multiple markets from the same event passed into Lookup/Create.

open_datedate-timerequiredThe open date of the collection. Before this time, the collection cannot be
interacted with.

series_tickerstringrequiredSeries associated with the collection. Events produced in the collection
will be associated with this series.

size_maxint64requiredThe maximum number of markets that must be passed into Lookup/Create (inclusive).

size_minint64requiredThe minimum number of markets that must be passed into Lookup/Create (inclusive).

titlestringrequiredTitle of the collection.

Updated 5 months ago

[GetMilestone](/reference/getmilestone-1)[GetMultivariateEventCollection](/reference/getmultivariateeventcollection-1)Did this page help you?YesNo

================================================================================

# GetMultivariateEventCollection

Source: https://trading-api.readme.io/reference/getmultivariateeventcollection-1
Extraction Method: playwright

# GetMultivariateEventCollection
gethttps://api.elections.kalshi.com/trade-api/v2/multivariate_event_collections/{collection_ticker}Endpoint for getting data about a multivariate event collection by its ticker.

Path Paramscollection_tickerstringrequiredThe ticker of the collection to get.

Response
# 200
Response bodyobjectmultivariate_contractobjectrequiredassociated_event_tickersarray of stringsrequiredA list of events associated with the collection. Markets in these events can be
passed as inputs to the Lookup and Create endpoints.

associated_event_tickers*close_datedate-timerequiredThe close date of the collection. After this time, the collection cannot be
interacted with.

collection_tickerstringrequiredUnique identifier for the collection.

descriptionstringrequiredShort description of the collection.

functional_descriptionstringrequiredA functional description of the collection describing how inputs affect the output.

is_all_yesbooleanrequiredWhether the collection requires that only the market side of 'yes' may be used.

is_orderedbooleanrequiredWhether the collection is ordered. If true, the order of markets passed into Lookup/Create
affects the output. If false, the order does not matter.

is_single_market_per_eventbooleanrequiredWhether the collection accepts multiple markets from the same event passed into Lookup/Create.

open_datedate-timerequiredThe open date of the collection. Before this time, the collection cannot be
interacted with.

series_tickerstringrequiredSeries associated with the collection. Events produced in the collection
will be associated with this series.

size_maxint64requiredThe maximum number of markets that must be passed into Lookup/Create (inclusive).

size_minint64requiredThe minimum number of markets that must be passed into Lookup/Create (inclusive).

titlestringrequiredTitle of the collection.

Updated 5 months ago

[GetMultivariateEventCollections](/reference/getmultivariateeventcollections-1)[CreateMarketInMultivariateEventCollection](/reference/createmarketinmultivariateeventcollection-1)Did this page help you?YesNo

================================================================================

# CreateMarketInMultivariateEventCollection

Source: https://trading-api.readme.io/reference/createmarketinmultivariateeventcollection-1
Extraction Method: playwright

# CreateMarketInMultivariateEventCollection
posthttps://api.elections.kalshi.com/trade-api/v2/multivariate_event_collections/{collection_ticker}Endpoint for looking up an individual market in a multivariate event collection.
This endpoint must be hit at least once before trading or looking up a market.

Path Paramscollection_tickerstringrequiredThe collection to create the market in.

Body Paramsselected_marketsarray of objectsrequiredselected_markets*ADD  objectResponse
# 200
Response bodyobjectevent_tickerstringrequiredmarket_tickerstringrequiredUpdated 5 months ago

[GetMultivariateEventCollection](/reference/getmultivariateeventcollection-1)[GetMultivariateEventCollectionLookupHistory](/reference/getmultivariateeventcollectionlookuphistory-1)Did this page help you?YesNo

================================================================================

# GetMultivariateEventCollectionLookupHistory

Source: https://trading-api.readme.io/reference/getmultivariateeventcollectionlookuphistory-1
Extraction Method: playwright

# GetMultivariateEventCollectionLookupHistory
gethttps://api.elections.kalshi.com/trade-api/v2/multivariate_event_collections/{collection_ticker}/lookupEndpoint for retrieving which markets in an event collection were recently looked up.

Path Paramscollection_tickerstringrequiredThe collection to get the lookup history for.

Query Paramslookback_secondsint64requiredResponse
# 200
Response bodyobjectlookup_pointsarray of objectslookup_pointsobjectevent_tickerstringrequiredlast_queried_tsdate-timerequiredmarket_tickerstringrequiredselected_marketsarray of objectsrequiredselected_markets*objectevent_tickerstringrequiredmarket_tickerstringrequiredsidestringrequiredUpdated 5 months ago

[CreateMarketInMultivariateEventCollection](/reference/createmarketinmultivariateeventcollection-1)[LookupTickersForMarketInMultivariateEventCollection](/reference/lookuptickersformarketinmultivariateeventcollection-1)Did this page help you?YesNo

================================================================================

# LookupTickersForMarketInMultivariateEventCollection

Source: https://trading-api.readme.io/reference/lookuptickersformarketinmultivariateeventcollection-1
Extraction Method: playwright

# LookupTickersForMarketInMultivariateEventCollection
puthttps://api.elections.kalshi.com/trade-api/v2/multivariate_event_collections/{collection_ticker}/lookupEndpoint for looking up an individual market in a multivariate event collection.

If CreateMarketInMultivariateEventCollection has never been hit with that variable combination before, this
will return a 404.

Path Paramscollection_tickerstringrequiredThe collection to look up the market in.

Body Paramsselected_marketsarray of objectsrequiredselected_markets*ADD  objectResponse
# 200
Response bodyobjectevent_tickerstringrequiredmarket_tickerstringrequiredUpdated 5 months ago

[GetMultivariateEventCollectionLookupHistory](/reference/getmultivariateeventcollectionlookuphistory-1)[portfolio](/reference/portfolio-1)Did this page help you?YesNo

================================================================================

# GetBalance

Source: https://trading-api.readme.io/reference/getbalance-1
Extraction Method: playwright

# GetBalance
gethttps://api.elections.kalshi.com/trade-api/v2/portfolio/balanceEndpoint for getting the balance of a member.

Response
# 200
Response bodyobjectbalanceint64requiredMember available balance in dollar cents.

Updated 5 months ago

[LookupTickersForMarketInMultivariateEventCollection](/reference/lookuptickersformarketinmultivariateeventcollection-1)[GetFills](/reference/getfills-1)Did this page help you?YesNo

================================================================================

# GetFills

Source: https://trading-api.readme.io/reference/getfills-1
Extraction Method: playwright

# GetFills
gethttps://api.elections.kalshi.com/trade-api/v2/portfolio/fillsEndpoint for getting all fills for the member.

Query ParamstickerstringRestricts the response to trades in a specific market.

order_iduuidRestricts the response to trades related to a specific order.

min_tsint64Restricts the response to trades after a timestamp.

max_tsint64Restricts the response to trades before a timestamp.

limitint321 to 1000Parameter to specify the number of results per page. Defaults to 100.

cursorstringThe Cursor represents a pointer to the next page of records in the pagination.
So this optional parameter, when filled, should be filled with the cursor string returned in a previous request to this end-point.
Filling this would basically tell the api to get the next page containing the number of records passed on the limit parameter.
On the other side not filling it tells the api you want to get the first page for another query.
The cursor does not store any filters, so if any filter parameters like ticker, max_ts or min_ts were passed in the original query they must be passed again.

Response
# 200
Response bodyobjectcursorstringThe Cursor represents a pointer to the next page of records in the pagination.
Use the value returned here in the cursor query parameter for this end-point to get the next page containing limit records.
An empty value of this field indicates there is no next page.

fillsarray of objectsrequiredfills*objectactionstringrequiredSpecifies if this is a buy or sell order.
buy OrderActionBuy
sell OrderActionSell
OrderActionUnknown

buy sell

countint32requiredNumber of contracts to be bought or sold.

created_timedate-timerequiredDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

is_takerbooleanrequiredIf true then this fill was a taker.

no_priceint64requiredFill price for the no side in cents.

order_iduuidrequiredUnique identifier for orders.

sidestringrequiredSpecifies if this is a 'yes' or 'no' fill.
yes SIDE_YES
no SIDE_NO
SIDE_UNSET

yes no

tickerstringrequiredUnique identifier for markets.

trade_iduuidrequiredUnique identifier for fills.

yes_priceint64requiredFill price for the yes side in cents.

Updated 5 months ago

[GetBalance](/reference/getbalance-1)[GetOrders](/reference/getorders-1)Did this page help you?YesNo

================================================================================

# GetOrders

Source: https://trading-api.readme.io/reference/getorders-1
Extraction Method: playwright

# GetOrders
gethttps://api.elections.kalshi.com/trade-api/v2/portfolio/orders
# Endpoint for getting all orders
Query ParamstickerstringRestricts the response to orders in a single market.

event_tickerstringRestricts the response to orders in a single event.

min_tsint64Restricts the response to orders after a timestamp, formatted as a Unix Timestamp.

max_tsint64Restricts the response to orders before a timestamp, formatted as a Unix Timestamp.

statusstringRestricts the response to orders that have a certain status: resting, canceled, or executed.

cursorstringThe Cursor represents a pointer to the next page of records in the pagination.
So this optional parameter, when filled, should be filled with the cursor string returned in a previous request to this end-point.
Filling this would basically tell the api to get the next page containing the number of records passed on the limit parameter.
On the other side not filling it tells the api you want to get the first page for another query.
The cursor does not store any filters, so if any filter parameters like ticker, max_ts or min_ts were passed in the original query they must be passed again.

limitint321 to 1000Parameter to specify the number of results per page. Defaults to 100.

Response
# 200
Response bodyobjectcursorstringThe Cursor represents a pointer to the next page of records in the pagination.
Use the value returned here in the cursor query parameter for this end-point to get the next page containing limit records.
An empty value of this field indicates there is no next page.

ordersarray of objectsrequiredorders*objectactionstringrequiredRepresenting trade action; currently supports buy and sell.
buy OrderActionBuy
sell OrderActionSell
OrderActionUnknown

buy sell

client_order_idstringrequiredcreated_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

expiration_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

fill_countint32requiredThe size of filled orders (maker + taker)

initial_countint32requiredThe initial size of the order (contract units).

last_update_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

maker_feesint64Fees paid on filled maker contracts, in cents.

maker_fill_costint64requiredThe cost of filled maker orders in cents.

no_priceint64requiredSubmitting price of the No side of the trade, in cents.
Exactly one of yes_price and no_price must be passed. If both prices are passed, return 400.

order_idstringrequiredUnique identifier for orders.

queue_positionint32Position in the priority queue at a given price level

remaining_countint32requiredThe size of the remaining resting orders (contract units).

sidestringrequiredRepresenting direction of the order; currently supports yes and no.
yes SIDE_YES
no SIDE_NO
SIDE_UNSET

yes no

statusstringrequiredThe current status of this order.
resting OrderStatusResting
canceled OrderStatusCanceled
executed OrderStatusExecuted
pending OrderStatusPending  Will be used for order queue to represent orders that haven't been matched yet.

resting canceled executed pending

taker_feesint64Fees paid on filled taker contracts, in cents.

taker_fill_costint64requiredThe cost of filled taker orders in cents.

tickerstringrequiredUnique identifier for markets.

typestringrequiredRepresenting order type; currently supports "market" and "limit".
OrderTypeUnknown
market OrderTypeMarket
limit OrderTypeLimit

market limit

user_idstringyes_priceint64requiredThe yes price for this order in cents.

Updated 5 months ago

[GetFills](/reference/getfills-1)[CreateOrder](/reference/createorder-1)Did this page help you?YesNo

================================================================================

# CreateOrder

Source: https://trading-api.readme.io/reference/createorder-1
Extraction Method: playwright

# CreateOrder
posthttps://api.elections.kalshi.com/trade-api/v2/portfolio/ordersEndpoint for submitting orders in a market.

Body ParamsOrder create input data

actionstringrequiredSpecifies if this is a buy or sell order.

buy_max_costint64If type = market and action = buy, buy_max_cost represents the maximum cents that can be spent to acquire a position.

client_order_idstringrequiredcountint32requiredNumber of contracts to be bought or sold.

expiration_tsint64Expiration time of the order, in unix seconds.

If this is not supplied, the order won't expire until explicitly cancelled.
This is also known as Good 'Till Cancelled (GTC).

If the time is in the past, the order will attempt to partially or completely fill
and the remaining unfilled quantity will be cancelled. This is also known as Immediate-or-Cancel (IOC).

If the time is in the future, the remaining unfilled quantity order will expire
at the specified time.

no_priceint64Submitting price of the No side of the trade, in cents.
Exactly one of yes_price and no_price must be passed. If both prices are passed, return 400.

post_onlybooleanIf this flag is set to true, an order will be rejected if it crosses the spread and executes.

truefalsesell_position_floorint32SellPositionFloor will not let you flip position for a market order if set to 0.

sidestringrequiredSpecifies if this is a 'yes' or 'no' order.

tickerstringrequiredThe ticker of the market the order will be placed in.

time_in_forcestringCurrently only "fill_or_kill"is supported. Other time in forces are controlled through expiration_ts

typestringrequiredSpecifies if this is a "market" or a "limit" order.
Note that either the Yes Price or the No Price must be provided for limit orders.

yes_priceint64Submitting price of the Yes side of the trade, in cents.
Exactly one of yes_price and no_price must be passed. If both prices are passed, return 400.

Response
# 201
Response bodyobjectorderobjectrequiredRepresents the confirmation for an order that was just created.

actionstringrequiredRepresenting trade action; currently supports buy and sell.
buy OrderActionBuy
sell OrderActionSell
OrderActionUnknown

buy sell

client_order_idstringrequiredcreated_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

expiration_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

no_priceint64requiredThe no price for this order in cents.

order_idstringrequiredUnique identifier for orders.

sidestringrequiredRepresenting direction of the order; currently supports yes and no.
yes SIDE_YES
no SIDE_NO
SIDE_UNSET

yes no

statusstringrequiredThe current status of a given order.
resting OrderStatusResting
canceled OrderStatusCanceled
executed OrderStatusExecuted
pending OrderStatusPending  Will be used for order queue to represent orders that haven't been matched yet.

resting canceled executed pending

tickerstringrequiredUnique identifier for markets.

typestringrequiredRepresenting order type; currently supports "market" and "limit".
OrderTypeUnknown
market OrderTypeMarket
limit OrderTypeLimit

market limit

user_idstringyes_priceint64requiredThe yes price for this order in cents.

Updated 5 months ago

[GetOrders](/reference/getorders-1)[BatchCreateOrders](/reference/batchcreateorders-1)Did this page help you?YesNo

================================================================================

# BatchCreateOrders

Source: https://trading-api.readme.io/reference/batchcreateorders-1
Extraction Method: playwright

# BatchCreateOrders
posthttps://api.elections.kalshi.com/trade-api/v2/portfolio/orders/batchedEndpoint for submitting a batch of orders.

Each order in the batch is counted against the total rate limit for order operations.
Consequently, the size of the batch is capped by the current per-second rate-limit
configuration applicable to the user.

At the moment of writing, the limit is 20 orders per batch.
Available to members with advanced access only.

Body ParamsBatch order create input data.

ordersarray of objectsrequiredAn array of individual orders to place.

orders*ADD  objectResponse
# 201
Response bodyobjectordersarray of objectsrequiredAn array of responses corresponding to orders in the request.

orders*objectclient_order_idstringerrorobjectGeneric structure for API error responses. objectorderobjectRepresents the confirmation for an order that was just created.

OrderConfirmation objectUpdated 5 months ago

[CreateOrder](/reference/createorder-1)[BatchCancelOrders](/reference/batchcancelorders-1)Did this page help you?YesNo

================================================================================

# BatchCancelOrders

Source: https://trading-api.readme.io/reference/batchcancelorders-1
Extraction Method: playwright

# BatchCancelOrders
deletehttps://api.elections.kalshi.com/trade-api/v2/portfolio/orders/batchedEndpoint for cancelling up to 20 orders at once.
Available to members with advanced access only.

Body ParamsBatch orders cancel input data.

idsarray of uuidsrequiredAn array of order IDs to cancel.

ids*ADD  uuidResponse
# 200
Response bodyobjectordersarray of objectsrequiredAn array of responses corresponding to the orders in the request.

orders*objecterrorobjectGeneric structure for API error responses. objectorderobjectRepresents member orders in the API.

When an order is matched multiple trades can be created this can be tracked by looking into the trade.orderId field.

Order objectorder_iduuidOptional order_id to identify the orders that errored.

reduced_byint32requiredReducedBy is how much the count of the order was reduced by because of this operation.

Updated 5 months ago

[BatchCreateOrders](/reference/batchcreateorders-1)[GetOrder](/reference/getorder-1)Did this page help you?YesNo

================================================================================

# GetOrder

Source: https://trading-api.readme.io/reference/getorder-1
Extraction Method: playwright

# GetOrder
gethttps://api.elections.kalshi.com/trade-api/v2/portfolio/orders/{order_id}Endpoint for getting a single order.

Path Paramsorder_iduuidrequiredOrder_id input for the current order.

Response
# 200
Response bodyobjectorderobjectrequiredRepresents member orders in the API.

When an order is matched multiple trades can be created this can be tracked by looking into the trade.orderId field.

actionstringrequiredRepresenting trade action; currently supports buy and sell.
buy OrderActionBuy
sell OrderActionSell
OrderActionUnknown

buy sell

client_order_idstringrequiredcreated_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

expiration_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

fill_countint32requiredThe size of filled orders (maker + taker)

initial_countint32requiredThe initial size of the order (contract units).

last_update_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

maker_feesint64Fees paid on filled maker contracts, in cents.

maker_fill_costint64requiredThe cost of filled maker orders in cents.

no_priceint64requiredSubmitting price of the No side of the trade, in cents.
Exactly one of yes_price and no_price must be passed. If both prices are passed, return 400.

order_idstringrequiredUnique identifier for orders.

queue_positionint32Position in the priority queue at a given price level

remaining_countint32requiredThe size of the remaining resting orders (contract units).

sidestringrequiredRepresenting direction of the order; currently supports yes and no.
yes SIDE_YES
no SIDE_NO
SIDE_UNSET

yes no

statusstringrequiredThe current status of this order.
resting OrderStatusResting
canceled OrderStatusCanceled
executed OrderStatusExecuted
pending OrderStatusPending  Will be used for order queue to represent orders that haven't been matched yet.

resting canceled executed pending

taker_feesint64Fees paid on filled taker contracts, in cents.

taker_fill_costint64requiredThe cost of filled taker orders in cents.

tickerstringrequiredUnique identifier for markets.

typestringrequiredRepresenting order type; currently supports "market" and "limit".
OrderTypeUnknown
market OrderTypeMarket
limit OrderTypeLimit

market limit

user_idstringyes_priceint64requiredThe yes price for this order in cents.

Updated 5 months ago

[BatchCancelOrders](/reference/batchcancelorders-1)[CancelOrder](/reference/cancelorder-1)Did this page help you?YesNo

================================================================================

# CancelOrder

Source: https://trading-api.readme.io/reference/cancelorder-1
Extraction Method: playwright

# CancelOrder
deletehttps://api.elections.kalshi.com/trade-api/v2/portfolio/orders/{order_id}Endpoint for canceling orders.

The value for the orderId should match the id field of the order you want to decrease.
Commonly, DELETE-type endpoints return 204 status with no body content on success.
But we can't completely delete the order, as it may be partially filled already.
Instead, the DeleteOrder endpoint reduce the order completely,
essentially zeroing the remaining resting contracts on it.
The zeroed order is returned on the response payload as a form of validation for the client.

Path Paramsorder_iduuidrequiredOrder_id input for the current order.

Response
# 200
Response bodyobjectorderobjectrequiredRepresents member orders in the API.

When an order is matched multiple trades can be created this can be tracked by looking into the trade.orderId field.

actionstringrequiredRepresenting trade action; currently supports buy and sell.
buy OrderActionBuy
sell OrderActionSell
OrderActionUnknown

buy sell

client_order_idstringrequiredcreated_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

expiration_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

fill_countint32requiredThe size of filled orders (maker + taker)

initial_countint32requiredThe initial size of the order (contract units).

last_update_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

maker_feesint64Fees paid on filled maker contracts, in cents.

maker_fill_costint64requiredThe cost of filled maker orders in cents.

no_priceint64requiredSubmitting price of the No side of the trade, in cents.
Exactly one of yes_price and no_price must be passed. If both prices are passed, return 400.

order_idstringrequiredUnique identifier for orders.

queue_positionint32Position in the priority queue at a given price level

remaining_countint32requiredThe size of the remaining resting orders (contract units).

sidestringrequiredRepresenting direction of the order; currently supports yes and no.
yes SIDE_YES
no SIDE_NO
SIDE_UNSET

yes no

statusstringrequiredThe current status of this order.
resting OrderStatusResting
canceled OrderStatusCanceled
executed OrderStatusExecuted
pending OrderStatusPending  Will be used for order queue to represent orders that haven't been matched yet.

resting canceled executed pending

taker_feesint64Fees paid on filled taker contracts, in cents.

taker_fill_costint64requiredThe cost of filled taker orders in cents.

tickerstringrequiredUnique identifier for markets.

typestringrequiredRepresenting order type; currently supports "market" and "limit".
OrderTypeUnknown
market OrderTypeMarket
limit OrderTypeLimit

market limit

user_idstringyes_priceint64requiredThe yes price for this order in cents.

reduced_byint32requiredReducedBy is how much the count of the order was reduced by because of this operation.

Updated 5 months ago

[GetOrder](/reference/getorder-1)[AmendOrder](/reference/amendorder-1)Did this page help you?YesNo

================================================================================

# AmendOrder

Source: https://trading-api.readme.io/reference/amendorder-1
Extraction Method: playwright

# AmendOrder
posthttps://api.elections.kalshi.com/trade-api/v2/portfolio/orders/{order_id}/amendEndpoint for amending the max number of fillable contracts and/or price in an existing order. Max fillable contracts is remaining_count + fill_count.

Path Paramsorder_iduuidrequiredID of the order to be amended.

Body ParamsOrder data

actionstringrequiredSpecifies if this is a buy or sell order. Cannot be amended and is validated against original order.

client_order_idstringrequiredcountint32requiredNumber of contracts to be bought or sold. This is the max number of possible filled contracts.

no_priceint64Submitting price of the No side of the trade, in cents.
Exactly one of yes_price and no_price must be passed. If both prices are passed, return 400.

sidestringrequiredSpecifies if this is a 'yes' or 'no' order. Cannot be amended and is validated against original order.

tickerstringrequiredThe ticker of the market the order will be placed in. Cannot be amended and is validated against original order.

updated_client_order_idstringrequiredyes_priceint64Submitting price of the Yes side of the trade, in cents.
Exactly one of yes_price and no_price must be passed. If both prices are passed, return 400.

Response
# 201
Response bodyobjectold_orderobjectRepresents member orders in the API.

When an order is matched multiple trades can be created this can be tracked by looking into the trade.orderId field.

actionstringrequiredRepresenting trade action; currently supports buy and sell.
buy OrderActionBuy
sell OrderActionSell
OrderActionUnknown

buy sell

client_order_idstringrequiredcreated_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

expiration_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

fill_countint32requiredThe size of filled orders (maker + taker)

initial_countint32requiredThe initial size of the order (contract units).

last_update_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

maker_feesint64Fees paid on filled maker contracts, in cents.

maker_fill_costint64requiredThe cost of filled maker orders in cents.

no_priceint64requiredSubmitting price of the No side of the trade, in cents.
Exactly one of yes_price and no_price must be passed. If both prices are passed, return 400.

order_idstringrequiredUnique identifier for orders.

queue_positionint32Position in the priority queue at a given price level

remaining_countint32requiredThe size of the remaining resting orders (contract units).

sidestringrequiredRepresenting direction of the order; currently supports yes and no.
yes SIDE_YES
no SIDE_NO
SIDE_UNSET

yes no

statusstringrequiredThe current status of this order.
resting OrderStatusResting
canceled OrderStatusCanceled
executed OrderStatusExecuted
pending OrderStatusPending  Will be used for order queue to represent orders that haven't been matched yet.

resting canceled executed pending

taker_feesint64Fees paid on filled taker contracts, in cents.

taker_fill_costint64requiredThe cost of filled taker orders in cents.

tickerstringrequiredUnique identifier for markets.

typestringrequiredRepresenting order type; currently supports "market" and "limit".
OrderTypeUnknown
market OrderTypeMarket
limit OrderTypeLimit

market limit

user_idstringyes_priceint64requiredThe yes price for this order in cents.

orderobjectrequiredRepresents member orders in the API.

When an order is matched multiple trades can be created this can be tracked by looking into the trade.orderId field.

actionstringrequiredRepresenting trade action; currently supports buy and sell.
buy OrderActionBuy
sell OrderActionSell
OrderActionUnknown

buy sell

client_order_idstringrequiredcreated_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

expiration_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

fill_countint32requiredThe size of filled orders (maker + taker)

initial_countint32requiredThe initial size of the order (contract units).

last_update_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

maker_feesint64Fees paid on filled maker contracts, in cents.

maker_fill_costint64requiredThe cost of filled maker orders in cents.

no_priceint64requiredSubmitting price of the No side of the trade, in cents.
Exactly one of yes_price and no_price must be passed. If both prices are passed, return 400.

order_idstringrequiredUnique identifier for orders.

queue_positionint32Position in the priority queue at a given price level

remaining_countint32requiredThe size of the remaining resting orders (contract units).

sidestringrequiredRepresenting direction of the order; currently supports yes and no.
yes SIDE_YES
no SIDE_NO
SIDE_UNSET

yes no

statusstringrequiredThe current status of this order.
resting OrderStatusResting
canceled OrderStatusCanceled
executed OrderStatusExecuted
pending OrderStatusPending  Will be used for order queue to represent orders that haven't been matched yet.

resting canceled executed pending

taker_feesint64Fees paid on filled taker contracts, in cents.

taker_fill_costint64requiredThe cost of filled taker orders in cents.

tickerstringrequiredUnique identifier for markets.

typestringrequiredRepresenting order type; currently supports "market" and "limit".
OrderTypeUnknown
market OrderTypeMarket
limit OrderTypeLimit

market limit

user_idstringyes_priceint64requiredThe yes price for this order in cents.

Updated 2 months ago

[CancelOrder](/reference/cancelorder-1)[DecreaseOrder](/reference/decreaseorder-1)Did this page help you?YesNo

================================================================================

# DecreaseOrder

Source: https://trading-api.readme.io/reference/decreaseorder-1
Extraction Method: playwright

# DecreaseOrder
posthttps://api.elections.kalshi.com/trade-api/v2/portfolio/orders/{order_id}/decreaseEndpoint for decreasing the number of contracts in an existing order.
This is the only kind of edit available on order quantity.
Cancelling an order is equivalent to decreasing an order amount to zero.

Path Paramsorder_iduuidrequiredID of the order to be decreased.

Body ParamsOrder data

reduce_byint32Number of contracts to decrease the order's count by.
One of reduce_by or reduce_to must be provided.

reduce_toint32Number of contracts to decrease the order to.  If the orders remaining count is lower, it does nothing.
One of reduce_by or reduce_to must be provided

Response
# 201
Response bodyobjectorderobjectrequiredRepresents member orders in the API.

When an order is matched multiple trades can be created this can be tracked by looking into the trade.orderId field.

actionstringrequiredRepresenting trade action; currently supports buy and sell.
buy OrderActionBuy
sell OrderActionSell
OrderActionUnknown

buy sell

client_order_idstringrequiredcreated_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

expiration_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

fill_countint32requiredThe size of filled orders (maker + taker)

initial_countint32requiredThe initial size of the order (contract units).

last_update_timedate-timeDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

maker_feesint64Fees paid on filled maker contracts, in cents.

maker_fill_costint64requiredThe cost of filled maker orders in cents.

no_priceint64requiredSubmitting price of the No side of the trade, in cents.
Exactly one of yes_price and no_price must be passed. If both prices are passed, return 400.

order_idstringrequiredUnique identifier for orders.

queue_positionint32Position in the priority queue at a given price level

remaining_countint32requiredThe size of the remaining resting orders (contract units).

sidestringrequiredRepresenting direction of the order; currently supports yes and no.
yes SIDE_YES
no SIDE_NO
SIDE_UNSET

yes no

statusstringrequiredThe current status of this order.
resting OrderStatusResting
canceled OrderStatusCanceled
executed OrderStatusExecuted
pending OrderStatusPending  Will be used for order queue to represent orders that haven't been matched yet.

resting canceled executed pending

taker_feesint64Fees paid on filled taker contracts, in cents.

taker_fill_costint64requiredThe cost of filled taker orders in cents.

tickerstringrequiredUnique identifier for markets.

typestringrequiredRepresenting order type; currently supports "market" and "limit".
OrderTypeUnknown
market OrderTypeMarket
limit OrderTypeLimit

market limit

user_idstringyes_priceint64requiredThe yes price for this order in cents.

Updated 5 months ago

[AmendOrder](/reference/amendorder-1)[GetPositions](/reference/getpositions-1)Did this page help you?YesNo

================================================================================

# GetPositions

Source: https://trading-api.readme.io/reference/getpositions-1
Extraction Method: playwright

# GetPositions
gethttps://api.elections.kalshi.com/trade-api/v2/portfolio/positionsEndpoint for getting all market positions for the member.

Query ParamscursorstringThe Cursor represents a pointer to the next page of records in the pagination.
So this optional parameter, when filled, should be filled with the cursor string returned in a previous request to this end-point.
Filling this would basically tell the api to get the next page containing the number of records passed on the limit parameter.
On the other side not filling it tells the api you want to get the first page for another query.
The cursor does not store any filters, so if any filter parameters like settlement_status, ticker, or event_ticker were passed in the original query they must be passed again.

limitint321 to 1000Parameter to specify the number of results per page. Defaults to 100.

count_filterstringRestricts the positions to those with any of following fields with non-zero values, as a comma separated list.
The following values are accepted: position, total_traded, resting_order_count

settlement_statusstringSettlement status of the markets to return. Defaults to unsettled.
all SettlementStatusAll
settled SettlementStatusSettled
unsettled SettlementStatusUnsettled

allsettledunsettledtickerstringTicker of desired positions.

event_tickerstringEvent ticker of desired positions.

Response
# 200
Response bodyobjectcursorstringThe Cursor represents a pointer to the next page of records in the pagination.
Use the value returned here in the cursor query parameter for this end-point to get the next page containing limit records.
An empty value of this field indicates there is no next page.

event_positionsarray of objectsrequiredList of event positions.

event_positions*objectevent_exposureint64requiredCost of the aggregate event position in cents.

event_tickerstringrequiredUnique identifier for events.

fees_paidint64requiredFees paid on fill orders, in cents.

realized_pnlint64requiredLocked in profit and loss, in cents.

resting_order_countint32requiredAggregate size of resting orders in contract units.

total_costint64requiredTotal spent on this event in cents.

market_positionsarray of objectsrequiredList of market positions.

market_positions*objectfees_paidint64requiredFees paid on fill orders, in cents.

last_updated_tsdate-timerequiredlast time the position is updated.

market_exposureint64requiredCost of the aggregate market position in cents.

positionint32requiredNumber of contracts bought in this market. Negative means NO contracts and positive means YES contracts.

realized_pnlint64requiredLocked in profit and loss, in cents.

resting_orders_countint32requiredAggregate size of resting orders in contract units.

tickerstringrequiredUnique identifier for the market.

total_tradedint64requiredTotal spent on this market in cents.

Updated 5 months ago

[DecreaseOrder](/reference/decreaseorder-1)[GetOrderQueuePosition](/reference/getorderqueueposition-1)Did this page help you?YesNo

================================================================================

# GetOrderQueuePosition

Source: https://trading-api.readme.io/reference/getorderqueueposition-1
Extraction Method: playwright

# GetOrderQueuePosition
gethttps://api.elections.kalshi.com/trade-api/v2/portfolio/orders/{order_id}/queue_positionEnd-point for getting an order's queue position in the order book.
This represents the amount of orders that need to be matched before this order receives a partial or full match.
Queue position is determined using a price-time priority.

Path Paramsorder_iduuidrequiredOrder_id input for the current order.

Response
# 200
Response bodyobjectqueue_positionint32requiredThe position of the order in the queue.

Updated 29 days ago

[GetPositions](/reference/getpositions-1)[GetPortfolioRestingOrderTotalValue](/reference/getportfoliorestingordertotalvalue-1)Did this page help you?YesNo

================================================================================

# GetPortfolioRestingOrderTotalValue

Source: https://trading-api.readme.io/reference/getportfoliorestingordertotalvalue-1
Extraction Method: playwright

# GetPortfolioRestingOrderTotalValue
gethttps://api.elections.kalshi.com/trade-api/v2/portfolio/summary/total_resting_order_valueEndpoint for getting the total value, in cents, of resting orders.
This endpoint is only intended for use by FCM members (rare).
Note: If you're uncertain about this endpoint, it likely does not apply to you.

Response
# 200
Response bodyobjecttotal_valueint64requiredUpdated 5 months ago

[GetOrderQueuePosition](/reference/getorderqueueposition-1)[GetSettlements](/reference/getsettlements-1)Did this page help you?YesNo

================================================================================

# GetSettlements

Source: https://trading-api.readme.io/reference/getsettlements-1
Extraction Method: playwright

# GetSettlements
gethttps://api.elections.kalshi.com/trade-api/v2/portfolio/settlementsEndpoint for getting the member's settlements historical track.

Query Paramslimitint641 to 1000Parameter to specify the number of results per page. Defaults to 100.

tickerstringRestricts the response to trades in a specific market.

event_tickerstringRestricts the response to orders in a single event.

min_tsint64Restricts the response to settlements after a timestamp.

max_tsint64Restricts the response to settlements before a timestamp.

cursorstringThe Cursor represents a pointer to the next page of records in the pagination.
So this optional parameter, when filled, should be filled with the cursor string returned in a previous request to this end-point.
Filling this would basically tell the api to get the next page containing the number of records passed on the limit parameter.
On the other side not filling it tells the api you want to get the first page for another query.

Response
# 200
Response bodyobjectcursorstringThe Cursor represents a pointer to the next page of records in the pagination.
Use the value returned here in the cursor query parameter for this end-point to get the next page containing limit records.
An empty value of this field indicates there is no next page.

settlementsarray of objectsrequiredSettlement summaries for all markets the user participated in

settlements*objectmarket_resultstringrequiredSettlement result for this market.

no_countint64requiredNumber of no contracts owned on settlement.

no_total_costint64requiredCost of the aggregate no position in this market on settlement in cents.

revenueint64requiredValue earned in this settlement in cents.

settled_timedate-timerequiredDate and time in the ISO 8601 spec. Example: 2022-11-30T15:00:00Z

tickerstringrequiredUnique identifier for markets.

yes_countint64requiredNumber of yes contracts owned on settlement.

yes_total_costint64requiredCost of the aggregate yes position in this market on settlement in cents.

Updated 29 days ago

[GetPortfolioRestingOrderTotalValue](/reference/getportfoliorestingordertotalvalue-1)[structured_target](/reference/structured_target-1)Did this page help you?YesNo

================================================================================

# GetStructuredTarget

Source: https://trading-api.readme.io/reference/getstructuredtarget-1
Extraction Method: playwright

# GetStructuredTarget
gethttps://api.elections.kalshi.com/trade-api/v2/structured_targets/{structured_target_id}Endpoint for getting data about a specific structured target by its ID.

Path Paramsstructured_target_idstringrequiredThe ID of the structured target to get.

Response
# 200
Response bodyobjectstructured_targetobjectrequireddetailsobjectrequiredHas additional fieldsidstringrequiredUnique identifier for the structured target

namestringrequiredName of the structured target

source_idstringSource id of structured target if available

typestringrequiredType of the structured target

Updated 5 months ago

[GetSettlements](/reference/getsettlements-1)Did this page help you?YesNo

================================================================================

## Failed Pages

- https://trading-api.readme.io/reference/getting-started: Duplicate content
- https://trading-api.readme.io/reference/public: Duplicate content
- https://trading-api.readme.io/reference/communications-1: Duplicate content
- https://trading-api.readme.io/reference/market-1: Duplicate content
- https://trading-api.readme.io/reference/exchange-1: Duplicate content
- https://trading-api.readme.io/reference/milestone-1: Duplicate content
- https://trading-api.readme.io/reference/collection-1: Duplicate content
- https://trading-api.readme.io/reference/portfolio-1: Duplicate content
- https://trading-api.readme.io/reference/structured_target-1: Duplicate content
- https://trading-api.readme.io/v2.0.1/reference: Duplicate content
- https://trading-api.readme.io/v2.0.2/reference: Duplicate content
- https://trading-api.readme.io/v2.0.3/reference: Duplicate content
- https://trading-api.readme.io/v2.0.4/reference: Duplicate content
- https://trading-api.readme.io/v2.0.5/reference: Duplicate content
