If you'd like to share your regex or workflow here, please create an issue labeled `share regex/workflow`, see [this guide](https://github.com/aj3423/SpamBlocker/issues/249) for instructions.

### FRANCE Metropole
- [A short and easy to read regex for France Metropole](https://github.com/aj3423/SpamBlocker/issues/238) *(by @JEAYNE)*

``````
^(?:33|0)?(?:162|163|270|271|377|378|424|425|568|569|948|949)\d{6}$
``````

### FRANCE d'Outre-mer
- [A short and easy to read regex for France  DOM-TOM](https://github.com/aj3423/SpamBlocker/issues/239) *(by @JEAYNE)*

``````
^(?:33|0)?(?:9475|9476|9477|9478|9479)\d{5}$
``````

### France
- [Blocage Démarchage](https://github.com/aj3423/SpamBlocker/issues/226) *(by @hayvan96)*

``````
(?:33)?(1(?:62|63)|2(?:70|71)|3(?:77|78)|4(?:24|25)|5(?:68|69)|9(?:48|49))\d{6}
``````

### TestCountry
- [Test numbers](https://github.com/aj3423/SpamBlocker/issues/250) *(by @aj3423)*

``````
{
  "aa": "bb",
  "cc": 123
}
``````