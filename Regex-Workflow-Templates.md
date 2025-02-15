This page is contributed by: *[@JEAYNE](https://github.com/JEAYNE)*, *[@PocketFR](https://github.com/PocketFR)*, *[@aj3423](https://github.com/aj3423)*, *[@hayvan96](https://github.com/hayvan96)* 

If you'd like to share your regex/workflow here, please check [this guide](https://github.com/aj3423/SpamBlocker/issues/249).

## Country
#### [Description](https://github.com/aj3423/SpamBlocker/issues/289)
```
eeee
```

## FRANCE Metropole
#### [A short and easy to read regex for France Metropole](https://github.com/aj3423/SpamBlocker/issues/238)
```
^(?:33|0)?(?:162|163|270|271|377|378|424|425|568|569|948|949)\d{6}$
```

## FRANCE d'Outre-mer
#### [A short and easy to read regex for France  DOM-TOM](https://github.com/aj3423/SpamBlocker/issues/239)
```
^(?:33|0)?(?:9475|9476|9477|9478|9479)\d{5}$
```

## France
#### [SIA request workflow (script)](https://github.com/aj3423/SpamBlocker/issues/265)
```
{
    "id": 1,
    "desc": "SIA France",
    "actions": [
        {
            "type": "ParseIncomingNumber",
            "numberFilter": "^(?:33:0)?\d{9}$"
        },
        {
            "type": "HttpDownload",
            "method": 0,
            "url": "https://www.doisjerepondre.fr/numero-de-telephone/0{domestic}",
            "header": "",
            "body": ""
        },
        {
            "type": "ParseQueryResult",
            "negativeSig": "\\dx négative",
            "negativeFlags": 5,
            "positiveSig": "",
            "positiveFlags": 5,
            "categorySig": "NéGATIVE ([A-Z]+)",
            "categoryFlags": 1029
        },
        {
            "type": "FilterSpamResult"
        },
        {
            "type": "ImportToSpamDB",
            "importReason": "Manually"
        }
    ],
    "enabled": true
}
```

#### [Blocage Démarchage](https://github.com/aj3423/SpamBlocker/issues/226)
```
(?:33)?(1(?:62|63)|2(?:70|71)|3(?:77|78)|4(?:24|25)|5(?:68|69)|9(?:48|49))\d{6}
```

## INTERNATIONAL
#### [IPQualityScore API](https://github.com/aj3423/SpamBlocker/issues/288)
You need an API key from https://www.ipqualityscore.com. The free plan can handle up to 35 requests per day and 1,000 per month.
Replace [API_KEY] with your own API Key in the URL.

```
{
    "id": 1,
    "desc": "IPQualityScore",
    "actions": [
        {
            "type": "ParseIncomingNumber",
            "numberFilter": ".*"
        },
        {
            "type": "HttpDownload",
            "method": 0,
            "url": "https://www.ipqualityscore.com/api/json/phone/[API_KEY]/{cc}{domestic}",
            "header": "",
            "body": ""
        },
        {
            "type": "ParseQueryResult",
            "negativeSig": "\"fraud_score\":(6\\d|7\\d|8\\d|9\\d|100)",
            "negativeFlags": 5,
            "positiveSig": "\"fraud_score\":(0|\\d|1\\d|2\\d|3\\d|4\\d)",
            "positiveFlags": 5,
            "categorySig": "",
            "categoryFlags": 5
        },
        {
            "type": "FilterSpamResult"
        },
        {
            "type": "ImportToSpamDB",
            "importReason": "Manually"
        }
    ],
    "enabled": true
}
```

#### [Tellows API Request](https://github.com/aj3423/SpamBlocker/issues/268)
Use Tellows API (You can adjust the domain name to your country)

```
{
	"id": 1,
	"desc": "Tellows",
	"actions": [
	  {
		"type": "ParseIncomingNumber",
		"numberFilter": ".*"
	  },
	  {
		"type": "HttpDownload",
		"method": 0,
		"url": "https://www.tellows.com/basic/num/%2B{cc}{domestic}?json=1",
		"header": "",
		"body": ""
	  },
	  {
		"type": "ParseQueryResult",
		"negativeSig": "\"score\":\"(7|8|9)\"",
		"negativeFlags": 5,
		"positiveSig": "\"score\":\"(1|2|3)\"",
		"positiveFlags": 5,
		"categorySig": "",
		"categoryFlags": 5
	  },
	  {
		"type": "FilterSpamResult"
	  },
	  {
		"type": "ImportToSpamDB",
		"importReason": "Manually"
	  }
	],
	"enabled": true
}
```