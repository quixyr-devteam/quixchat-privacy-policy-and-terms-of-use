# QUIX CHAT PRIVACY POLICY AND QUIX CHAT TERMS OF USE
<br><br>
# Quix Chat Privacy Policy
<sub>Version PP-2026-12-12_v02 r1</sub>

<br>
Effective date: December 12, 2026

Last updated: December 12, 2026


This Privacy Policy explains how Quix Chat processes personal data when you use the Quix Chat mobile application, related websites, support channels, and backend services (together, the "Services").

**Where you live matters.** Section 18B adds information and rights for people in the European Economic Area (EEA), the United Kingdom and Switzerland, and Section 18C for people in Brazil. Para usuários no Brasil, uma versão em português está disponível em <https://quixyr-devteam.github.io/quixchat-privacy-policy-and-terms-of-use-pt-br/>.

Quix Chat is a privacy-first messaging product built around email-based sign-in, device trust, encrypted direct messaging, encrypted attachments, voice messages, short video messages (including view-once photos and videos), PDF documents in one-to-one chats, link previews, on-device message translation, optional voice and video calling, groups, subgroups, broadcast-style Station channels, ephemeral Global Chat rooms (in older versions of the app; see Section 4.3), group polls, an age check that uses the age range from your Apple or Google account, and backend-controlled advertising surfaces outside core message threads.

If you have questions about this Privacy Policy, contact:

- Legal entity / controller: Quixyr LLC
- Trade name: Quix Chat / QuixChat
- Email: support@quixyr.com
- Privacy and data protection: privacy@quixyr.com
- Address: 244 Fifth Avenue, Suite G226, New York, NY 10001, USA
- EEA, United Kingdom and Switzerland: see also Section 18B

## 1. Scope

This Privacy Policy applies to:

- account registration and sign-in using email-based one-time-password (OTP) authentication;
- direct chats (including short video messages and view-once photos and videos), groups, subgroups, broadcast-style Station channels (including video posts in groups, subgroups and Station channels), ephemeral Global Chat rooms, group polls, forms, booklets (menus and orders of service) and ordering from menus, message translation, voice messages, voice calls, and video calls;
- contact discovery and pairing, including link-based contact and group joining, multi-slot contact re-pairing, and device-trust features;
- support requests, privacy requests, and account deletion or transfer workflows;
- optional advertising placements, if enabled;
- the age check described in Section 15;
- related operational, security, and compliance processing.

Quix Chat previously supported phone-number-based OTP sign-in and account recovery. That functionality has been fully retired and is no longer present in the app; all accounts now register, sign in, and recover access using email.

This Privacy Policy does not govern third-party services you choose to use separately from Quix Chat, such as your mobile carrier, the Apple App Store, Google Play, device backup providers, external payment providers, or third-party websites opened from links inside the app. Those services have their own terms and privacy notices.

## 2. Product Privacy Model

Quix Chat is designed to reduce unnecessary data exposure:

- direct message content, and content stored in the optional private storage feature, is encrypted on the client using keys the backend does not hold, before storage on the server;
- attachments, voice messages, and video messages sent in direct chats are encrypted locally before upload;
- group chats, subgroups, and Station channels (including their video posts and attachments) are also encrypted before storage, but use a conversation-derived key rather than a key private to the two participants; this content is not end-to-end encrypted in the same sense as direct messages, and Quix Chat discloses this distinction in the app itself;
- Global Chat rooms are ephemeral and are not stored on our servers at all; messages are relayed in real time and are not persisted server-side beyond the session;
- device trust and recovery-key flows are used to control access to encrypted conversation data;
- ads are configured to stay outside core message threads, including group and Station message threads;
- runtime flags allow us to disable sensitive features or ad placements from the backend without forcing an app update;
- accounts are registered and authenticated using email; internal identifiers such as UUIDs are used for service operations wherever possible instead of using contact or authentication details as general-purpose identifiers;
- our main database and file storage are hosted in the European Union, in Frankfurt, Germany;
- the age range the app receives from Apple or Google stays on your phone and is not sent to our servers (Section 15).

## 3. Information We Collect

### 3.1 Information you provide directly

We may collect:

- your email address for authentication, account recovery, and security purposes;
- profile information such as display name, avatar, about text, language choice, and notification preferences;
- contact labels you assign inside the app;
- content you choose to send through the Services, including messages, reactions, replies, group and Station participation, group polls, attachments, and voice-message content, which may be stored in encrypted form where applicable;
- encrypted attachments and encrypted voice-message files you choose to upload;
- PDF documents you choose to send in one-to-one chats, including the file's name and size, which are encrypted on your device before upload (see Section 4.1);
- booklets you publish as a group manager (titles, text, prices and photos) and orders you place from a group's menu (items, options, quantities, prices and your note) — see Section 4.6;
- nicknames and messages you send in Global Chat rooms, which are not stored on our servers (see Section 4.3);
- support or legal/privacy request content you send to us;
- recovery-key and device-transfer inputs you voluntarily use;
- link-based contact or group join codes you generate or redeem.

We use third-party service providers to deliver one-time passwords (OTP) and related verification services by email. Your email address may be shared with these providers solely for authentication, verification, and security purposes.

Quix Chat previously supported phone-number-based sign-in and account recovery. That path has been fully retired: phone numbers are no longer collected, are no longer used to authenticate or recover any account, and are no longer shared with SMS/OTP providers.

### 3.2 Information generated through use of the Services

We may collect:

- account identifiers, conversation identifiers, group identifiers, device identifiers, and session identifiers;
- metadata about conversations and activity, including timestamps, message status, delivery events, unread counts, and call/session state;
- registered-device records, trust state, and device labels;
- notification events, push-token registration state, push-platform details, and badge-count state;
- voice/video call metadata needed to establish and manage calling sessions;
- contact re-pairing history and link-based join/invite metadata, such as code expiry and usage limits;
- security logs, fraud-prevention logs, abuse-prevention logs, operational telemetry, and error diagnostics;
- your IP address, which every connection to our servers carries, and the version and platform of the app you use.
- access records: the date and time of each sign-in and of each session renewal, the IP address used, and your account identifier (Section 12, "Access records").
- in Brazil, on Android: a record of each answer you give to the app's question about personalized ads, with its date and time, the version and language of the question, and the app version (Section 6).

### 3.3 Information from your device

Depending on your permissions and feature use, Quix Chat may access:

- microphone access for voice messages, video messages, voice calls, and video calls;
- camera access for video messages, video calls, and scanning a contact's or group's QR code;
- photo library or file-picker access for attachments and avatars. When you attach a PDF, you pick a single file through your device's built-in file picker; Quix Chat receives only the file you select and does not browse or access your other files or device storage;
- contact access if you choose to sync or use contact-based features;
- notification permissions;
- approximate location derived from your IP address, as described below.

Quix Chat asks for device permissions through the operating system. If you deny a permission, related features may not work. Quix Chat does not ask for, or use, your phone's precise location (GPS).

**Approximate location from your IP address.**

- When the app loads its settings from our servers (when it starts, and from time to time), our server asks IPinfo (ipinfo.io) for the approximate location of the IP address the request came from: country, region and city. If that service cannot be reached, we use the region set on your phone instead. We use this to show announcements and notices meant for your region, to apply the privacy and advertising rules of the place you are in (for example, which privacy choices the app offers you, and whether ads in Brazil may be personalized), and to help us investigate abuse. Our server sends the country and region back to the app, which keeps them on your phone with its other settings; the city is used only on our server, to target announcements. Our server logs record the country and region together with your account ID and app version, but not the city; server logs are kept for about 7 days.
- App versions released before December 2026 also ask ipwho.is for the country and region of your IP address, to decide which privacy choices apply to you. The result is kept on the phone. Updating the app stops this: newer versions use the country and region our server sends instead.

### 3.4 Information from others

We may receive information about you from:

- users who add or label you as a contact;
- users who invite you to conversations, groups, Stations, or calls;
- other users who report abuse, spam, or policy violations;
- app stores, device platforms, and infrastructure providers that return diagnostic or operational information;
- Apple or Google, which can tell the app the age range of the account signed in to the App Store or Google Play on your phone (Section 15);
- IP-location services, which tell us the approximate location of an IP address (Section 3.3).

## 4. Encryption and Server Storage

Quix Chat uses different encryption models for different features, described below. Where we say a feature is "end-to-end encrypted," we mean the backend never has access to a key capable of decrypting that content. Where content is described as "encrypted at rest" without the end-to-end description, our backend infrastructure retains the technical ability to derive the relevant key, even though we do not do so as a matter of routine operations.

### 4.1 Direct Messages and Private Storage

Direct message content, encrypted attachments, encrypted voice-message files, and encrypted video messages sent in one-to-one chats are encrypted on the client before they are stored on the backend, using a key derived from information exchanged only between the two participating devices. The backend stores ciphertext, not plain-text copies of this content, and does not hold a key capable of decrypting it.

**Video messages.** You can send short video messages (up to 31 seconds) in one-to-one chats. Videos are prepared on your device at up to 720p and encrypted there with the same chat key as your other direct messages before they are uploaded; we store only the encrypted file and the metadata needed to deliver it, such as its length, file size, timestamps, and whether it was sent as view-once. A video message becomes unavailable 7 days after it is sent, and the encrypted file is then deleted from our servers by an automated cleanup job.

