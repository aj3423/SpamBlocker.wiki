If you want to share your regex here, please fire an issue with the 'share regex' label.

# Country
- [Description Q&A Limited to this length Mobile phone number](https://github.com/aj3423/SpamBlocker/issues/232) *(by @Zig-VS-TypeScript-VS)*

    - .{0,9}.{11,}
    - Does this mean that only numbers with a length of 10 digits are allowed to be passed in?
    - Is this rule correct?
    - 
    - Will this include area codes such as +1 +44?

# France
- [Blocage Démarchage](https://github.com/aj3423/SpamBlocker/issues/226) *(by @hayvan96)*

    - (?:33)?(1(?:62|63)|2(?:70|71)|3(?:77|78)|4(?:24|25)|5(?:68|69)|9(?:48|49))\d{6}

# TestCountry
- [Virtual numbers](https://github.com/aj3423/SpamBlocker/issues/225) *(by @aj3423)*

    - `(123.*|456.+)`
    - more lines ....