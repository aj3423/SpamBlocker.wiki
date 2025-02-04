If you'd like to share your regex or workflow here, please create an issue labeled `share regex/workflow`, see [this guide](https://github.com/aj3423/SpamBlocker/issues/249) for instructions.

### Country
- [Description](https://github.com/aj3423/SpamBlocker/issues/269) *(by @aj3423)*

aaa
```
bbb
```

### FRANCE Metropole
- [A short and easy to read regex for France Metropole](https://github.com/aj3423/SpamBlocker/issues/238) *(by @JEAYNE)*

```
^(?:33|0)?(?:162|163|270|271|377|378|424|425|568|569|948|949)\d{6}$
```

### FRANCE d'Outre-mer
- [A short and easy to read regex for France  DOM-TOM](https://github.com/aj3423/SpamBlocker/issues/239) *(by @JEAYNE)*

```
^(?:33|0)?(?:9475|9476|9477|9478|9479)\d{5}$
```

### France
- [SIA request workflow (script)](https://github.com/aj3423/SpamBlocker/issues/265) *(by @hayvan96)*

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

- [Blocage Démarchage](https://github.com/aj3423/SpamBlocker/issues/226) *(by @hayvan96)*

```
(?:33)?(1(?:62|63)|2(?:70|71)|3(?:77|78)|4(?:24|25)|5(?:68|69)|9(?:48|49))\d{6}
```

### INTERNATIONAL
- [Tellows API Request](https://github.com/aj3423/SpamBlocker/issues/268) *(by @PocketFR)*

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