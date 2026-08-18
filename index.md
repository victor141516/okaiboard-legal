---
layout: default
title: Okaiboard Privacy Policy
---

# Okaiboard Privacy Policy

**Effective date:** 18 August 2026  
**Application ID:** `industries.viti.okaiboard`

### 1. Who we are and scope

This Privacy Policy explains how the independent developer of **okaiboard** ("Okaiboard", "we", "us" or "our") handles information when you use the Okaiboard Android application and voice keyboard (the "App").

Okaiboard converts speech to text and can optionally refine that text. Processing can take place entirely on your device or through a remote provider that you select. The App does not operate an Okaiboard server for processing your recordings or text.

For privacy questions or requests, contact **yomellamovictor@gmail.com**.

### 2. Information handled by the App

Depending on the features and providers you choose, the App may handle:

- **Microphone audio.** Audio is captured only after you start a recording and stops when you stop it or the recording limit is reached.
- **Transcripts and refined text.** This includes the transcription, the instructions used to refine it, intermediate or final provider responses, and text inserted into another application.
- **Optional Dictation History.** If you explicitly enable History, the App stores voice recordings, transcripts, refinement results, limited error information, and non-secret configuration snapshots on your device. History is disabled by default.
- **Provider credentials and account information.** If you sign in with OpenAI, the App stores access and refresh tokens, token expiry, an OpenAI account identifier and, when supplied by OpenAI, your email address and plan name. If you configure an OpenAI-compatible API, the App stores the API key you enter.
- **Settings and content you create.** This includes selected providers, service URLs, model and reasoning settings where applicable, language and feature preferences, and the titles and text of your custom refinement instructions.
- **Purchase information.** Google Play Billing provides the App with product and purchase status needed to activate and restore full access. The App does not receive or store your payment-card details.
- **Promotional access status.** If you enter an Access Code, the App normalizes and hashes it locally and compares the result with an embedded allowlist. After a valid match, only the matched hash is stored; the plaintext code is not retained.
- **Device capability information.** Total RAM, SoC model and Android version may be examined locally to select a compatible on-device refinement model and runtime. Okaiboard does not send this information to an Okaiboard server.
- **Basic network information received by third parties.** When the App contacts a remote provider or downloads a model, that service will ordinarily receive technical data such as your IP address, request time and network/device headers.

The App is not designed to log your keystrokes or collect unrelated text from other applications. It uses Android's input connection to insert generated text and to perform keyboard actions you request, such as space or backspace.

### 3. How processing works

#### On-device transcription and refinement

When you select an on-device provider, recordings and text are processed locally. Parakeet transcription audio is not uploaded to a transcription service. Likewise, text handled by an on-device refinement model is not uploaded to a refinement service. Model files are downloaded to the App's private storage and remain there until you delete them or uninstall the App.

#### OpenAI subscription

If you sign in to your OpenAI account and select OpenAI subscription as a provider:

- audio may be sent to OpenAI for transcription; and/or
- transcripts, refinement instructions and related prompt content may be sent to OpenAI for refinement.

