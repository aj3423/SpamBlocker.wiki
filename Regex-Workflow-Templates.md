This page is contributed by: *[@Fred-Vatin](https://github.com/Fred-Vatin)*, *[@JEAYNE](https://github.com/JEAYNE)*, *[@Lindvorn](https://github.com/Lindvorn)*, *[@Malachiel87](https://github.com/Malachiel87)*, *[@Ofboir](https://github.com/Ofboir)*, *[@Percherie](https://github.com/Percherie)*, *[@PocketFR](https://github.com/PocketFR)*, *[@ToastedExplosve2134](https://github.com/ToastedExplosve2134)*, *[@aj3423](https://github.com/aj3423)*, *[@emrocode](https://github.com/emrocode)*, *[@hayvan96](https://github.com/hayvan96)*, *[@kamanrique](https://github.com/kamanrique)*, *[@lucasmz-dev](https://github.com/lucasmz-dev)*, *[@markus-wa](https://github.com/markus-wa)*, *[@raphaeldore](https://github.com/raphaeldore)*, *[@revanmj](https://github.com/revanmj)*, *[@vanek49](https://github.com/vanek49)* 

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

## 🇨🇴 Colombia
#### [southamerica spam](https://github.com/aj3423/SpamBlocker/issues/631)
```
## 🇨🇴 Colombia — Common mobile spam prefixes

Regex to block calls/SMS from common Colombian spam-call prefixes 
(collections agencies, telemarketing, etc). Apply this under 
"Number Rules", field type "Phone Number":

^(302|323|324|325|326|350|351|352|353|354|355|356|357|358|359|360|
361|362|363|364|365|366|367|368|369|370|371|372|373|374|375|376|
377|378|379|380|381|382|383|384|385|386|387|388|389|310565).*

Type: Blacklist / Block

## ⚠️ Common mistakes when writing this rule (learned the hard way)

1. **Wrong field mode**: if you enter this under "Contact Prefix" 
   instead of "Phone Number", it matches against the saved contact 
   name, not the incoming number — so it silently never blocks 
   unknown callers.

2. **Comma-separated lists don't work the same in every field.** 
   The "Phone Number" field treats the whole box as ONE regex — 
   commas are literal characters, not an OR-list separator. Use 
   real alternation with `|` inside `(...)` instead, as shown above. 
   (The "Contact Prefix" field does support comma-separated literal 
   prefixes, which is a different behavior — easy to mix up.)

3. **`*` needs a `.` before it.** `323*` in regex means "zero or 
   more repetitions of 3", not "323 followed by anything". Use 
   `323.*` instead — or in this case, just group everything with `|` 
   as above and add a single trailing `.*`.

4. Test with "Rule Test" using a full local number 
   (e.g. 3241234567) before relying on it — the built-in tester 
   shows exactly which rule (if any) matched.

---

## 🇨🇴 Colombia — Prefijos de spam móvil comunes

Expresión regular para bloquear llamadas/SMS de prefijos comunes de 
spam en Colombia (cobranzas, telemercadeo, etc). Aplícala en 
"Reglas de número", campo tipo "Número de Teléfono":

^(302|323|324|325|326|350|351|352|353|354|355|356|357|358|359|360|
361|362|363|364|365|366|367|368|369|370|371|372|373|374|375|376|
377|378|379|380|381|382|383|384|385|386|387|388|389|310565).*

Tipo: Bloquear

## ⚠️ Errores comunes al escribir esta regla (aprendidos a las malas)

1. **Campo equivocado**: si la escribes en "Prefijo de Contacto" en 
   vez de "Número de Teléfono", compara contra el nombre guardado 
   del contacto, no contra el número entrante — así que nunca 
   bloquea a desconocidos, sin avisar.

2. **Las listas separadas por comas no funcionan igual en todos los 
   campos.** El campo "Número de Teléfono" trata todo el cuadro de 
   texto como UNA sola expresión regular — las comas son caracteres 
   literales, no un separador de lista OR. Usa alternancia real con 
   `|` dentro de `(...)`, como arriba. (El campo "Prefijo de 
   Contacto" sí soporta listas separadas por comas — es un 
   comportamiento distinto, fácil de confundir.)

3. **El `*` necesita un `.` antes.** `323*` en regex significa "cero 
   o más repeticiones de 3", no "323 seguido de cualquier cosa". Usa 
   `323.*` en su lugar — o en este caso, agrupa todo con `|` como 
   arriba y añade un solo `.*` al final.

4. Prueba con "Prueba de reglas" usando un número local completo 
   (ej. 3241234567) antes de confiar en la regla — el probador 
   integrado muestra exactamente qué regla (si alguna) coincidió.
```

## 🇫🇷 France
#### [Query API: Dois-je répondre?](https://github.com/aj3423/SpamBlocker/issues/528)
```json
{
	"id": 2,
	"desc": "Dois-je répondre?",
	"actions": [
		{
			"type": "ParseIncomingNumber",
			"numberFilter": "^(?:\\+33|33|0)?\\d{9}$"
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
			"strategy": "DirectVerdict",
			"negativeSig": "<div class=\"score negative\"><\/div>",
			"negativeFlags": 5,
			"positiveSig": "<div class=\"score positive\"><\/div>",
			"positiveFlags": 5,
			"categorySig": "Cat[eé]gories.*<li class='active.*?'>\\d+x ([a-zA-Z0-9'éèàêâç\/ ]+)<\/li>",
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

#### [démarchage téléphonique en métropole](https://github.com/aj3423/SpamBlocker/issues/524)
```
^(?:33)?(16[23]|268[89]|27[01]|37[78]|42[45]|56[89]|598[7-9]|947[5-9]|94[89])\d{5,6}$
```

N’utilisez aucun flag RegEx.

Les numéros de démarchage sont encadrés par l’ARCEP. Il doivent utiliser un certain schéma défini [ici](https://www.arcep.fr/la-regulation/grands-dossiers-thematiques-transverses/la-numerotation.html#c8961). Ils sont labellisés tels que : **_Numéros polyvalents vérifiés (pouvant être utilisés comme numéro d’appelant par des systèmes automatisés d’appels et d’envoi de messages)_**. Ainsi, ils sont facilement identifiables puisque commençant toujours par certains numéros.

En ajoutant cette RegEx, tous ces numéros sont bloqués. Ils sont responsables de la très grande majorité des appels indésirables.

#### [Onoff](https://github.com/aj3423/SpamBlocker/issues/399)
```
^(33)?(64466|64467|64468|64469|7568|7569)\d{4,5}$
```

#### [d'Outre-mer](https://github.com/aj3423/SpamBlocker/issues/239)
| Region | valid regex |
|--------|-------|
| Guadeloupe, Saint-Martin et Saint-Barthélemy | ^(?:590\|0)9475\d{5}$ |
| Guyane  | ^(?:594\|0)9476\d{5}$
|  Martinique | ^(?:596\|0)9477\d{5}$ |
| La Réunion, Mayotte et autres territoires de l’Océan Indien | ^(?:262\|0)(?:9478\|9479)\d{5}$ |

Source:  This [pdf](https://www.arcep.fr/uploads/tx_gsavis/22-1583.pdf) published by ARCEP.
Jump to: Annexe N°1, Chapter 2.3.7 "Conditions spécifiques aux numéros polyvalents vérifiés", Page 23/65.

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

## 🇵🇾 Paraguay
#### [Lista Hũ API integration](https://github.com/aj3423/SpamBlocker/issues/633)
```json
{
    "type": "QueryApi",
    "id": 1,
    "desc": "LISTAHU",
    "actions": [
        {
            "type": "ParseIncomingNumber",
            "numberFilter": ".*",
            "forwardType": 0
        },
        {
            "type": "HttpDownload",
            "method": 0,
            "url": "https://listahu.org/api/v1/denuncias/?numero={number}",
            "header": "",
            "body": "",
            "enableRetry": false,
            "retryTimes": 0,
            "retryDelayMs": 0
        },
        {
            "type": "ParseQueryResult",
            "strategy": "DirectVerdict",
            "negativeSig": "\"numero\":.\"(.+?)\"",
            "negativeFlags": 0,
            "positiveSig": "",
            "positiveFlags": 0,
            "negativeFormula": null,
            "positiveFormula": null,
            "categorySig": "\"tipo\":.\"(.+?)\"",
            "categoryFlags": 0,
            "commentSig": "\"desc\":.\"(.+?)\"",
            "commentFlags": 0,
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

## 🇪🇸 Spain
#### [Lista Spam España / Spain Spam List](https://github.com/aj3423/SpamBlocker/issues/698)
```json
{
    "id": 2,
    "desc": "Lista Spam España",
    "trigger": {
        "type": "Schedule",
        "enabled": true,
        "schedule": {
            "type": "Daily",
            "time": {
                "hour": 20,
                "min": 0
            }
        },
        "workUUID": "d2be209a-6748-45bd-9dc6-4462400b7f65"
    },
    "actions": [
        {
            "type": "HttpDownload",
            "method": 0,
            "url": "https://raw.codeberg.page/mv12star/lista-telefonos-spam/@main/numeros_spam_blocker.txt",
            "header": "",
            "body": "",
            "enableRetry": true,
            "retryTimes": 2,
            "retryDelayMs": 200
        },
        {
            "type": "ParseCSV",
            "columnMapping": "{}"
        },
        {
            "type": "ImportToSpamDB",
            "importReason": "Manually"
        }
    ],
    "customTags": {}
}
```

## 🇬🇧 UK
#### [IPQS / ipqualityscore.com](https://github.com/aj3423/SpamBlocker/issues/700)
This specific setup is for UK numbers, but IPQS can do other countries too

```json
{
  "type": "QueryApi",
  "id": 1,
  "desc": "IPQS Phone Validation",
  "actions": [
    {
      "type": "ParseIncomingNumber",
      "numberFilter": "^(?:\\+44|0044|44|0)[\\s.-]?\\d(?:[\\s.-]?\\d){9}$"
    },
    {
      "type": "HttpDownload",
      "method": 0,
      "url": "https://www.ipqualityscore.com/api/json/phone?phone={number}&country=GB",
      "header": "IPQS-KEY: _______YOUR_IPQS_API_KEY________",
      "body": "",
      "enableRetry": false,
      "retryTimes": 0,
      "retryDelayMs": 0
    },
    {
      "type": "ParseQueryResult",
      "strategy": "DirectVerdict",
      "negativeSig": "\"spammer\":\\s*true|\"recent_abuse\":\\s*true|\"risky\":\\s*true|\"fraud_score\":\\s*(?:100|7[5-9]|[89]\\d)",
      "negativeFlags": 0,
      "positiveSig": "\"success\":\\s*true",
      "positiveFlags": 0,
      "negativeFormula": null,
      "positiveFormula": null,
      "categorySig": "\"(spammer|recent_abuse|VOIP|prepaid|risky)\":\\s*true",
      "categoryFlags": 0,
      "commentSig": "\"carrier\":\\s*\"([^\"]+)\"",
      "commentFlags": 0,
      "categoryMapping": "{\"spammer\":\"Spammer\",\"recent_abuse\":\"Recent abuse\",\"VOIP\":\"VoIP\",\"prepaid\":\"Prepaid\",\"risky\":\"Risky\"}"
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

## 🇺🇸 US
#### [Toll-free](https://github.com/aj3423/SpamBlocker/issues/676)
Import this regex to block toll-free numbers.
```
{
    "pattern": "(800|888|877|866|855|844|833).{7}",
    "patternFlags": 8192,
    "description": "toll-free"
}
```
The flag `Ignore Country Code` strips leading +, 1 and 0s automatically.

## 🌐 International
#### [Check SMS using Google Gemini](https://github.com/aj3423/SpamBlocker/issues/589)
> [!WARNING]  
> Charges will apply once the Gemini free tier quota is exceeded. This usually won't happen unless you get flooded with a massive number of messages

Here is how to screen SMS messages using gemini flash 3.5 :

1. Create API key: https://aistudio.google.com/app/api-keys
2. Replace the `_______YOUR_API_KEY________` below with your key
```json
{
    "type": "QueryApi",
    "id": 1,
    "desc": "Gemini AI",
    "actions": [
        {
            "type": "InterceptSms"
        },
        {
            "type": "HttpDownload",
            "method": 1,
            "url": "https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash:generateContent",
            "header": "Content-Type: application/json\nx-goog-api-key: _______YOUR_API_KEY________",
            "body": "{\n  \"systemInstruction\": {\n    \"parts\": [\n      {\n        \"text\": \"You are a strict categorization bot. You must respond with EXACTLY ONE WORD from this list: Political, Fraud, Survey, Marketing, or Valid. No explanations, no markdown, no punctuation.\"\n      }\n    ]\n  },\n  \"contents\": [\n    {\n      \"parts\": [\n        {\n          \"text\": \"Categorize this SMS message: {escape({sms})}\"\n        }\n      ]\n    }\n  ],\n  \"generationConfig\": {\n    \"temperature\": 0.0,\n    \"maxOutputTokens\": 150\n  }\n}",
            "enableRetry": false,
            "retryTimes": 0,
            "retryDelayMs": 0
        },
        {
            "type": "ParseQueryResult",
            "negativeSig": "\"text\":\\s*\"(Political|Fraud|Survey|Marketing)",
            "negativeFlags": 0,
            "positiveSig": "\"text\":\\s*\"Valid",
            "positiveFlags": 0,
            "categorySig": "\"text\":\\s*\"([A-Za-z]+)",
            "categoryFlags": 0,
            "commentSig": "",
            "commentFlags": 0,
            "categoryMapping": ""
        }
    ],
    "enabled": true
}
```
3. Import the modified json into SpamBlocker:
`Query API section -> New -> Import`

#### [Block numbers from Maghreb](https://github.com/aj3423/SpamBlocker/issues/525)
```
^(\+|00)(212|213|216|218|222)\d+$
```



> [!IMPORTANT]
> **Only useful if you reside OUTSIDE the Maghreb** and receive some spams from there.
> Enable the `Raw Number` flag as in the screenshot below. _This should prevent issues with local numbers in their national format._

<img width="300" alt="Image" src="https://github.com/user-attachments/assets/4ae45871-030b-4e06-aab0-1f04c634a506" />

This RegEx matches those countries:
| Country | Country Code |
| :--- | :--- |
| Algeria | +213 |
| Libya | +218 |
| Mauritania | +222 |
| Morocco | +212 |
| Tunisia | +216 |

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

## 🌐 INTERNATIONAL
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