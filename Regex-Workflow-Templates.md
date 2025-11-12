This page is contributed by: *[@JEAYNE](https://github.com/JEAYNE)*, *[@Lindvorn](https://github.com/Lindvorn)*, *[@Malachiel87](https://github.com/Malachiel87)*, *[@Ofboir](https://github.com/Ofboir)*, *[@Percherie](https://github.com/Percherie)*, *[@PocketFR](https://github.com/PocketFR)*, *[@hayvan96](https://github.com/hayvan96)*, *[@lucasmz-dev](https://github.com/lucasmz-dev)*, *[@ptr1120](https://github.com/ptr1120)*, *[@revanmj](https://github.com/revanmj)*, *[@vanek49](https://github.com/vanek49)* 

If you'd like to share your regex/workflow here, please check [this guide](https://github.com/aj3423/SpamBlocker/issues/249).

## 🇧🇷 Brazil
#### [Telemarketing prefix](https://github.com/aj3423/SpamBlocker/issues/420)
```regex
^(\+55|0)303\d{7}$
```

> [!IMPORTANT]
> 🇬🇧 Make sure the "Raw number" option is enabled in the regex flags.
>
> 🇧🇷 Certifique-se que a opção "Número bruto" está ativada nas flags de regex.

More info: https://www.gov.br/anatel/pt-br/regulado/numeracao/telemarketing-ativo-prefixo-0303

## 🇩🇪 Germany
#### [Workflow: PhoneBlock](https://github.com/aj3423/SpamBlocker/issues/418)
Phoneblock Workflow

Use Phoneblock API in a workflow to import phone numbers into your database, for offline access.
You should replace `<<your-phoneblock-api-key>>` with your Phoneblock Api key. You can adjust the number of votes.

```json
{
    "id": 5,
    "desc": "PhoneBlock Blocklist 🇩🇪 🌐",
    "trigger": {
        "type": "Schedule",
        "enabled": true,
        "schedule": {
            "type": "Periodically",
            "time": {
                "hour": 23,
                "min": 0
            }
        },
    },
    "actions": [
        {
            "type": "HttpDownload",
            "method": 0,
            "url": "https://phoneblock.net/phoneblock/api/blocklist?minVotes=4&format=xml",
            "header": "{bearer_auth(<<your-phoneblock-api-key>>)}",
            "body": ""
        },
        {
            "type": "ParseXML",
            "xpath": "/blocklist/numbers/phone-info/@phone"
        },
        {
            "type": "ConvertNumber",
            "from": "(^0+)",
            "flags": 0,
            "to": ""
        },
        {
            "type": "ImportToSpamDB",
            "importReason": "ByAPI"
        }
    ]
}
```

## 🇫🇷 FRANCE Metropole
#### [A short and easy to read regex for France Metropole](https://github.com/aj3423/SpamBlocker/issues/238)
```
^(?:33|0)?(?:162|163|270|271|377|378|424|425|568|569|948|949)\d{6}$
```

## 🇫🇷 FRANCE d'Outre-mer
#### [A short and easy to read regex for France  DOM-TOM](https://github.com/aj3423/SpamBlocker/issues/239)
| Region | valid regex |
|--------|-------|
| Guadeloupe, Saint-Martin et Saint-Barthélemy | ^(?:590\|0)9475\d{5}$ |
| Guyane  | ^(?:594\|0)9476\d{5}$
|  Martinique | ^(?:596\|0)9477\d{5}$ |
| La Réunion, Mayotte et autres territoires de l’Océan Indien | ^(?:262\|0)(?:9478\|9479)\d{5}$ |

Source:  This [pdf](https://www.arcep.fr/uploads/tx_gsavis/22-1583.pdf) published by ARCEP.
Jump to: Annexe N°1, Chapter 2.3.7 "Conditions spécifiques aux numéros polyvalents vérifiés", Page 23/65.

## 🇫🇷 France
#### [Onoff](https://github.com/aj3423/SpamBlocker/issues/399)
```
^(33)?(64466|64467|64468|64469|7568|7569)\d{4,5}$
```

#### [SIA](https://github.com/aj3423/SpamBlocker/issues/327)
```
{
    "id": 2,
    "desc": "SIA France",
    "actions": [
        {
            "type": "ParseIncomingNumber",
            "numberFilter": "^(?:33|0)?\\d{9}$"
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
            "positiveSig": "\\dx positive",
            "positiveFlags": 5,
            "categorySig": "Catégories.*1x ([a-zA-Z0-9' ]+)</li>",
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

#### [SIA request workflow (script)](https://github.com/aj3423/SpamBlocker/issues/265)
```
{
    "id": 1,
    "desc": "SIA France",
    "actions": [
        {
            "type": "ParseIncomingNumber",
            "numberFilter": "^(?:33:0)?\\d{9}$"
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

## 🇮🇹 Italy
#### [SIA (Chi le ha chiamato)](https://github.com/aj3423/SpamBlocker/issues/342)
Based on the original French SIA workflow i converted it for make it work with italy numbers (Chi le ha chiamato)
```
{
    "id": 6,
    "desc": "SIA Italy",
    "actions": [
        {
            "type": "ParseIncomingNumber",
            "numberFilter": ".*"
        },
        {
            "type": "HttpDownload",
            "method": 0,
            "url": "https://www.chistachiamando.it/numero-telefono/{domestic}",
            "header": "",
            "body": ""
        },
        {
            "type": "ParseQueryResult",
            "negativeSig": "\\dx negativa",
            "negativeFlags": 5,
            "positiveSig": "\\dx positiva",
            "positiveFlags": 5,
            "categorySig": "NEGATIVA ([A-Z]+)",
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

## 🇵🇱 Poland
#### [odebractelefon.pl integration](https://github.com/aj3423/SpamBlocker/issues/352)
```
{
    "id": 1,
    "desc": "odebractelefon.pl",
    "actions": [
        {
            "type": "ParseIncomingNumber",
            "numberFilter": ".*"
        },
        {
            "type": "HttpDownload",
            "method": 0,
            "url": "https://www.odebractelefon.pl/numer-telefonu/{domestic}",
            "header": "",
            "body": ""
        },
        {
            "type": "ParseQueryResult",
            "negativeSig": "\\dx negatywna",
            "negativeFlags": 5,
            "positiveSig": "\\dx pozytywna",
            "positiveFlags": 5,
            "categorySig": "Kategoria[\\S\\s]*\\dx ([a-zA-Z0-9' ]+)</li>",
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

## 🇺🇦 Ukraine
#### [telefonnyjdovidnyk](https://github.com/aj3423/SpamBlocker/issues/450)
```
{
    "id": 6,
    "desc": "[www.telefonnyjdovidnyk.com.ua](http://www.telefonnyjdovidnyk.com.ua/)",
    "actions": [
        {
            "type": "ParseIncomingNumber",
            "numberFilter": "\\d+"
        },
        {
            "type": "HttpDownload",
            "method": 0,
            "url": "[https://www.telefonnyjdovidnyk.com.ua/nomer/{number](https://www.telefonnyjdovidnyk.com.ua/nomer/%7Bnumber)}",
            "header": "",
            "body": ""
        },
        {
            "type": "ParseQueryResult",
            "negativeSig": "Ступінь небезпеки.*((?:7|8|9|10)\\d) %</span>",
            "negativeFlags": 5,
            "positiveSig": "Ступінь небезпеки.*((?:0|1|2)?\\d) %</span>",
            "positiveFlags": 5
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

#### [Callfilter API request](https://github.com/aj3423/SpamBlocker/issues/434)
```
{
    "id": 5,
    "desc": "CallFilter",
    "actions": [
        {
            "type": "ParseIncomingNumber",
            "numberFilter": ".*"
        },
        {
            "type": "HttpDownload",
            "method": 0,
            "url": "https://callfilter.app/{number}",
            "header": "",
            "body": ""
        },
        {
            "type": "ParseQueryResult",
            "negativeSig": "\\dx негативні",
            "negativeFlags": 5,
            "positiveSig": "\\dx позитивні",
            "positiveFlags": 5,
            "categorySig": "Categories.*?\\d+x ([a-zA-Zа-яА-Я0-9' ]+)</li>",
            "categoryFlags": 1029,
            "categoryMapping": ""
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

## 🌐 INTERNATIONAL
#### [Callfilter API request](https://github.com/aj3423/SpamBlocker/issues/343)
```
{
    "id": 7,
    "desc": "CallFilter",
    "actions": [
        {
            "type": "ParseIncomingNumber",
            "numberFilter": ".*"
        },
        {
            "type": "HttpDownload",
            "method": 0,
            "url": "https://callfilter.app/{number}",
            "header": "",
            "body": ""
        },
        {
            "type": "ParseQueryResult",
            "negativeSig": "\\dx negative",
            "negativeFlags": 5,
            "positiveSig": "\\dx positive",
            "positiveFlags": 5,
            "categorySig": "Categories.*1x ([a-zA-Z0-9' ]+)</li>",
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