Authentication occurs through OpenAI, and OpenAI processes the data it receives under its own terms and [privacy policy](https://openai.com/policies/privacy-policy/). Do not use this option unless you agree to those terms and are authorized to send the relevant content to OpenAI.

#### OpenAI-compatible APIs

If you select an OpenAI-compatible API, the App sends the required audio or text, instructions and request settings directly to the service and base URL you configure. Presets may include OpenAI, Groq, Together AI and OpenRouter, but you may also configure another service. The selected operator's terms and privacy policy govern its processing.

Okaiboard permits custom **HTTP** as well as HTTPS endpoints. HTTP traffic is not encrypted in transit and may be read or modified by other parties on the network. Use HTTP only for a service you trust on a network you control. HTTPS is strongly recommended for any internet-facing endpoint.

#### Model downloads

On-device model files are downloaded from model hosting infrastructure, currently including Hugging Face. The host receives the network information normally associated with a download. See the [Hugging Face Privacy Policy](https://huggingface.co/privacy).

### 4. Why we use information

We handle information only as needed to:

- provide recording, transcription, refinement and keyboard insertion requested by you;
- authenticate with a provider and maintain the provider configuration you choose;
- save optional History and other local preferences;
- select, download, verify and run compatible on-device models;
- process, verify and restore purchases through Google Play; and
- maintain security, diagnose errors shown to you and comply with legal obligations.

Where data-protection law requires a legal basis, processing is generally necessary to perform the service you request or take steps at your request. Optional processing, such as microphone access, remote-provider use and History, depends on your choices and permissions. We may also rely on legitimate interests in securing and operating the App and on legal obligations where applicable.

### 5. Storage, security and retention

- Audio is initially held in memory for the active dictation. It is discarded after processing unless History is enabled.
- When History is enabled, recordings and metadata are encrypted locally using AES-GCM with keys protected by Android Keystore. The default retention period is 30 days. You may choose 7 days, 30 days, 90 days or indefinite retention, and you can delete all History at any time.
- OpenAI tokens and OpenAI-compatible API keys are encrypted locally using keys protected by Android Keystore. They remain until you sign out, replace or clear the relevant configuration, clear the App's data, or uninstall the App.
- App settings and custom refinement instructions remain in the App's private storage until changed, cleared with the App's data, or removed by uninstalling the App.
- Downloaded models remain until you delete them in the App, clear the App's data, or uninstall the App.
- A local premium-entitlement flag is retained and periodically checked against Google Play.
- A matched promotional Access Code hash remains in private App storage while that hash is accepted by the installed version of the App.

Android backup is disabled for the App. We use reasonable technical safeguards, but no device, software or transmission method is completely secure. Retention by a remote provider is controlled by that provider, not by Okaiboard; consult the provider's policy and account controls.

### 6. Disclosure to third parties

We do not sell personal information, serve ads, or use advertising, analytics or cross-app tracking SDKs in the App. Information may be disclosed only as follows:

- **Your selected AI provider**, to complete transcription or refinement requests you initiate. Relevant policies include [OpenAI](https://openai.com/policies/privacy-policy/), [Groq](https://groq.com/privacy-policy), [Together AI](https://www.together.ai/privacy) and [OpenRouter](https://openrouter.ai/privacy). A custom provider is governed by the operator you choose.
- **Google Play**, for App distribution, purchase processing, purchase verification and restoration. Google handles payment details under the [Google Privacy Policy](https://policies.google.com/privacy).
- **Model hosting providers**, such as Hugging Face, when you download an on-device model.
- **Authorities or other parties when legally required**, or when reasonably necessary to protect rights, safety, security or prevent fraud and abuse.

These third parties may process data in countries other than your own and apply their own retention, security and international-transfer practices.

### 7. Your choices and rights

You control whether to grant microphone permission, enable History, sign in to OpenAI, configure an API, use remote processing or download local models. You may:

- revoke microphone permission in Android settings;
- switch to on-device processing;
- sign out of OpenAI or clear a stored API key;
- delete downloaded models;
- change History retention, delete all History or disable it; and
- erase all locally stored App data by using Android's **Clear storage** control or uninstalling the App.

Depending on where you live, you may have rights to access, correct, delete, restrict or object to processing of personal data, request portability, withdraw consent, and lodge a complaint with your local data-protection authority. Because Okaiboard does not operate a server and most information stays only on your device or goes directly to a provider you choose, we may not possess the information needed to identify or fulfil a request. Requests concerning a remote provider's records should be sent directly to that provider.

To exercise rights concerning information held by us, email **yomellamovictor@gmail.com**. We may need to verify your request.

### 8. Children's privacy

The App is not directed to children and is not intended for anyone who is below the minimum age required to consent to the processing of personal data or use the selected third-party services in their country. We do not knowingly collect children's personal information through an Okaiboard server. If you believe a child has provided personal information in connection with the App, contact us and the relevant remote provider.

### 9. Changes to this Policy

We may update this Policy when the App, providers or legal requirements change. We will update the effective date and, when appropriate, provide notice in the App or its store listing. Your continued use after an update is subject to the revised Policy.

### 10. Contact

For privacy questions, requests or complaints:

**Okaiboard developer**  
Email: **yomellamovictor@gmail.com**
