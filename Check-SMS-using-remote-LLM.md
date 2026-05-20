# Usin Groq AI
1. Register and login: https://console.groq.com/login
2. Open the API page: https://console.groq.com/keys
3. Press the "Create API key" button and copy it
4. Replace the `_______YOUR_API_KEY________` below with your key
```json
{
    "type": "QueryApi",
    "id": 1,
    "desc": "Groq",
    "actions": [
        {
            "type": "InterceptSms"
        },
        {
            "type": "HttpDownload",
            "method": 1,
            "url": "https://api.groq.com/openai/v1/chat/completions",
            "header": "Content-Type: application/json\nAuthorization: Bearer _______YOUR_API_KEY________",
            "body": "{\n \"model\": \"openai/gpt-oss-120b\",\n \"temperature\": 1,\n \"max_completion_tokens\": 8192,\n \"top_p\": 1,\n \"stream\": false,\n \"reasoning_effort\": \"medium\",\n \"stop\": null,\n \"messages\": [\n   {\n\t \"role\": \"user\",\n\t \"content\": \"Categorize this SMS message as Political, Fraud, Survey, or Marketing. If none applies, answer \\\"Valid\\\", otherwise, answer the category only, don't answer anything else. The SMS message is: {escape({sms})}\"\n   }\n ]\n}",
            "enableRetry": false,
            "retryTimes": 0,
            "retryDelayMs": 0
        },
        {
            "type": "ParseQueryResult",
            "negativeSig": "\"content\":\"(Political|Fraud|Survey|Marketing)\"",
            "negativeFlags": 0,
            "positiveSig": "\"content\":\"Valid\"",
            "positiveFlags": 0,
            "categorySig": "\"content\":\"(.*?)\"",
            "categoryFlags": 0,
            "commentSig": "",
            "commentFlags": 0,
            "categoryMapping": ""
        }
    ],
    "enabled": true
}
```
5. Import the modified json into SpamBlocker:

   `Query API` section -> `New` -> `Import`