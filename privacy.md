---
layout: default
title: SailorMars — Privacy Policy
---

# SailorMars — Privacy Policy

**Effective date:** 16 December 2026  
**Last updated:** 19 December 2026

## 1. Who operates the Bot

SailorMars ("the Bot") is a Discord application operated by **Nico Willem** ("we", "us" or "the operator").

For privacy questions, data access requests or deletion requests, contact:

**Email:** nicoezz2000@gmail.com

## 2. Information the Bot processes

Depending on the features used by a Discord server, SailorMars may process the following information:

- **Discord identifiers:** Server IDs, channel IDs, message IDs, role IDs and user IDs. These identify the relevant Discord objects and allow the Bot to perform its functions.
- **Giveaway information:** Giveaway titles, descriptions, end dates, winner counts, related server/channel/message IDs and the Discord user IDs of participants. The Bot uses this information to record entries, prevent duplicate entries and select winners.
- **Scheduled announcements:** Announcement text, destination channel IDs and scheduled dates and times. This information is stored while announcements are waiting to be sent.
- **Server information:** Member counts, channel and role totals, boost information, server creation dates and server icons, where made available by Discord.
- **Booster information:** Discord user IDs and boost timestamps for members who boost a server. The Bot uses Discord's available membership information to detect when a member starts or stops boosting and to manage the associated Booster role.
- **Invite information:** Messages posted by the configured invite-tracking Bot in the designated invite-tracking channel. These messages may contain inviter Discord user IDs and invite counts. SailorMars reads this information to determine eligibility for invite-based roles and to perform invite audits in events where the bot goes down.
- **Contributor recognition information:** When an authorised staff member recognises a contributor, the Bot processes the selected message author's Discord user ID and associated server and role information. The Bot uses this information to assign the configured contributor role and send a recognition message by direct message.
- **Role-management information:** User IDs, role IDs and server IDs involved when authorised staff use commands to add or remove roles.
- **Images and avatars:** Images attached by administrators to giveaways may be displayed in giveaway announcements. Discord profile avatars may be retrieved to create winner announcement graphics or booster announcements.
- **Operational information:** Interaction information and technical information required to respond to commands, monitor the Bot's operation and diagnose errors.

The Bot is not designed to collect passwords, payment card details, government identity numbers or private messages.

The Bot may process message information in specifically configured channels, such as the invite-tracking channel, where necessary to provide its features. It does not intentionally monitor ordinary server conversations for general content.

## 3. How information is used

Information processed by SailorMars is used to:

- Send welcome messages when members join a server.
- Allow authorised staff to add and remove server roles.
- Publish immediate and scheduled announcements.
- Create giveaways, record entries, prevent duplicate entries and select winners.
- Generate giveaway winner announcements and graphics.
- Detect when members start or stop boosting a server.
- Assign the special Booster role to eligible members and remove it when they stop boosting.
- Publish booster announcements in the configured channel.
- Check the ten most recently recorded boosters during the hourly verification process and restore missing Booster roles where appropriate.
- Review current membership and boost information when authorised staff perform a booster audit.
- Read configured invite-tracking messages to determine invite counts and identify eligible inviters.
- Assign invite roles when the configured invite threshold is reached.
- Review historical invite-tracking messages when authorised staff perform an invite audit.
- Recognise contributors by assigning the configured contributor role and sending a recognition message.
- Send hourly operational status messages confirming that the Bot is running.
- Display server statistics when requested.
- Maintain, secure, troubleshoot and improve the Bot.

## 4. Storage and retention

SailorMars currently uses a SQLite database file named `database.db` to store information required for its functions.

This may include:

- Giveaway records and giveaway participant IDs.
- Scheduled announcement text, destination channel IDs and scheduled times.
- Recent booster user IDs and their recorded boost timestamps.

The database is stored in the Bot operator's hosting environment. Access should be restricted to authorised operators.

Scheduled announcement records are removed after processing.

Giveaway records and participant IDs may remain after a giveaway ends unless manually deleted or removed through a future retention update.

Booster records are updated when a member starts boosting and removed when the Bot detects that the member has stopped boosting. The hourly verification process checks the ten most recently recorded boosters for each server. Older records may remain in the database until they are removed.

Invite-tracking information is processed from messages in the configured invite-tracking channel. The Bot uses this information to determine eligibility and perform audits. Invite information is not currently stored in a separate persistent invite database by SailorMars.

Booster audits use current Discord membership and boost information made available to the Bot. Invite audits review available historical tracker messages. These audit operations are not intended to create a permanent audit database.

Contributor recognition information is processed to perform role assignments and send recognition messages. The Bot does not currently maintain a separate persistent contributor-recognition database.

Information held temporarily in memory is generally retained only as long as necessary to operate the Bot.

Discord may separately retain messages, images, account information and other information under its own policies.

## 5. Sharing and third parties

We do not sell personal information.

SailorMars operates through Discord and uses Discord's platform to deliver messages, embeds, attachments, interaction responses and other Bot functionality.

Discord processes information under its own Privacy Policy:

https://discord.com/privacy

The Bot's hosting provider may store or process application and database information as necessary to host the service.

We do not intentionally share information stored by the Bot with unrelated third parties, except where required by law or reasonably necessary to operate, secure or support the Bot.

## 6. Your choices and privacy requests

Users may stop interacting with SailorMars or ask a server administrator to remove the Bot from their server.

Users may request access to, correction of or deletion of information processed by the Bot by contacting:

**nicoezz2000@gmail.com**

Please provide enough information to identify the relevant server and data. Do not send passwords or sensitive identity documents.

Some information may need to be retained temporarily for security, dispute handling or legal obligations.

Requests will be considered under applicable privacy legislation, including South Africa's Protection of Personal Information Act (POPIA), where applicable.

## 7. Security

We take reasonable steps appropriate to the operation of the Bot to protect stored information.

However, no online service or storage system can be guaranteed completely secure.

The Bot operator should keep the Discord bot token confidential, restrict access to the hosting environment and database, and maintain appropriate software updates and backups.

## 8. Children and age requirements

SailorMars is a Discord application. Users must meet the minimum age requirements applicable to Discord in their location and comply with Discord's Terms of Service.

The Bot does not intentionally request information beyond what is necessary to provide its features.

## 9. Changes to this Privacy Policy

This Privacy Policy may be updated when SailorMars introduces new features, changes its data practices or needs to reflect applicable legal requirements.

The last updated date at the top of this document will indicate when changes were made.

## 10. Contact

For privacy questions, access requests or deletion requests, contact:

**Nico Willem**  
**Email:** nicoezz2000@gmail.com

---

SailorMars is an independent third-party Discord application and is not affiliated with or endorsed by Discord Inc. Discord is a trademark of Discord Inc.