**View once.** You can send a photo or video as "view once." The recipient can open it one time. When the recipient opens it, the encrypted file is deleted from our servers and cannot be replayed in the app. A view-once item that is not opened expires after 3 hours and is then deleted from our servers by an automated cleanup job. View once limits how long content is available in the app, but it cannot prevent every form of capture. On supported Android devices, screenshots are blocked while a view-once item is open. On iOS, the app hides the content while screen recording is detected and shows a warning when a screenshot is taken, but iOS does not allow screenshots to be blocked. No setting can stop someone from photographing the screen with another device. A copy of what you send may also remain on your own device.

**PDF documents. **You can send PDF documents of up to 5 MB in one-to-one chats. A PDF is encrypted on your device with the same chat key as your other direct messages before it is uploaded. The file's name and size are sent inside the encrypted message, and the encrypted file is stored under a randomly generated name, so our servers cannot read the document, its title, or its contents. We store only the encrypted file and the metadata needed to deliver it, such as its stored size and timestamps. When the recipient opens a PDF, it is decrypted on their device and shown in the device's built-in PDF viewer; Quix Chat does not read, scan, or render the document's contents itself. PDF documents follow the same automated retention schedule as image attachments (see Section 12). PDFs can contain links or content from unknown sources — only open documents from people you trust.

Quix Chat also offers an optional private storage feature for certain content you choose to keep, protected using per-device key wrapping and, if you enable it, an additional PIN-based safeguard. As with direct messages, the backend does not hold a key capable of decrypting this content.

### 4.2 Groups, Subgroups, and Station Channels

Group chats, subgroups, and Station channels (including video posts and any attachments sent within them) are also encrypted before storage. However, unlike direct messages, the encryption key for this content is derived deterministically from the conversation itself, rather than from a secret known only to participating devices. This means our backend retains the technical ability to derive the key for this content, even though we do not do so as a matter of routine operations, and this content should not be understood to carry the same end-to-end confidentiality guarantee as direct messages. Quix Chat discloses this distinction inside the app itself wherever these features are used.

**Video posts.** Members who may post in a group or subgroup, and a Station's team, can post short videos (up to 21 seconds, prepared on the sender's device at up to 720p). Daily limits apply and are shown in the app before a video is picked. We store the encrypted video, a small encrypted preview image, and the metadata needed to deliver them, such as length, file size and timestamps. A video post becomes unavailable 7 days after it is sent, and the encrypted files are then deleted from our servers by an automated cleanup job. Members' devices download a video only when someone taps to play it, and keep a copy on the device so that watching it again does not download it again; that copy is removed when the video expires or when you sign out.

### 4.3 Global Chat Rooms

**Global Chat is being retired.** It is not available in the current version of the app. People who still use an older version may be able to use it until they update; for them, the rest of this section and Sections 7.6 and 7.7 still apply.

Global Chat rooms are public or semi-public, channel-style spaces. Messages and nicknames sent in Global Chat rooms are relayed in real time and are not encrypted and are not stored on our servers; we do not retain a server-side copy of Global Chat message content. A local copy may remain on your own device for a limited period after a conversation thread ends, for your convenience. Because Global Chat content is not persisted server-side, some safety and moderation tools available elsewhere in the Services work differently for Global Chat; see Section 7.7.

### 4.4 Group Polls and Station Polls

Poll questions and answer options created in group chats are stored in readable, non-encrypted form on our backend, consistent with our general approach to server-readable, user-generated metadata described in Section 7.2, and are subject to the same proactive content filtering described there. Individual votes are also stored on our backend and are not encrypted.

### 4.5 Forms in groups and rooms

Group owners and admins, and in rooms the group owner and the room controller ("managers"), can publish a form for members to fill in.

**What we collect.** When you submit a form we store the answers you entered, the display name you use in that group at the moment you submit, and the time you submitted. A form may ask for any information its manager chooses, including contact details. We do not decide what a form asks.

**Not end-to-end encrypted.** Unlike your messages, form answers are **not **end-to-end encrypted. They are stored on our servers in a form we can technically access, so that the managers can read them, view them as a table and export them. Access is restricted on our servers to you (your own answers) and to the managers of that group or room. Other members cannot see your answers.

**Who receives your answers.** The managers of the group or room that published the form. A manager can export answers to a PDF or spreadsheet file on their own device. Once exported, that file is outside Quix Chat and outside our control; the manager is responsible for how it is used and kept.

**How long we keep them.** Every form has a closing date, at most 60 days after it is published. The form and all answers to it are permanently deleted from our servers 60 days after the form closes. They are deleted earlier if a manager deletes the form, if the group or room is deleted, or — for your own answers — if you delete your account.

