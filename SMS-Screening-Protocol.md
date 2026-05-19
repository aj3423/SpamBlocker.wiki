# Background 
  While Android has call screening feature that allows users to choose an app for blocking calls, it lacks system-level support for SMS screening. Fortunately, we can do it ourselves. 

  This was first seen in [QK SMS](https://github.com/moezbhatti/qksms/) and its forks [QUIK](https://github.com/quik-sms/quik) and [PVOT-OSS Messages](https://github.com/PVOT-OSS/Messages). That implementation is nearly perfect, but there's a limitation: [all provider apps are hardcoded](https://github.com/aj3423/quik/blob/208eb853657b31876bff4ca2af423a92fc9e28f4/presentation/src/main/AndroidManifest.xml#L273-L278), making it difficult to support new providers, as it requires additional code and publishing a new release. The new protocol aims to solve this.

# The protocol
Both the SMS app and providers must implement this action `sms.screening.provider.PublicSMSScreeningService`:
  - For SMS apps
  ```xml
    <queries>
      <intent>
          <action android:name="sms.screening.provider.PublicSMSScreeningService" />
      </intent>
    </queries>
  ```
  - For screening providers
  ```xml
    <service
        android:name=".service.PublicSMSScreeningService"
        android:exported="true">
        <intent-filter>
            <action android:name="sms.screening.provider.PublicSMSScreeningService" />
        </intent-filter>
    </service>
  ```
They then communicate via `Binder/Messenger/Intent`. 

Following definitions should remain consistent across all apps:
```
object Protocol {
    const val action = "sms.screening.provider.PublicSMSScreeningService"

    // The `Message.what` used in query and reply
    const val smsScreening = 1 
    const val smsScreeningResult = 2

    // SMS app should send the following to the provider (all optional)
    const val keyNumber = "number"
    const val keySmsContent = "smsContent"
    const val keySimSlot = "simSlot"

    // The provider should reply
    const val keyShouldBlock = "shouldBlock"
    const val keyReason = "reason" // Why the message is blocked or allowed (optional)
}
```

# Examples
- Using SpamBlocker as a provider in QUIK SMS
  - [QUIK implementation](https://github.com/aj3423/quik/blob/master/data/src/main/java/com/moez/QKSMS/blocking/SpamBlockerBlockingClient.kt) - Apks are available on the [release page](https://github.com/aj3423/quik/releases)
  - [SpamBlocker implementation](https://github.com/aj3423/SpamBlocker/blob/master/app/src/main/java/spam/blocker/service/PublicSMSScreeningService.kt) - It's now a built-in feature
- [A more complex example that handles timeout](https://github.com/aj3423/sms_screening_demo/)

# Benefits
- For SMS apps
  - Immediately gain advanced blocking features(e.g. AI-powered blocking), allowing devs to focus on UI/UX development. 
- For SpamBlocker
  - While it can handle SMS (notifications) by itself, handling messages and notifications in different apps makes an inconsistent user experience.
  - SpamBlocker can't delete messages, only the SMS app has that permission. With reliable spam detection, the SMS app will be able to auto clear spam messages.
- For users
  - Users will be able to choose whatever app(s) they want for SMS blocking.
  - Multiple screening apps can potentially work together, sequentially or even simultaneously, providing a more comprehensive screening result. (While technically this is possible for call screening as well, it's more practical for SMS)

# Problem
- This introduces extra development overhead for SMS apps, given that most of them already support regex filtering, this might not worth the effort.