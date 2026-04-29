# 🔒 HuBrowser: the Only 0-Tracking Browser 🚫👀

- Video: [How Browsers Track You (30s)](https://www.youtube.com/shorts/Kgjhg59UcaM)

> [!TIP] User trust is our foundation 🤝
> HuBrowser's paid version never collects any data! 🛡️
>
> We protect the most scarce resource in the AI era — private data.
>
> As AI develops, the value of your personal data will skyrocket 🚀, and the gap between HuBrowser and other "free browsers" that sell data will only grow wider.

> [!WARNING] Clarification ⚠️
> While HuBrowser itself performs zero tracking, the websites you visit may still collect your data. HuBrowser comes with basic protection, but the interaction between you and the websites remains your decision. 🕵️‍♂️
>
> The 0-tracking promise applies to everyday use. AI features may involve data collection.

## Technical Proof 🧑‍🔬

Verifying our 0-tracking claim is simple: an app either transmits data or it doesn't. You can independently confirm this without tech knowledge and see how other browsers track you 😉.

These verification methods fall into two main categories:

### 1. Package Analysis 📦🔍

> [!TIP]
> The tools we recommend are just examples. They are easy to use and unaffiliated with HuBrowser. Feel free to explore other options that suit your needs! 🧰

| **Tool:** [Warden](https://gitlab.com/AuroraOSS/AppWarden/-/releases) 🕵️‍♀️ | **Tool:** [AppManager](https://github.com/MuntashirAkon/AppManager) 🛠️ |
| :----------------------------------------------------------------------: | :--------------------------------------------------------------------: |
|  **Demo:** [Edge Video](https://www.youtube.com/shorts/Q8qMtp2Wwek) ▶️   | **Demo:** [Opera Video](https://www.youtube.com/shorts/uJIJzagV-cs) ▶️ |

Screenshot showing HuBrowser is clean:

| <img src='./warden.webp' alt='Warden showing HuBrowser is clean' loading='lazy' /> | <img src='./appmanager.webp' alt='AppManager showing HuBrowser is clean' loading='lazy' /> |
| :--------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------: |

- For experts:
- There's a "tracing" feature exposed in Settings. 🧑‍💻
- HuBrowser chose not to use the "Integrity API", obfuscation, encryption-shell and similar features. This keeps our app lightning fast ⚡ and easy for you to inspect 🔎, at the cost of weaker IP protection. Consider this our commitment to transparency! 🌈

### 2. Network Analysis 🌐📡

> [!TIP]
> We highly recommend our Middle Monitor to watch and speed up all your network traffic! 🚦 See exactly what every app is doing online, instantly. Just open the app and watch real-time traffic—no tech skills needed! [Free Download](https://play.google.com/store/apps/details?id=middle.monitor) 📲

- Monitor traffic on your device or network router. 🖥️📱
- These tools show which app sends data, how much, when, and to which IP address. 🗺️
- In corporate environments, your network administrator can assist. We gladly support institutional clients through their audit process. 🏢🤗

## Why Trust HuBrowser? 🤔💡

- **Google Play**
- Publishing on Google Play means Google screens apps for malicious or deceptive behavior. Our app page shows we are one of the few browsers committed to the Play Families Policy, prohibiting personal data collection and holding us legally accountable. ✅
- Google has insight into our app's internals and operates the Chrome browser itself. 🏢
- **Transparent Team**
- We maintain active social profiles across multiple platforms, so you know exactly who we are and how to reach us. 🌍
- Our founder is a Singapore programming champion and former Google engineer. 🏆
- **Sustainable Business Model**
- Our paid model aligns our success directly with user satisfaction and privacy, unlike free browsers often funded by data collection. We focus on building the best product, not maximizing data extraction. 💸🚫
- **Verify Our Claims**
- We encourage knowledgeable friends or experts to examine our app and confirm our zero-tracking commitment. 🕵️‍♂️

## What about other browsers? 🤷‍♂️

- There are many good browsers and you are free to keep several on device. We just want to point out other browsers are not as "private" as they claim to be. 🧐
- Most other browsers constantly record your scrolls, clicks, and interactions. 📝
- We have tested hundreds of browsers and regularly test new ones 😎.
- Most sell your data to advertisers. They promise "good handling" of the data, but their terms of service can change anytime. 💼
- A few options claim to disconnect data collection (e.g., ungoogled-chromium, Waterfox, Cromite), but the underlying data _recording_ still occurs within the browser engine itself. 🏗️
- Browser engines (like Chromium, Gecko) have built-in mechanisms that log your actions locally, often storing them in temporary files. Even if this data isn't always uploaded, the act of recording impacts performance and battery life. 🔋
- Removing these deeply integrated recording mechanisms requires significant engineering effort across millions of lines of code. HuBrowser is the only browser that has undertaken this complex task to eliminate them completely, ensuring true privacy at the core. 🧩

- Learn more in this 30-second video: [How Browsers Track You](https://www.youtube.com/shorts/Kgjhg59UcaM) 🎥

<img
src='./browser-compare-meme.webp'
alt='Diagram comparing HuBrowser lack of tracking to other browsers'
loading='lazy'
/>
<img
src='./browser-compare-meme2.webp'
alt='Diagram showing HuBrowser privacy advantage'
loading='lazy'
width='600'
/>

### Brave Browser is not private 🦁🚫

- Brave Browser is a well-designed fast browser with a great ad-blocker. However, it is not a "private" browser. Here are some of its data collection network requests 👉

* d17ndjuagurpsr.cloudfront.net on TCP port 443
* star-randsrv.bsg.brave.com on TCP port 443
* updates.bravesoftware.com on TCP port 443
* go-updater-1830831421.us-west-2.elb.amazonaws.com on TCP port 443
* dualstack.o.sni.global.fastly.net on TCP port 443
* usage-ping.brave.com on TCP port 443
* go-updater.brave.com on TCP port 443
* d1vbftvkf37ah3.cloudfront.net on TCP port 443
* dualstack.k.sni.global.fastly.net on TCP port 443
* brave-production-proxy-238320562.us-west-2.elb.amazonaws.com on TCP port 443
* c365508cba5e4c13b0de402838df76aa.pacloudflare.com on TCP port 443
* safe-browsing-quorum.wdp-public.brave.com on TCP port 443
* brave-core-ext.s3.brave.com on UDP port 443
* d1bvmdanhrl7qk.cloudfront.net on TCP port 443
* d1gtt36mgrexoi.cloudfront.net on TCP port 443
* redirector.brave.com on UDP port 443
* collector.bsg.brave.com on TCP port 443

### DuckDuckGo Browser is not private 🦆🚫

- DuckDuckGo Browser is a new browser that advertises mainly on privacy. However, it is not a "private" browser. Here are some of its data collection network requests 👉

* improving.duckduckgo.com on TCP port 443
* duckduckgo.com on TCP port 443
* staticcdn.duckduckgo.com on TCP port 443

### Vivaldi Browser is not private 🎶🚫

- Vivaldi Browser is a popular browser with a long history. However, it is not a "private" browser. Here are some of its data collection network requests 👉

* clients.l.google.com on TCP port 80
* vivaldi.map.fastly.net on TCP port 443
* mimir2.vivaldi.com on TCP port 443
* update.vivaldi.com on TCP port 443
* weather.vivaldi.com on TCP port 443
* downloads.vivaldi.com on TCP port 443
* weather.vivaldi.com on UDP port 443
* vivaldi.com on TCP port 443
* update.googleapis.com on TCP port 443
* vivaldi.com on UDP port 443
* player.vimeo.com.cdn.cloudflare.net on TCP port 443

### Firefox Browser is not private 🦊🚫

- Firefox Browser is a popular browser with a long history. However, it is not a "private" browser. Here are some of its data collection network requests 👉

* prod.classify-client.prod.webservices.mozgcp.net on TCP port 443
* prod.remote-settings.prod.webservices.mozgcp.net on TCP port 443
* mc.prod.ads.prod.webservices.mozgcp.net on TCP port 443
* prod.detectportal.prod.cloudops.mozgcp.net on TCP port 80
* push.services.mozilla.com on TCP port 443
* prod.balrog.prod.cloudops.mozgcp.net on TCP port 443
* telemetry-incoming.r53-2.services.mozilla.com on TCP port 443
* safebrowsing.googleapis.com on TCP port 443
* firefox.settings.services.mozilla.com on TCP port 443
* ads.mozilla.org on TCP port 443
* aus5.mozilla.org on TCP port 443
* services.addons.mozilla.org on TCP port 443
* location.services.mozilla.com on TCP port 443
* a1887.dscq.akamai.net on TCP port 80
* push.services.mozilla.com on UDP port 443
* detectportal.firefox.com on TCP port 80
* incoming.telemetry.mozilla.org on TCP port 443
* r10.o.lencr.org on TCP port 80
* prod.content-signature-chains.prod.webservices.mozgcp.net on TCP port 443
* e3913.cd.akamaiedge.net on TCP port 80
* aus5.mozilla.org on UDP port 443
* content-signature-2.cdn.mozilla.net on TCP port 443
* a19.dscg10.akamai.net on TCP port 80
* edgedl.me.gvt1.com on TCP port 443
* attachments.prod.remote-settings.prod.webservices.mozgcp.net on TCP port 443
* addons.mozilla.org on TCP port 443
* pki-goog.l.google.com on TCP port 80
* edgedl.me.gvt1.com on UDP port 443
* ocsp.digicert.com on TCP port 80

---

**A Note on Crash Reporting:** Currently, HuBrowser does not collect crash reports. This means we don't even know if the app crashes for you 😊. While unconventional (standard practice is to log operations for debugging), it aligns with our zero-tracking policy and offers a slight performance boost. We may reintroduce opt-in crash reporting in the future with clear communication. If you experience a crash, please let us know! 🛠️

**Your privacy is our priority. Experience the truly private web with HuBrowser. 🕶️🌐**