**Confirmations.** A manager can mark your response as confirmed and attach a short note. We store the time and the note with your response, show them to you on the form, and send you a push notification that says only that your form was confirmed (never the form's title, the note or your answers).

**Your choices.** Filling in a form is optional. After you submit, your answers are locked; a manager can reopen your response once so you can correct it. If you send a correction, the managers see both your first submission and the corrected one, each with the display name you used at that time. To have your answers removed before the automatic deletion, ask a manager of the group to delete the form, or contact us.

**Why we process this.** To provide the forms feature you chose to use (performance of our service) and, for the manager, to collect the information they requested from their group.

### 4.6 Booklets — Menu, Ordering and Order of Service

The owner and admins of a group ("managers") can publish a booklet — a menu or an order of service — in its own room of the group. A menu can also take orders from the group's members.

**Booklets.** A booklet's title, text, prices and photos are stored on our servers in readable form (not end-to-end encrypted), so that every member who opens its room can see it and so that its text can be checked as described in Section 7.2. We also store which manager created or last changed it, and when. A booklet is kept for as long as its room exists and is deleted when its room or the group is deleted. Photos a manager removes from a booklet are deleted from our servers by an automated job, normally within about a week.

**What we collect when you order.** The dishes, options, quantities and prices you chose and any tax on them, your note, the total, the display name you use in that group at that moment, and each step of the order with its time and whether you or a manager took it — placed, confirmed, sent back (with the manager's note and proposed change), accepted, changed, ready, completed or cancelled.

**Not end-to-end encrypted.** Orders are stored on our servers in a form we can technically access, so that managers can handle them and see reports. Access is restricted on our servers to you (your own orders) and to the managers of that group. Other members cannot see your orders. Someone who becomes a manager later can see the orders that are still kept.

**Who receives your order.** The managers of the group. A manager can view reports of a menu's orders and download them as a spreadsheet on their own device, including your display name, the items and your note. Once downloaded, that file is outside Quix Chat and outside our control; the manager is responsible for how it is used and kept.

**No payments in the app.** Quix Chat does not take payment for orders and does not collect payment card or bank details for them. You pay the business directly, outside the app, on the business's terms. When a manager marks your order as completed, they record how it was paid — for example cash, card at the cashier, bank transfer or another method the business lists — and, if the payment was split, the amount paid each way; we store that record with your order and show it to you and to the group's managers.

**Notifications.** Managers receive a push notification when an order is placed, changed or cancelled, and you receive one when a manager confirms, sends back, marks ready or cancels your order. These notifications name the group or room and say only that something happened to an order (for example "New order" or "Your order is ready") — never the items, your note or the price.

**How long we keep them.** Orders are permanently deleted from our servers 30 days after they are placed, by an automated job that runs daily. They are deleted earlier if the menu, its room or the group is deleted, or — for your own orders — if you delete your account.

**On your device.** So that booklets and orders open quickly, the app keeps a copy of the booklets you open, their photos and your recent order updates on your device; for managers, this includes the recent orders shown in the menu's room. Copies of orders are replaced whenever the chat is opened again; orders older than 30 days are never shown from them, and a copy that has not been refreshed for 30 days is deleted from the device. A booklet a manager is still writing stays only on that manager's device until it is published.

**Your choices.** Ordering is optional. You can cancel your order until a manager confirms it, and you decide whether to accept an order a manager sends back. To have an order removed before the automatic deletion, contact us.

**Why we process this.** To provide booklets and ordering, which the group's managers and members choose to use (performance of our service), and, for the managers, to receive and handle the orders placed with them.

### 4.7 Calls

Voice and video calls are transmitted using secure real-time communication protocols; see Section 5 for details on call-related processing.

### 4.8 Limits That Apply Regardless of Encryption Model

- metadata such as timestamps, sender/recipient/account identifiers, delivery state, call state, and group or channel structure is still processed on the backend;
- if you communicate with another user, that user can still copy, screenshot, forward, record, or disclose what you send;
- if you report content, lawfully disclose content, or share information with third parties, encryption does not prevent that onward disclosure. When you choose to attach a direct-chat video to a report, your device decrypts that video and sends a readable copy to our moderation team, as described in Section 7.3.

### 4.9 Link Previews

When you type or paste a web link into a message, Quix Chat may show a preview of that page — typically its title, a short description, a small image, and the site's address.

- **The preview is created on your device, not on our servers.** While you are writing the message, your device contacts the linked website directly to read this information, in the same way a web browser would. The website therefore receives the standard information any web request carries, such as your IP address and the time of the request. Quix Chat does not send the link to our servers to generate the preview. 
- **The preview travels inside your message.** It is protected in the same way as the rest of that message: end-to-end encrypted in one-to-one chats (Section 4.1), and encrypted under the group model in groups, subgroups, and Station channels (Section 4.2).
- **Recipients do not contact the website.** People who receive your message see the preview you sent; their devices do not contact the linked website unless they choose to open the link.
- **You stay in control.** You can remove the preview before sending, and the message is then sent without it. Previews are only generated for links you type or paste yourself.
- **Previews may be inaccurate or out of date.** A preview shows what the website published at the time the message was sent. The website may change afterward, and a page can describe itself inaccurately. The address shown on a preview is taken from the link itself. Quix Chat does not review, verify, or endorse linked websites. Opening a link takes you to the website as it is now, which is governed by that website's own terms and privacy practices.

### 4.10 Message Translation

You can translate messages, comments, announcements and order notes you receive, and translate your own text before you send it. Translation only happens when you ask for it — Quix Chat never translates anything automatically.

- **Translation happens on your device.** Quix Chat uses Google ML Kit's on-device translation. The text you translate is processed on your phone; it is not sent to our servers or to Google for translation. End-to-end encryption of direct messages is therefore not affected.
- **Language packs come from Google.** The first time you translate to or from a language, your device downloads that language's translation pack (about 30 MB) directly from Google, after you agree to it in the app. Google receives the information any download carries, such as your IP address, and which language pack is requested — never the text you translate. Like other ML Kit features, the ML Kit software on your device may also send Google technical information about how it is working, such as the device model, app version, and performance and error data; this does not include your messages. Downloaded language packs stay on your device until you remove them in the language list or uninstall the app.
- **What stays on your device.** The app remembers, on this device only, the languages you chose recently. When you send a message you translated, the app also keeps the text you originally typed, so that you can see it again under your own message; this copy never leaves your device and is deleted after 60 days or when you sign out. Translations of messages you receive are held only in the app's memory; they are not stored on our servers and are cleared when you sign out or close the app.
- **What others see.** Translating something you received changes only what you see; the sender is not told. If you translate your own text before sending, the translated text is what you send, and you can undo the translation before sending it.
- **Translations can be wrong.** Machine translation can be inaccurate or miss context, especially for names, slang, prices, dates, or allergy and dietary information. Check anything important with the person who wrote it.
- **We may switch it off.** We can turn translation off at any time, for example if a problem is found; translated text on your screen then returns to the original.
- **Why we process this.** To provide the translation feature you choose to use (performance of our service). The translation itself takes place on your device.

## 5. Calls

Quix Chat supports voice and video calling. To make calls work, we process call-related metadata such as:

- caller/callee or session participant identifiers;
- call type (voice or video);
- conversation or room identifiers;
- acceptance, decline, missed-call, join, leave, and end events;
- technical session credentials and connection state.

Media transport for calling is handled by our real-time communications provider, Agora (Section 10A). Agora's network may carry a call through servers in other countries, especially when the people on the call are far apart. Call content is not used by Quix Chat for advertising.

## 6. Ads and Monetization

**Ads are switched off at the moment.** At the date of this policy, Quix Chat shows no ads to anyone. The app still asks for your choices now, so that they are in place before any ads are shown: each time it starts, it asks Google's consent tool whether a consent message is needed where you are and shows it if so, and on iPhone it asks once for Apple's permission to track (App Tracking Transparency), which you can change at any time in your iPhone's Settings. If we switch ads on, the rest of this section applies.

Quix Chat may use advertising, but only in selected placements configured from the backend. As currently designed, Quix Chat does not place ads inside the message stream of conversation in direct and group chat.

Potential placements include:

- first-card native ads in certain list surfaces, such as chats, contacts, and groups lists;
- selected scrolled list positions within those lists;
- native ad placements within a group or Station conversation's side panels (such as a member list or rooms list), separate from the message thread itself;
- interstitial ads tied to certain optional account actions;
- rewarded ads tied to optional flows, such as unlocking certain message, contact, or device-management actions;
- small banner placements on certain voice/video-call screens.

Quix Chat does not place ads inside the body of any message thread of direct chat and group chat.

Advertising is governed by:

- backend feature flags and placement controls;
- platform unit IDs;
- consent state and regional privacy choices where required by law.

If advertising is disabled globally in the backend, no individual placement should load even if a placement-specific switch remains enabled.

Depending on your region, device platform, and consent choices, Quix Chat may request or honor advertising preferences, including whether ads may be personalized.

**Your choices about ads.** Where the law requires your consent for ads, we ask for it before those ads are shown, and you can change your choice at any time:

- **EEA, United Kingdom and Switzerland:** the app asks through Google's consent form. You can change your choice in the app's settings.
- **Brazil:** ads are personalized only if you agree.
  - On iPhone, your answer to Apple's permission to track (App Tracking Transparency) is that choice. You can change it at any time in your iPhone's Settings (Privacy & Security, Tracking).
  - On Android, the app asks you itself. You can change your answer at any time in the app (Settings, Your Data & Privacy, Personalized ads). The app sends each answer to our servers, linked to your account, with its date and time, the version and language of the question, and the app version, so that we can show what you chose and when (Section 12 says how long we keep it).

  If you do not agree, or have not answered yet, you still see ads, but they are not personalized: Google chooses them from the context, such as the app and your approximate location, and not from your interests or your activity elsewhere. These non-personalized ads rest on our legitimate interest in funding a free service with ads (Sections 9 and 18C). Even for them, Google uses your IP address and identifiers on your phone, such as the advertising identifier where your phone makes it available, to limit how often you see the same ad, to count ads and to prevent fraud and abuse.

On Android you can also reset or delete your phone's advertising ID at any time in its settings.

**No ads for minors.** If Apple or Google tells the app that you are under 18, the app shows you no ads at all (Section 15).

We do not use the content of your messages, calls, voice messages, or attachments in direct chats or group chats to personalize advertising.

## 7. Safety, Moderation, and Prohibited Content

Quix Chat includes user-generated content, private messaging, groups, Stations, Global Chat rooms, avatars, profile fields, and related metadata. We use safety and moderation controls to reduce abuse, support legal compliance, and protect users.

### 7.1 Prohibited content and conduct

You may not use Quix Chat to create, share, organize, request, promote, or facilitate content or conduct that is illegal or prohibited under our Terms, including:

- child sexual abuse material, child exploitation, or grooming-related activity;
- trafficking, exploitation, coercion, or abuse;
- illegal sexual content or non-consensual intimate imagery;
- violent threats or violent extremist content;
- illegal sales, including drugs, weapons, or other unlawful goods or services;
- impersonation, scam activity, fraud, spam, or coordinated abuse.

Violations may result in immediate content restriction, group removal, account suspension, account termination, or other enforcement action.

### 7.2 Server-readable metadata filtering

Quix Chat applies proactive filtering to server-readable user-generated surfaces. Depending on product state and feature rollout, this may include:

- account or member display names;
- group names;
- room or subgroup names;
- group descriptions;
- Station names and descriptions;
- group poll questions and answer options;
- booklet titles and text, and notes added to orders;
- other server-readable metadata fields that we determine require safety review.

When filtering rules are triggered, Quix Chat may block the attempted save, log the event for abuse-prevention or moderation purposes, and require the user to choose different content before continuing.

### 7.3 Encrypted direct-message distinction

Quix Chat is designed so that supported direct-message bodies, encrypted attachments, and encrypted voice messages are encrypted on the client before backend storage. Because those encrypted direct-message bodies are not server-readable by design, Quix Chat does not rely on the same proactive server-side text filtering model for that content as it does for server-readable metadata.

Instead, private direct-message safety is supported through:

- consent-based contact and pairing flows;
- user blocking controls;
- reporting flows that allow users to submit screenshots or other evidence, including a copy of a video message the reported contact sent them;
- moderation review and account or group enforcement when reports are validated;
- backend logging and enforcement for safety events such as blocks, reports, and related actions.

**Attaching a video to a report.** When you report a contact, you can choose to attach one video message that contact sent you. Because direct messages are end-to-end encrypted, we cannot read that video on our own. Instead, your device decrypts only the video you select and uploads a readable copy to our moderation system. The rest of your conversation, and the encryption key that protects it, never leave your device. The copy is not end-to-end encrypted: our authorized moderation staff can view it, and it may be disclosed as described in Sections 7.6 and 10. To check that reported videos are genuine, we confirm that the reported contact sent the original message in that chat and that the copy matches the original's recorded file size. A video can be attached only while it is still available; a view-once video can be attached only before it is opened.

This distinction does not mean private abuse is permitted. It reflects the product's encryption model and the technical limits that follow from it.

### 7.4 Group entry acknowledgements

In some group-join flows, Quix Chat may require users to acknowledge that they will not post, generate, or share illegal or exploitative content before they are allowed to join the group. We may log that acknowledgement with the group, user, policy version, and acceptance timestamp.

### 7.5 Reporting, blocking, and moderation review

Quix Chat may process moderation-related data when users block other users, report users, report groups, or submit moderation evidence. This may include:

- reporter and reported user or group identifiers;
- timestamps, case numbers, and moderation status;
- screenshots, video copies, or other evidence uploaded with a report, together with a reference to the message an attached video came from;
- immutable report-time snapshots of relevant account, contact, or group metadata;
- moderation event logs, reviewer actions, and enforcement history.

We aim to review objectionable-content reports promptly and, where required by platform policy or law, act within applicable response windows. In appropriate cases, Quix Chat may remove content, restrict a group, suspend an account, or terminate an account without prior notice. We tell the affected user what we did and why, and how to challenge the decision, as described in Section 9B of our Terms of Use.

### 7.6 Moderation retention

Moderation evidence and related safety records may be retained for up to 28 days after a case is closed, or longer where necessary for legal obligations, fraud prevention, abuse prevention, audits, dispute handling, law-enforcement requests, or an active legal hold.

Reports that include an attached video are placed on legal hold automatically when they are submitted. Video evidence and the related report records under a legal hold are not removed by the 28-day closed-case schedule; they are kept until our moderation team reviews the case and releases the hold, and they may be kept longer where the law requires us to preserve them, including after a report to child-safety authorities.

If a report results in account or group enforcement, certain related records may be retained longer where reasonably necessary to document the action taken, prevent repeat abuse, or comply with law.

Because Global Chat message content is not stored on our servers, this retention section does not apply to ordinary Global Chat message content; moderation actions taken in response to a report (such as a block or restriction) are still recorded as described in Section 7.5.

### 7.7 Global Chat Rooms — Safety Limitations

Global Chat rooms are designed as ephemeral, real-time spaces and are not persisted on our backend (see Section 4.3). As with encrypted direct messages, we do not have server-side access to Global Chat message content to review it directly. As a result:

- nicknames used in Global Chat rooms are validated for basic formatting on your device, but are not currently screened against the server-side content-filtering system used for other server-readable fields such as group and Station names;
- reporting in Global Chat works the same way it does for encrypted direct messages: you can report a user or submit screenshots or other evidence through in-app reporting, which our moderation team reviews and acts on, rather than Quix Chat proactively scanning message content.

We are working on strengthening safety tooling for Global Chat, including server-side review mechanisms appropriate to its ephemeral design. In the meantime, we encourage users to use available blocking and reporting controls and to avoid sharing sensitive personal information in Global Chat rooms.

## 8. How We Use Personal Data

We use personal data to:

- create and secure your account;
- authenticate sign-in and account recovery;
- route you to the correct backend region;
- deliver messaging, calling, groups, subgroups, Station channels, Global Chat rooms, group polls, forms, booklets, ordering, and attachment features;
- check the age range of your app store account, to keep Quix Chat to people aged 16 and over and to show no ads to people under 18 (Section 15);
- show announcements and notices meant for your region (Section 3.3);
- manage device trust, recovery, and encrypted transfer workflows;
- provide customer support and respond to legal/privacy requests;
- detect abuse, spam, fraud, suspicious behavior, and security incidents;
- improve reliability, performance, accessibility, localization, and feature quality;
- comply with legal obligations and protect users, the service, and the public;
- serve and measure ads, if ads are enabled and lawfully permitted.

We do not need to place ads inside direct message threads in order to monetize the service, and Quix Chat is designed to keep that boundary.

## 9. Legal Bases

Depending on your jurisdiction, we rely on one or more of the following legal bases:

- performance of a contract, when processing is necessary to provide the Services you request;
- legitimate interests, including security, abuse prevention, operations, product improvement, feature integrity and, in Brazil, showing non-personalized ads;
- consent, where required for particular permissions, advertising, or privacy-choice flows;
- compliance with legal obligations;
- protection of vital interests, rights, safety, and legal claims where applicable.

The table below shows the legal basis we rely on for each purpose under the EU and UK General Data Protection Regulation ("GDPR") and under Brazil's General Data Protection Law ("LGPD").

| Purpose | Main data used | GDPR (EEA and UK) | LGPD (Brazil) |
| --- | --- | --- | --- |
| Create and secure your account, sign you in with an email code, and run device trust and recovery | Email address, account and device identifiers, device records | Contract (Art. 6(1)(b)) | Contract (Art. 7, V) |
| Provide the features you use: messages, calls, groups, subgroups, Stations, polls, forms, booklets, ordering, translation, link previews and notifications | Content (encrypted as described in Section 4), metadata, push tokens | Contract (Art. 6(1)(b)) | Contract (Art. 7, V) |
| Keep the Services and their users safe: prevent spam, abuse and fraud, limit request rates, filter server-readable text, handle reports, and act against accounts | IP address, logs, reports and evidence, account and device records | Legitimate interests in a safe and secure service (Art. 6(1)(f)) | Legitimate interests (Art. 7, IX); legal obligation where a law requires it (Art. 7, II) |
| Check your age range with Apple or Google (Section 15) | Age range, kept on your phone | Legitimate interests in keeping Quix Chat to people aged 16 and over and in protecting minors (Art. 6(1)(f)) | Legal obligation under the ECA Digital (Art. 7, II); legitimate interests (Art. 7, IX) |
| Work out your approximate location from your IP address (Section 3.3) | IP address; country, region and city | Legitimate interests in showing notices meant for your region, applying the privacy and advertising rules of the place you are in, and investigating abuse (Art. 6(1)(f)) | Legitimate interests (Art. 7, IX) |
| Ask for your choices about ads and keep your answers: Google's consent tool, which checks whether a consent message is needed where you are and shows it, even while ads are off; and, in Brazil on Android once ads are on, the app's own question about personalized ads (Section 6) | IP address, device data, your consent choices; for the app's own question, a record of each answer (date and time, version and language of the question, app version) | Legal obligation to ask for and record consent before any ads are shown (Art. 6(1)(c)) | Legitimate interests in having your choices in place before any ads are shown (Art. 7, IX); for the record of each answer, legal obligation, because we must be able to prove consent (Art. 7, II, and Art. 8, §2) |
| Show and measure personalized ads (based on your interests), only if ads are switched on | Advertising identifier, device data, ad interactions | Consent (Art. 6(1)(a)) | Consent (Art. 7, I): on iPhone, Apple's permission to track; on Android, the app's question (Section 6) |
| Show and measure non-personalized ads (chosen from the context), only if ads are switched on, including limiting repeats, counting ads and preventing fraud | IP address and approximate location, device data, advertising identifier where available, ad interactions | Consent (Art. 6(1)(a)), through Google's consent form | Legitimate interests in funding a free service with ads (Art. 7, IX, and Art. 10, I) |
| Answer support and privacy requests | Your request and contact details | Legal obligation for privacy requests (Art. 6(1)(c)); legitimate interests for support (Art. 6(1)(f)) | Legal obligation (Art. 7, II); contract (Art. 7, V) |
| Comply with the law, answer lawful requests from authorities, and establish, exercise or defend legal claims | The data each case needs | Legal obligation (Art. 6(1)(c)); legitimate interests (Art. 6(1)(f)) | Legal obligation (Art. 7, II); regular exercise of rights (Art. 7, VI) |
| Keep access records: the date, time and IP address of each sign-in and session renewal (Section 12, "Access records") | Account and session identifiers, IP address, date and time, a hash of your email address | Legitimate interests in account security, investigating abuse and answering lawful requests, and in meeting Brazil's record-keeping law for everyone, because an IP address does not reliably show who is in Brazil (Art. 6(1)(f)) | Legal obligation under the Marco Civil da Internet, Law 12.965/2014, Art. 15 (Art. 7, II) |
| Keep the Services working and improve them | Logs, app version, device type, error data | Legitimate interests (Art. 6(1)(f)) | Legitimate interests (Art. 7, IX) |
| Protect someone's life or physical safety in an emergency | The data the emergency needs | Vital interests (Art. 6(1)(d)) | Protection of life (Art. 7, VII) |

Where we rely on legitimate interests, you can object (Sections 18B and 18C). Where we rely on consent, you can withdraw it at any time; this does not affect what we did before you withdrew it.

## 10. Sharing of Personal Data

We may share personal data with:

- infrastructure, hosting, authentication, storage, notification, and database vendors;
- OTP and verification service providers used for authentication;
- real-time communications vendors used for calling;
- ad vendors and mediation/measurement partners, if ads are enabled;
- anti-abuse and fraud-prevention vendors, if we use them;
- IP-location services (Section 3.3);
- Google, when you choose to use message translation: your device downloads language packs directly from Google, and the on-device ML Kit software may send Google technical performance data as described in Section 4.10. The text you translate is not shared;
- law enforcement, regulators, courts, or advisors when required by law or needed to protect rights and safety, including reports of apparent child sexual exploitation to the National Center for Missing & Exploited Children (NCMEC) or other authorities as the law requires;
- a successor entity in the event of a merger, acquisition, restructuring, financing, or asset transfer, subject to applicable law.

We do not use separate analytics or crash-reporting services. If you agreed to it in your phone's settings, Apple or Google may share crash reports with us.

Quix Chat does not position itself as part of a large cross-service social advertising ecosystem. Compared with Meta-operated WhatsApp, Quix Chat is designed to keep data sharing narrower and product-specific. Compared with Telegram's cloud-chat model, Quix Chat is designed to keep direct message content encrypted before backend storage rather than relying on server-readable cloud chats as the default private-chat model.

Websites you link to: when you include a link in a message, your own device contacts that website to build the preview, as described in Section 4.9. Quix Chat does not share the link or your message with that website, and recipients' devices do not contact it on their behalf.

## 10A. Our Main Service Providers

These providers process personal data for us, under our instructions, to run the Services:

| Provider | What it does for us | Where |
| --- | --- | --- |
| Supabase | Our database, sign-in, file storage, real-time message delivery and server functions | European Union (Frankfurt, Germany) |
| Resend | Sends sign-in codes to your email address | United States |
| Zoho (Zoho Mail) | Hosts our support@ and privacy@ mailboxes, so it holds the emails you send us | United States |
| Google (Firebase Cloud Messaging) | Delivers push notifications | United States and other countries |
| Apple (Apple Push Notification service) | Delivers notifications to iPhones, including incoming calls | United States and other countries |
| Agora | Carries voice and video calls | Worldwide network |
| Cloudflare | Runs quixchat.link, the web pages that open group and contact links | Worldwide network |
| IPinfo (ipinfo.io) | Tells our server the approximate location of an IP address | United States |
| GitHub (GitHub Pages) | Hosts this Privacy Policy, our Terms of Use and our account deletion page | United States |

Google also provides the translation language packs (Section 4.10), the ads consent tool, which the app asks each time it starts (Section 6), and, only if ads are switched on, the ads. Apple and Google provide the age range used in the age check (Section 15) under their own terms and privacy policies; they are not our service providers for it.

## 11. International Transfers

Quix Chat is run by Quixyr LLC in the United States. Our main database and file storage are hosted in the European Union, in Frankfurt, Germany. Some of our service providers (Section 10A) process data in the United States and other countries, and our team may access data from the United States to run and support the Services.

Where the law where you live restricts transfers of personal data to other countries, we rely on the safeguards our providers offer. Most of our main service providers, including Supabase, which hosts our database, include the European Commission's standard contractual clauses in their data processing terms or are certified under the EU-US Data Privacy Framework. We are putting safeguards in place with the remaining providers. You can ask us for more information about these safeguards, including a copy, at privacy@quixyr.com.

## 12. Retention

We retain data only for as long as reasonably necessary for the purposes described in this Privacy Policy, including:

- while your account is active;
- while content or metadata is needed to provide the service;
- while records are needed for security, dispute resolution, audits, or legal obligations;
- until a configured expiration or deletion job applies — for example, voice-message files (unavailable 72 hours after sending), direct-chat video messages and video posts in groups, subgroups, and Station channels (unavailable 7 days after sending), and image attachments in chats, groups, subgroups, Station channels, and post comments, as well as PDF documents in one-to-one chats (unavailable 60 days after sending), each of which is then deleted from our servers by an automated job; and view-once photos and videos (deleted from our servers when opened, or after 3 hours if never opened).

Global Chat room content is not retained on our servers at all, as described in Section 4.3.

Orders placed from a group's menu are deleted from our servers 30 days after they are placed, and booklets are kept while their room exists, as described in Section 4.6.

Other retention periods:

- server logs, which include IP addresses and approximate location: about 7 days;
- access records: 6 months (see "Access records" below);
- records of your answers to the app's question about personalized ads (Brazil, Android): while your account exists; they are deleted with it;
- records used to limit how often requests can be made, which can include an IP address: about 5 minutes;
- daily backups of our database: 7 days;
- moderation records: as described in Section 7.6;
- support and privacy requests: up to 2 years after the request is closed;
- the result of the age check: on your phone only, until you remove the app (Section 15).

When a conversation or message is deleted, for example when you delete a contact, erase a chat's history, or delete a group, the encrypted photos, PDF documents, voice messages, and videos attached to it are queued for deletion from our storage and removed by an automated job. As a backstop, our systems also remove any stored message media that is no longer linked to a message, normally within about 7 days.

When you delete your account, we will delete or de-identify data according to our retention rules and legal obligations. Some data may persist longer in logs, backups, legal records, or records needed to defend legal claims or prevent abuse.

**Access records.** Brazilian law (Marco Civil da Internet, Law 12.965/2014, Article 15) requires apps to keep, for 6 months, a record of when they were used and from which IP address. We meet it by recording, for every account, the date and time (in UTC) and the IP address of each sign-in and of each session renewal, which the app does regularly while it is in use. We also keep a hash of the account's email address (a code computed from it), so that the records can still be found after the account is deleted. We keep these records for everyone, because an IP address does not reliably show who is in Brazil. They are kept confidential, separate from our other data and readable only by our team, and we do not use them for advertising or profiling. We disclose them only when the law requires it; under Brazilian law, only by court order. They are deleted automatically about a week after they turn 6 months old; deleting your account does not delete them sooner. We keep someone's records longer only while an authority's request to preserve them (Marco Civil, Article 15, §2) or a legal hold applies.

## 13. Your Rights

Depending on your jurisdiction, you may have the right to:

- access personal data;
- correct inaccurate personal data;
- delete personal data;
- export or port certain data;
- object to or restrict certain processing;
- withdraw consent where processing is based on consent;
- appeal a denied privacy request where local law provides that right;
- ask for a review of a decision made only by automated means, where the law gives you this right (Section 15);
- lodge a complaint with a regulator.

Sections 18B and 18C describe these rights, and the deadlines we follow, for the EEA, the United Kingdom, Switzerland and Brazil.

Quix Chat already includes product-level features intended to support these rights, including:

- account deletion;
- data export requests;
- contact and device management;
- notification and privacy choices;
- backend-controlled ad and consent behavior.

Account deletion request instructions (including an off-app request route) are published here:

- [Quix Chat Account and Data Deletion Requests](https://quixyr-devteam.github.io/quix_chat_account_deletion_request/)

## 14. Privacy Laws Quix Chat Is Structured to Support

Quix Chat is designed to support the practical requirements commonly associated with:

- California Consumer Privacy Act, as amended by the CPRA;
- other U.S. state privacy laws with access, deletion, correction, portability, and appeal concepts;
- U.S. state laws on age signals from app stores, such as California's Digital Age Assurance Act;
- the EU General Data Protection Regulation (GDPR) and the EU Digital Services Act;
- UK GDPR and the UK Data Protection Act framework;
- Swiss revFADP;
- Brazil's General Data Protection Law (LGPD) and Digital Statute of Children and Adolescents (ECA Digital);
- broader international data-minimization, security, and user-rights norms.

## 15. Children and Age Checks

**You must be at least 16.** Quix Chat is not intended for anyone under 16. When you sign in, you confirm that you are at least 16. If you are 16 or 17 and the law where you live requires a parent's or legal guardian's permission to use a service like Quix Chat, you need that permission.

**How the age check works.** When you sign in, and about once a week while you are signed in, the app asks your app store for the age range of the account signed in on your phone:

- on Android, through Google Play's age signals service;
- on iPhone (iOS 26 or later), through Apple's Declared Age Range feature.

Apple asks you first whether to share your age range with Quix Chat, and you can change that choice later in your iPhone's settings. Google may also ask you first. The app receives only an age range, such as "13 to 15" or "18 or over", never your date of birth. Apple or Google may also give no answer, for example if you decline, if your account or phone is not set up for it, or where they do not provide age signals.

**What happens with the result.**

- 18 or over: nothing changes.
- No answer: nothing changes, and an earlier result stays in place until Apple or Google gives a new one.
- 16 or 17: you can use Quix Chat, and the app shows you no ads.
- Under 16, when you try to sign in: the app does not let you sign in.
- Under 16, while you are signed in: the app tells you, and you have 7 days to download your data (Settings, Your Data & Privacy, Export my data) or delete your account (Settings, Delete account). After that, the app is blocked on that phone and that phone stops receiving notifications. Your account is not deleted automatically.
- Under 13: the app is blocked on that phone straight away.

**If the result is wrong.** The result follows the age on your Apple or Google account. If it is wrong, correct it with Apple or Google, then tap "Check again" in the app. You can also write to privacy@quixyr.com to ask about the result, give your point of view or contest it; a person on our team will reply.

**What we keep.** The app keeps on your phone only the result (for example "under 16" or "18 or over"), the time of the last check and, where it applies, the date the 7-day period started. We do not send your age range to our servers, we do not share it, and we do not use it for advertising, analytics or profiling. The result stays on the phone until you remove the app; later checks replace it.

**Why we do this.** To keep Quix Chat to people aged 16 and over, to protect minors, and to meet laws that require apps to use these age signals, such as Brazil's ECA Digital and California's Digital Age Assurance Act.

Certain future features, including unmoderated or publicly accessible chat environments if introduced, may be restricted to users aged 18 or older.

If you believe someone under 16 is using Quix Chat, or that a child gave us personal data, contact us at privacy@quixyr.com so we can investigate and take appropriate action.

## 16. Security

We use technical and organizational safeguards appropriate to the risk, including:

- client-side encryption for message content and media in supported flows;
- access controls;
- device-trust controls;
- push-token controls;
- abuse monitoring and operational logging;
- backend feature flags and rollout controls;
- deletion and expiry jobs for selected data classes.

We also implement safeguards designed to minimize unnecessary access to sensitive account identifiers, including limiting authentication-related data to what is needed for account security and using internal identifiers for service operations wherever possible.

No system can guarantee absolute security. You are responsible for securing your device, account access, email account, recovery key, and any backups or screenshots you make.

## 17. Changes to this Privacy Policy

We may update this Privacy Policy from time to time. If we make material changes, we will tell you in the app and ask you to accept the new version before you continue, and we may also use the website or other reasonable channels. The "Effective date" above will reflect the latest version.

## 17A. App Platform Requirements and Permissions

Quix Chat is distributed through third-party application platforms such as the Apple App Store and Google Play. These platforms may impose additional requirements regarding privacy, data use, user-generated content, and user permissions.

Quix Chat:

- requests access to device features such as microphone, camera, photos, files, and notifications only when necessary to enable specific functionality;
- does not access such features without user permission;
- does not use message content, call content, voice-message content, or attachments for advertising personalization;
- allows users to manage permissions through their device settings at any time.

You may also review platform-specific privacy disclosures provided by Apple or Google in connection with your device or account.

## 18. Contact and Complaints

To contact us about privacy, data requests, or complaints:

- Privacy email: privacy@quixyr.com
- Legal address: 244 Fifth Avenue, Suite G226, New York, NY 10001, USA
- Support route: support@quixyr.com
- EEA, United Kingdom and Switzerland: see Section 18B, including our contact points under the EU Digital Services Act
- Brazil: see Section 18C

If local law gives you the right to complain to a supervisory authority or data protection regulator, you may do so.

## 18A. Data Requests and Account Controls (DSAR)

Quix Chat provides mechanisms for users to manage their data and submit privacy-related requests.

### Access and Export

You may request a copy of your personal data in a structured, commonly used format. This may include account information, profile data, linked-device records, notification preferences, and other data associated with your account, subject to technical limitations and the rights of others.

### Correction

You may update certain account information directly within the app. If you need assistance correcting inaccurate data, you may contact us using the privacy contact details listed in this policy.

### Deletion

You may request deletion of your account and associated data. Upon deletion:

- active account data will be removed or de-identified in accordance with our retention rules;
- certain data may be retained for a limited period in backups, logs, legal records, or security records, including the access records described in Section 12, which are kept for 6 months;
- retained data may continue to be used where necessary for fraud prevention, abuse prevention, legal compliance, dispute resolution, or defense of legal claims.

**When deletion can wait.** If your account is the subject of a safety report that is still being reviewed, or of an active legal hold, we may delay deleting it until the review or the hold ends, and we will tell you why when you try. After that, safety reports about your account, and reports you made, are kept without a link to your account for the periods described in Section 7.6.

### Request Process

To submit a data request:

- use in-app account controls where available; or
- contact us through the privacy contact details listed in this policy.

We may require verification of your identity before fulfilling certain requests in order to protect account security and the rights of others.

Account deletion request instructions (including an off-app request route) are published here:

- [Quix Chat Account and Data Deletion Requests](https://quixyr-devteam.github.io/quix_chat_account_deletion_request/)

### Response Timing

We aim to respond to valid requests within one month. Where the law where you live sets a different deadline, we follow it; see Sections 18B and 18C.

### Limitations

Some requests may be limited where:

- fulfilling the request would adversely affect the rights, safety, or privacy of other users;
- data must be retained for legal, security, fraud-prevention, abuse-prevention, or recordkeeping purposes;
- technical limitations prevent full extraction of certain encrypted, ephemeral, or device-local data.

Where appropriate, we will explain the basis for any limitation.

## 18B. European Economic Area (EEA), United Kingdom and Switzerland

This section applies if you are in the EEA, the United Kingdom or Switzerland. It adds to the rest of this Privacy Policy.

### Who is responsible for your data

Quixyr LLC, 244 Fifth Avenue, Suite G226, New York, NY 10001, USA, is the controller of your personal data. Contact: privacy@quixyr.com.

Quix Chat is not currently offered in the EEA or the United Kingdom. If we start offering it there, we will add our representatives' details to this section.

We have not appointed a data protection officer, because the law does not require one for a service of our size and nature.

### Purposes and legal bases

Section 9 lists, for each purpose, the legal basis we rely on under the GDPR. You need to give us an email address to create an account; without it we cannot provide the Services. Everything else depends on the features you choose to use.

### Where your data comes from

Most data comes from you, or from your use of the Services. We also receive data from Apple or Google (your age range, Section 15), from IP-location services (Section 3.3) and from other users, for example when they label you as a contact, invite you to a group, or report you.

### Who receives it, and transfers outside your country

Sections 10 and 10A list who receives your data. Section 11 explains where it is processed and the safeguards we use when it leaves the EEA, the United Kingdom or Switzerland. You can ask us for a copy of those safeguards at privacy@quixyr.com.

### How long we keep it

See Section 12, and the periods given in Sections 4.1 to 4.6, 7.6 and 15.

### Automated decisions

- **Age check (Section 15).** If Apple or Google tells the app that you are under 16, the app refuses sign-in or, after 7 days, blocks the app on that phone. This happens automatically, based only on the age range on your Apple or Google account, so that Quix Chat stays limited to people aged 16 and over. You can correct your age with Apple or Google and tap "Check again", and you can write to privacy@quixyr.com to give your point of view and contest the decision; a person on our team will review it.
- **Text filters (Section 7.2).** Our filters can automatically refuse to save a name or text that breaks our rules. You can choose different text, or write to us if you think the filter got it wrong.

We do not use automated processing to build profiles of you.

### Your rights

You have the right to:

- access your personal data and get a copy (Article 15 GDPR);
- have inaccurate data corrected (Article 16);
- have your data deleted (Article 17);
- restrict how we use it (Article 18);
- receive the data you gave us in a structured, machine-readable format, and have it sent to another provider where technically feasible (Article 20);
- **object at any time, for reasons relating to your situation, to processing based on our legitimate interests (Article 21). We will then stop, unless we have compelling legitimate grounds that override your interests, rights and freedoms, or need the data to establish, exercise or defend legal claims;**
- withdraw your consent at any time, without affecting what we did before you withdrew it;
- not be subject to a decision based solely on automated processing that significantly affects you, except where the law allows it, and in that case to obtain human review, express your point of view and contest the decision (Article 22).

To use these rights, use the controls in the app (Settings, Your Data & Privacy, Export my data; and Settings, Delete account) or write to privacy@quixyr.com. We reply within one month. For complex or numerous requests we can extend this by up to two more months; if we do, we will tell you why within the first month.

### Complaints

You can complain to the data protection authority in the country where you live or work, or where you think the law was broken. In the EEA, you can find your authority at <https://www.edpb.europa.eu/about-edpb/about-edpb/members_en>. In the United Kingdom, it is the Information Commissioner's Office (<https://ico.org.uk>). In Switzerland, it is the Federal Data Protection and Information Commissioner (<https://www.edoeb.admin.ch>). We would appreciate the chance to answer your concern first, at privacy@quixyr.com, but you do not have to.

### Contact points under the EU Digital Services Act

- **For users (Article 12):** support@quixyr.com. A person reads every message. You can write to us in English.
- **For authorities** (the authorities of the Member States, the European Commission and the European Board for Digital Services, Article 11): support@quixyr.com. Languages: English.

How to report illegal content, how we moderate, and how to challenge our decisions: Terms of Use, Section 9B.

## 18C. Brazil

This section applies if you are in Brazil. It adds to the rest of this Privacy Policy and reflects Brazil's General Data Protection Law (Lei nº 13.709/2018, "LGPD") and the Digital Statute of Children and Adolescents (Lei nº 15.211/2025, "ECA Digital"). A Portuguese version of this Privacy Policy and of our Terms of Use is available at <https://quixyr-devteam.github.io/quixchat-privacy-policy-and-terms-of-use-pt-br/>.

### Who is responsible for your data

Quixyr LLC, 244 Fifth Avenue, Suite G226, New York, NY 10001, USA, is the controller (controlador) of your personal data.

**Contact for people in Brazil:** privacy@quixyr.com. You can write to us there, in Portuguese or in English, with any question about your personal data and to exercise your rights (see "Your rights" below).

### Legal bases

Section 9 lists, for each purpose, the legal basis we rely on under Article 7 of the LGPD.

### Advertising

If ads are switched on in Brazil (Section 6):

- **Personalized ads only with your consent** (Art. 7, I). On iPhone, that is your answer to Apple's permission to track; on Android, your answer to the app's own question. You can withdraw it at any time, as easily as you gave it, in your iPhone's Settings or in the app's settings. You then see non-personalized ads. On Android, we keep a record of each answer, linked to your account, so that we can prove your consent (Art. 8, §2); it is deleted with your account (Section 12).
- **Otherwise, non-personalized ads.** For these we rely on our legitimate interest in funding a free service with ads (Art. 7, IX, and Art. 10, I). We have weighed it against your rights and expectations: the ads are chosen from the context, not from a profile of you; Google uses your data to show and count them, limit repeats and prevent fraud, not to personalize ads; we never use the content of your messages, calls or files; and people whose app store tells us they are under 18 see no ads at all. You can ask us for a summary of this assessment at privacy@quixyr.com.

### Access records (Marco Civil da Internet)

As Article 15 of the Marco Civil da Internet (Law 12.965/2014) requires, we keep records of access to the app (the date, time and IP address of each sign-in and session renewal) for 6 months, confidentially, and we hand them over only on a court order (Article 10, §1). Section 12, "Access records", has the details.

### Your rights

Under Article 18 of the LGPD, you can ask us, free of charge:

- to confirm whether we process your personal data;
- for access to your data;
- to correct incomplete, inaccurate or out-of-date data;
- to anonymize, block or delete data that is unnecessary, excessive or processed in breach of the LGPD;
- to transfer your data to another provider (portability);
- to delete data processed on the basis of your consent;
- which public and private entities we share your data with;
- whether you can refuse consent, and what happens if you do;
- to revoke your consent.

You can also object to processing based on a legal basis other than consent if it breaches the LGPD, and ask for a review of decisions made solely by automated processing that affect your interests (Article 20), such as the age check in Section 15.

To use these rights, use the controls in the app (Settings, Your Data & Privacy, Export my data; and Settings, Delete account) or write to privacy@quixyr.com. Where we can, we confirm whether we process your data, and give you a simplified overview, straight away; otherwise we send a complete statement within 15 days of your request.

### Complaints

You can petition the National Data Protection Authority (Autoridade Nacional de Proteção de Dados, ANPD) at <https://www.gov.br/anpd>, and consumer protection bodies such as your local Procon or <https://www.consumidor.gov.br>.

### International transfers

Our main database is in the European Union (Frankfurt, Germany), and some of our providers and our team are in the United States and other countries (Sections 10A and 11). We transfer your data only as the LGPD allows (Article 33).

### Children and adolescents

Quix Chat is for people aged 16 and over. We use the age range from your app store (Section 15) to refuse sign-in to anyone under 16, and we show no ads to anyone under 18. We do not profile children or adolescents for advertising.

### Security incidents

If a security incident may cause relevant risk or damage to you, we will tell you and the ANPD, as the law requires.

## Governing Law/ Terms of use

This Privacy Policy is incorporated into and subject to our Terms of Use. Any disputes relating to this Privacy Policy will be governed by the governing law and venue provisions specified in the Terms of Use.

## Language

These Terms and the Privacy Policy are provided in English. Translations may be provided for convenience. In the event of any conflict or inconsistency between a translated version and the English version, the English version will prevail to the extent permitted by applicable law. If you live in Brazil, the Portuguese version applies to you and prevails over the English version.

<br><br><br>
// //============================================================
<br><br><br>

# Quix Chat Terms of Use
<sub>Version TOU-2026-12-12_v02 r1</sub>

<br>
Effective date: December 12, 2026
Last updated: December 12, 2026

These Terms of Use ("Terms") govern your access to and use of Quix Chat and related services, software, and features (the "Services").

If you do not agree to these Terms, do not use the Services.

## 1. Parties

The Services are provided by Quixyr LLC doing business as Quix Chat / QuixChat ("Quix Chat," "we," "our," or "us").

Contact:

- Legal entity: Quixyr LLC
- Email: admin@quixyr.com
- Address: 244 Fifth Avenue, Suite G226, New York, NY 10001, USA

## 2. Eligibility

You may use the Services only if:

- you are at least 16 years old, and at least the minimum age required by applicable law in your jurisdiction;
- you have the legal capacity to agree to these Terms or, if you are 16 or 17 and the law where you live requires it, your parent or legal guardian has agreed to them;
- you are not prohibited from using the Services under applicable law;
- your use does not violate export controls, sanctions, or access restrictions we apply by region.

**Age checks.** We use the age range from your app store account to check that you are old enough, as described in Section 15 of the Privacy Policy. If your app store says that you are under 16, we may refuse sign-in or block the app on your phone, after giving you time to download your data or delete your account. If it says that you are under 13, we block the app straight away.

Certain features may be subject to additional age restrictions, usage conditions, or eligibility requirements based on their nature and risk profile. If Quix Chat introduces unmoderated or publicly accessible chat environments in the future, those features may be restricted to users aged 18 or older.

If you are using the Services on behalf of an organization, you represent that you have authority to bind that organization.

## 3. The Services

Quix Chat is a privacy-first messaging platform that may include:

- email-based authentication;
- contact pairing and direct chats;
- encrypted direct messaging;
- encrypted attachments, encrypted voice messages, and encrypted short video messages in direct chats, including view-once photos and videos;
- voice and video calling;
- groups, subgroups, and broadcast-style Station channels, including short video posts;
- on-device translation of messages you receive and of your own text before you send it;
- ephemeral Global Chat rooms, in older versions of the app only (Global Chat is being retired);
- group polls;
- forms, booklets (menus and orders of service), and ordering from menus in groups;
- link-based contact and group joining, and multi-slot contact re-pairing;
- device-trust, recovery-key, and account-transfer features;
- backend-controlled announcements, updates, and advertising placements.

Features may vary by country, device, app version, backend configuration, trust state, legal requirements, moderation status, or runtime flags.

Certain features may be subject to additional terms, age restrictions, or usage policies depending on their nature and risk profile.

## 4. Your Account

You are responsible for:

- keeping your device, email account, and account access secure;
- providing accurate and current account information where required;
- maintaining control of your recovery key and trusted devices;
- reviewing access when you change your email address, change devices, or lose device control.

You must not:

- impersonate another person or entity;
- create accounts using an email address you do not control;
- share recovery keys or access credentials irresponsibly;
- use the Services to evade trust, safety, or access controls.

## 5. Acceptable Use

You may not use Quix Chat to:

- break the law;
- harass, threaten, exploit, or defraud others;
- send spam, phishing, malware, or unauthorized automation;
- distribute illegal sexual content, child sexual abuse material, non-consensual intimate imagery, or violent extremist content;
- send sexual content to, or request sexual or intimate images or videos from, anyone under 18, or use view-once, disappearing, or private messaging features to groom, pressure, threaten, or extort anyone;
- record, capture, or redistribute another person's view-once or private content without their consent;
- infringe intellectual property or privacy rights;
- scrape, reverse engineer, probe, or interfere with the Services beyond what law permits;
- misuse bugs, rate limits, or admin workflows;
- interfere with call infrastructure, device trust, or encryption mechanisms.

We may investigate, suspend, restrict, or terminate access where necessary to protect users, our systems, or legal compliance.

## 6. User Content

You retain rights you hold in the content you create or upload, subject to the rights needed for us to operate the Services.

By using the Services, you grant Quix Chat a limited, non-exclusive, worldwide license to host, process, transmit, store, format, display, and technically adapt your content solely as needed to provide, secure, and improve the Services, and to comply with law.

This license ends for content we no longer need once it is deleted from the Service, except where retention is required for legal, security, backup, abuse-prevention, or dispute-resolution purposes.

You represent that:

- you have the rights required to share the content;
- your content and conduct do not violate law or these Terms;
- you accept that recipients can copy, record, forward, or disclose what you send.

## 7. Forms

If you publish a form as a group or room manager, you decide what it asks and you are responsible for the answers you collect. You agree to:

- ask only for information you genuinely need, and tell members why you need it;
- not request passwords, verification codes, payment card numbers, government ID numbers, health information or other sensitive data through a form;
- use the answers, and any file you export, only for the purpose you told members about, keep exported files secure, and delete them when no longer needed;
- comply with the data-protection laws that apply to you. For answers you collect and export you act on your own account, not on our behalf.

If you fill in a form, you understand that your answers are shared with the managers of that group or room, are not end-to-end encrypted, and may be exported by them. Do not put information in a form that you are not willing to share with those managers.

We may remove forms or restrict the feature for accounts that use it to harvest personal data, to deceive members, or otherwise in breach of these Terms.

## 8. Booklets — Menu, Ordering and Order of Service

**Quix Chat is not a restaurant, shop or seller.** Booklets and ordering are tools that Quix Chat provides "as is" and "as available", without warranties of any kind, so that businesses can show their menus and receive requests from their customers. Quix Chat does not prepare, sell, deliver or serve food, drinks or any other goods or services; it does not operate, inspect, endorse or guarantee any business that uses these features; and it does not check menus, prices, taxes, photos, allergen or dietary information, availability, food safety, hygiene, licences, or the conduct of businesses or their customers. Every order is between the customer and the business. To the maximum extent permitted by law, Quix Chat is not liable for any loss, damage, cost, illness, injury, allergic reaction or dispute arising from a booklet, an order, or the goods or services a business provides or fails to provide, including an order that is lost, delayed or not seen in time. Any claim about an order, or about what was provided, must be made against the business. This section adds to Sections 15 (Disclaimers) and 16 (Limitation of Liability).

If you publish a booklet (a menu or an order of service) as a group manager:

- you are responsible for its content — names, descriptions, prices, photos, allergen and dietary information, and texts such as songs, prayers or readings — and you confirm that you have the rights to publish it (for example, permission to reproduce copyrighted lyrics or translations) and that it complies with the law;
- include other people's personal information (for example names in an order of service) only where they agree or you are otherwise allowed to;
- keep prices accurate and include any service charge in them. If tax applies, either include it in your prices or set it on each dish, and the app shows it to customers as a separate line. The app helps you work out the tax, but you are responsible for the correct rate and amount, and for collecting and paying it. Quix Chat does not set, check or guarantee prices or taxes.

If your menu takes orders, you are the seller:

- an order is a request from a member to you; you decide whether to confirm, send back or cancel it, and you are responsible for what you provide, including food safety, licences, age limits (for example for alcohol) and consumer-protection rules;
- payment happens directly between you and your customers, outside Quix Chat. Quix Chat is not a party to any order or payment, does not handle money, and is not responsible for disputes, refunds or non-payment;
- record how each completed order was paid accurately — the app keeps it with the order and in your reports;
- use orders, reports and any spreadsheet you download only to handle orders and run your business, keep downloaded files secure and delete them when no longer needed, and comply with the data-protection laws that apply to you. For data you download you act on your own account, not on our behalf.

If you order from a menu:

- your order is placed with the business that runs the group, not with Quix Chat; Quix Chat does not take payment, and what you pay, and how, is between you and the business;
- the total you review before sending is the most your order will show: a manager can only lower it by sending the order back to you (for example when a dish is sold out), and you decide whether to accept, change or cancel;
- your display name in that group, the items and your note are shared with the group's managers (see Privacy Policy Section 4.6).

Ordering is free today. We may introduce paid plans for ordering in the future and will tell you before any charge applies to you. We may limit the size or number of orders, pause or switch off ordering for one menu or for everyone at any time without affecting the booklets themselves, and remove booklets or restrict these features for accounts that use them to deceive members, offer prohibited goods or services, or otherwise breach these Terms.

## 9. Encryption, Calls, and Technical Limits

Quix Chat uses client-side encryption for supported direct-message, private-storage, and media flows. Group chats, subgroups, and Station channels use a different encryption model with different confidentiality guarantees, and Global Chat rooms are not encrypted or stored server-side at all, each as described in the Privacy Policy. However:

- metadata is still processed to operate the Services;
- other users can disclose what you send;
- encryption does not prevent lawful disclosure, user reporting, screenshots, or device compromise;
- view-once and screenshot protections limit, but cannot fully prevent, capture of content by a recipient — for example, with another device;
- if you are reported, the reporting user may share a readable copy of a video you sent them with our moderation team, as described in the Privacy Policy;
- call quality and availability depend on networks, devices, vendors, permissions, and backend state.
- link previews are generated automatically from the linked website at the time a message is sent, may be incomplete, inaccurate, or out of date, and are not reviewed or endorsed by Quix Chat; you open links at your own risk;
- translations are produced automatically on your device by machine translation, only when you ask for them; they may be inaccurate, incomplete or miss context and are provided for convenience only. You are responsible for what you send, including translated text you choose to send, and for checking important information — such as orders, prices, dates, allergies or medical details — with the person who wrote it;
- documents you receive (such as PDFs) come from other users, not from Quix Chat; open them only if you trust the sender, as documents can contain links or content from unknown sources.

Quix Chat does not guarantee uninterrupted, error-free, or globally available service.

## 9A. Platform Safety and User Responsibility

Quix Chat may not actively monitor all user content, particularly in encrypted or private communications. You are responsible for your interactions and content shared through the Services.

You acknowledge that:

- other users may share content that is offensive, harmful, inappropriate, or unlawful;
- Quix Chat does not guarantee the behavior of other users;
- Quix Chat does not guarantee real-time moderation of all interactions;
- you should use caution when interacting with unknown users or sharing sensitive information.

Some features of the Services may allow interaction with other users without prior connection or moderation. You understand that such environments may expose you to content or behavior that is offensive, inappropriate, harmful, or unlawful.

We may provide tools to report abuse, block users, mute users, or restrict interactions, but availability and effectiveness may vary by feature, device, region, and product state.

## 9B. Content Moderation, Reporting Illegal Content, and Challenging Our Decisions

**What is not allowed.** Sections 5, 7 and 8 of these Terms and Section 7 of the Privacy Policy describe the content and conduct that are not allowed on Quix Chat.

**How we moderate.**

- Automated filters check names, descriptions, poll texts, booklet texts and other texts our servers can read, and can refuse to save text that breaks our rules (Privacy Policy, Section 7.2).
- We do not scan encrypted direct messages. People on our moderation team review reports and decide what action to take; we do not suspend or terminate accounts by automated means alone.
- Depending on what we find, we may remove or disable content, remove or restrict a group, room or Station, limit features, or suspend or terminate an account. We act carefully, objectively and in proportion, with due regard to the rights and legitimate interests of everyone involved, including freedom of expression.

**Report illegal content.** Anyone, including people without a Quix Chat account, can tell us about content they believe is illegal:

- in the app, using the report options for users and groups;
- by email to support@quixyr.com.

Please include: why you believe the content is illegal; where it is (for example the group or Station name, a link, or the user); your name and email address, unless your report is about child sexual abuse material; and a statement that you believe, in good faith, that the information in your report is accurate and complete. We confirm that we have received your report, review it in a timely, careful and objective way, and tell you what we decided and how you can challenge the decision.

**If we act against your content or account,** we tell you what we did and why, including which rule or law we believe was broken and whether automated means were used, and how you can challenge the decision, unless the law or a risk to someone's safety prevents us from telling you.

**Challenge a decision.** If you disagree with a decision we made about your content or account, or about a report you sent, write to support@quixyr.com within 6 months of the decision and tell us why. A person on our team reviews it and, if we got it wrong, we reverse the decision without delay. You can also go to court.

**Repeated misuse.** After a warning, we may suspend accounts that often share clearly illegal content, and stop processing reports from people who often send clearly unfounded reports.

**Threats to life or safety.** If we become aware of information suggesting that a criminal offence threatening someone's life or safety has happened, is happening or may happen, we tell the competent authorities.

## 10. Ads, Promotions, and Monetization

Quix Chat may show ads or sponsored placements in selected product surfaces, subject to backend configuration, consent requirements, and applicable law. We do not show ads to anyone whose app store tells us they are under 18 (Privacy Policy, Section 15).

Quix Chat is designed not to place ads inside the message thread of direct chat and group chat. Ads may, however, appear in selected lists, conversation side-panels, support surfaces, or certain optional flows if enabled.

If Quix Chat uses rewarded ads for optional actions:

- the flow will be presented in the interface before the ad is shown;
- failing to complete the ad may prevent that optional rewarded action from continuing where the product logic requires ad completion.

We may change monetization features at any time.

## 11. Privacy

Your use of the Services is also governed by the Quix Chat Privacy Policy.

Please read it carefully.

## 12. Software, Updates, and Access Controls

We may:

- release bug fixes, security updates, and feature updates;
- require or strongly encourage updates;
- block or limit outdated versions where necessary for safety, compatibility, or legal compliance;
- enable, disable, or limit features remotely through backend configuration;
- restrict access by country or region.

Some features may be unavailable if you do not install required updates.

## 13. Third-Party Services

The Services may rely on third-party providers for infrastructure, notifications, calling, advertising, hosting, storage, authentication, crash reporting, analytics, or app distribution.

Your use of third-party devices, app stores, carriers, or linked services may also be governed by third-party terms and policies. Quix Chat is not responsible for third-party services we do not control.

Websites you open from links in messages, and the previews shown for them, are third-party content. Quix Chat does not control those websites and is not responsible for their content, availability, or practices.

Message translation uses language packs supplied by Google and downloaded to your device. Quix Chat does not control those packs and does not guarantee that a language is available or that a translation is correct.

## 14. Suspension and Termination

We may suspend, restrict, or terminate your access immediately if:

- you violate these Terms;
- we reasonably suspect fraud, abuse, illegal activity, or security risk;
- we are required to do so by law or competent authority;
- continued access creates harm to users, partners, or Quix Chat;
- your app store says that you are under 16, as described in Section 2.

When we restrict or end your access, we tell you why and how you can challenge the decision, as described in Section 9B.

You may stop using the Services at any time. If supported in your jurisdiction and current product state, you may also delete your account through available account controls. Deletion may be delayed while a safety report about your account is being reviewed or a legal hold applies, as described in Section 18A of the Privacy Policy.

Some provisions of these Terms survive termination, including sections relating to intellectual property, disclaimers, limitations of liability, indemnity, disputes, and lawful retention.

## 15. Disclaimers

THE SERVICES ARE PROVIDED ON AN "AS IS" AND "AS AVAILABLE" BASIS TO THE MAXIMUM EXTENT PERMITTED BY LAW.

To the maximum extent permitted by law, Quix Chat disclaims warranties of any kind, whether express, implied, or statutory, including warranties of merchantability, fitness for a particular purpose, title, non-infringement, availability, security, reliability, and accuracy.

We do not warrant that:

- the Services will always be available or uninterrupted;
- the Services will be free from bugs or vulnerabilities;
- any content will be preserved without loss;
- any communication will be successfully delivered in all circumstances.

## 16. Limitation of Liability

To the maximum extent permitted by law, Quix Chat and its affiliates, officers, employees, contractors, licensors, and service providers will not be liable for indirect, incidental, special, consequential, exemplary, or punitive damages, or for loss of profits, revenues, goodwill, data, business, or opportunity, arising out of or related to the Services or these Terms.

To the maximum extent permitted by law, Quix Chat's aggregate liability for claims arising from or related to the Services will not exceed the greater of:

- the amount you paid us for the Services in the twelve months before the event giving rise to the claim; or
- USD $100.

Some jurisdictions do not allow certain liability limits, so some of the above may not apply to you.

Nothing in these Terms limits or excludes liability that cannot be limited or excluded under applicable law, including liability for fraud, for death or personal injury caused by negligence, or for gross negligence or wilful misconduct where the law does not allow it to be limited.

## 17. Indemnity

To the maximum extent permitted by law, you will defend, indemnify, and hold harmless Quix Chat and its affiliates, officers, employees, contractors, licensors, and service providers from claims, losses, liabilities, damages, judgments, costs, and expenses (including reasonable legal fees) arising from:

- your content;
- your misuse of the Services;
- your violation of these Terms;
- your violation of law or the rights of another person.

## 18. Governing Law and Disputes

These Terms are governed by the laws of the State of New York, without regard to conflict-of-law rules, except to the extent local consumer law applies mandatorily.

Any dispute arising out of or relating to these Terms or the Services will be brought exclusively in the courts of the state and federal courts located in Queens County, New York, unless mandatory law gives you another right.

If you are a consumer, nothing in these Terms removes rights you have under mandatory consumer-protection law.

**If you live in the EEA, the United Kingdom or Switzerland.** If you are a consumer, you also benefit from the mandatory provisions of the law of the country where you live. You can bring proceedings about these Terms or the Services in the courts of the country where you live, and we can bring proceedings against you only there.

**If you live in Brazil.** Brazilian law applies to the extent it is mandatory, including the Consumer Protection Code (Lei nº 8.078/1990), the Marco Civil da Internet (Lei nº 12.965/2014), the LGPD and the ECA Digital. You can bring proceedings in the courts of your domicile in Brazil. Sections 15 to 17 apply to you only to the extent the Consumer Protection Code allows.

## 19. Regional Availability

Quix Chat may restrict or defer availability in some territories for legal, operational, or product-readiness reasons.

Additional rules for the EEA, the United Kingdom, Switzerland and Brazil are in Section 18 of these Terms and in Sections 18B and 18C of the Privacy Policy.

## 20. Changes to These Terms

We may update these Terms from time to time. If we make material changes, we will tell you in the app and ask you to accept the updated Terms before you continue, and we may also use a website or another reasonable method. If you do not accept the updated Terms, you can stop using the Services and delete your account.

## 21. Contact

For legal, support, or Terms-related questions:

- Email: support@quixyr.com
- Address: 244 Fifth Avenue, Suite G226, New York, NY 10001, USA
- Support email: support@quixyr.com

## Language

These Terms and the Privacy Policy are provided in English. Translations may be provided for convenience. In the event of any conflict or inconsistency between a translated version and the English version, the English version will prevail to the extent permitted by applicable law. If you live in Brazil, the Portuguese version applies to you and prevails over the English version.
