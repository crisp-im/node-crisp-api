Changelog
=========

## v12.2.1

### Security

* Fixed a path traversal vulnerability, where identifiers passed to API methods (eg. `sessionID`) were not encoded in the request URL, and could be crafted to reach another API route. All path segments are now encoded. Upgrading is strongly recommended if you pass untrusted identifiers to the library.

### Changes

* Identifiers and paths should now be passed raw to API methods. If you were already URL-encoding them, stop doing so, otherwise they will be encoded twice.

## v12.2.0

### Changes

* Added `CrispClient.website.checkWebsiteCanBeAccessed` method, to check if a website can be accessed with your authentication token.
* Added `presentation` chatbox setting to website settings types.

## v12.1.8

### Changes

* Added `session:request:feedback` RTM event, sent when the visitor is asked to rate the conversation.

## v12.1.7

### Changes

* Added `transcript_trigger` and `transcript_delay` email settings to website settings types.
* Added `rating_request`, `rating_request_trigger` and `rating_request_delay` chatbox settings to website settings types.

## v12.1.5

### Changes

* Renamed `order_indexed` to `ordered` in Helpdesk tree entries (`HelpdeskTreeEntry`), as returned by `CrispClient.website.listHelpdeskTree` and `CrispClient.website.resolveHelpdeskTreePath`.
* Added `author` to Helpdesk tree entries (`HelpdeskTreeEntry`).

## v12.1.4

### Changes

* Added `created_at` to the people profile update card (`PeopleProfileUpdateCard`), so that it can be set when adding, saving or updating a people profile.

## v12.1.3

### Changes

* Added `locks_at` to conversation types (`Conversation` and `ConversationLock`), and to the `session:set_lock` event (`EventsSessionSetLock`).
* Added `conversations_lock_delay` chatbox setting to website settings types.

## v12.1.2

### Changes

* Added `sandbox` to the plan of the `plan:subscription:updated` event (`EventsPlanSubscriptionUpdated`).

## v12.1.1

### Changes

* Added `sandbox` to the plan returned by `CrispClient.plugin.listAllConnectWebsites` and `CrispClient.plugin.listConnectWebsitesSince` (`PluginConnectWebsitePlan`).

## v12.1.0

### Changes

* Added `CrispClient.website.getLockStatusForConversation` and `CrispClient.website.lockOrUnlockConversation` methods, and `is_locked` and `resolved_at` to conversation types.
* Added `conversations_nudge` and `conversations_lock` chatbox settings to website settings types.
* Added `session:set_lock` event.

## v12.0.3

### Changes

* Added `email_channel` to the chatbox website settings (`WebsiteSettingsChatbox` and `WebsiteSettingsUpdateChatbox`).

### Fixes

* Fixed operator types to use the `snake_case` field names returned and expected by the REST API (`user_id`, `first_name`, `last_name`, `has_token`), instead of `camelCase` ones that were never populated or sent. Affects `WebsiteOperator`, `WebsiteOperatorsLastActiveListOne` and `WebsiteOperatorEmail` (used by `sendEmailToWebsiteOperators()`).

## v12.0.2

### Changes

* Added `attachments` support on text and note messages (message types and `message:send` / `message:received` events).

## v12.0.1

### Changes

* Added `ConversationRating` type.

## v12.0.0

### Breaking Changes

* ⚠️ **Removed** methods for REST API routes that are only available to the `user` tier, and thus no longer part of the public [REST API Reference](https://docs.crisp.chat/references/rest-api/v1/). The `CrispClient.media` service, which only held `listAnimationMedias`, has been removed with them.
  * Media Animation:
    * `CrispClient.media.listAnimationMedias`
  * Plan Subscription:
    * `CrispClient.plan.listAllActiveSubscriptions`
    * `CrispClient.plan.subscribeWebsiteToPlan`
    * `CrispClient.plan.unsubscribePlanFromWebsite`
    * `CrispClient.plan.changeBillPeriodForWebsitePlanSubscription`
    * `CrispClient.plan.checkCouponAvailabilityForWebsitePlanSubscription`
    * `CrispClient.plan.redeemCouponForWebsitePlanSubscription`
  * Plugin Subscription:
    * `CrispClient.plugin.listAllActiveSubscriptions`
    * `CrispClient.plugin.listSubscriptionsForWebsite`
    * `CrispClient.plugin.subscribeWebsiteToPlugin`
    * `CrispClient.plugin.unsubscribePluginFromWebsite`
  * Website Audit:
    * `CrispClient.website.listAuditLogs`
  * Website Base:
    * `CrispClient.website.createWebsite`
    * `CrispClient.website.deleteWebsite`
    * `CrispClient.website.abortWebsiteDeletion`
  * Website Batch:
    * `CrispClient.website.batchResolveConversations`
    * `CrispClient.website.batchUnresolveConversations`
    * `CrispClient.website.batchReadConversations`
    * `CrispClient.website.batchUnreadConversations`
    * `CrispClient.website.batchRemoveConversations`
    * `CrispClient.website.batchRemovePeople`
    * `CrispClient.website.batchReportConversations`
    * `CrispClient.website.batchBlockConversations`
    * `CrispClient.website.batchRoutingConversations`
    * `CrispClient.website.batchInboxConversations`
    * `CrispClient.website.batchUpdateConversationsData`
    * `CrispClient.website.batchUpdatePeopleData`
    * `CrispClient.website.batchUpdateConversationsSegments`
    * `CrispClient.website.batchUpdatePeopleSegments`
  * Website Campaign:
    * `CrispClient.website.listCampaigns`
    * `CrispClient.website.listCampaignTags`
    * `CrispClient.website.createNewCampaign`
    * `CrispClient.website.checkCampaignExists`
    * `CrispClient.website.getCampaign`
    * `CrispClient.website.saveCampaign`
    * `CrispClient.website.updateCampaign`
    * `CrispClient.website.removeCampaign`
    * `CrispClient.website.dispatchCampaign`
    * `CrispClient.website.resumeCampaign`
    * `CrispClient.website.pauseCampaign`
    * `CrispClient.website.testCampaign`
    * `CrispClient.website.listCampaignRecipients`
    * `CrispClient.website.listCampaignStatistics`
  * Website Conversation:
    * `CrispClient.website.listSpamConversations`
    * `CrispClient.website.resolveSpamConversationContent`
    * `CrispClient.website.submitSpamConversationDecision`
    * `CrispClient.website.deliverWidgetButtonActionForConversation`
    * `CrispClient.website.deliverWidgetDataFetchActionForConversation`
    * `CrispClient.website.deliverWidgetDataEditActionForConversation`
  * Website Helpdesk:
    * `CrispClient.website.initializeHelpdesk`
    * `CrispClient.website.deleteHelpdesk`
    * `CrispClient.website.listHelpdeskHistoryChanges`
    * `CrispClient.website.resolveHelpdeskHistoryChange`
    * `CrispClient.website.cancelHelpdeskHistoryChange`
    * `CrispClient.website.requestHelpdeskContentRefresh`
    * `CrispClient.website.importExternalHelpdeskToLocale`
    * `CrispClient.website.exportHelpdeskLocaleArticles`
    * `CrispClient.website.resolveHelpdeskDomain`
    * `CrispClient.website.requestHelpdeskDomainChange`
    * `CrispClient.website.generateHelpdeskDomainSetupFlow`
  * Website Inbox:
    * `CrispClient.website.batchOrderInboxes`
    * `CrispClient.website.createNewInbox`
    * `CrispClient.website.saveInbox`
    * `CrispClient.website.deleteInbox`
  * Website Operator:
    * `CrispClient.website.flushLastActiveWebsiteOperators`
    * `CrispClient.website.inviteWebsiteOperator`
    * `CrispClient.website.changeOperatorMembership`
    * `CrispClient.website.unlinkOperatorFromWebsite`
  * Website People:
    * `CrispClient.website.listPeopleCampaigns`
    * `CrispClient.website.exportPeopleProfiles`
    * `CrispClient.website.importPeopleProfiles`
  * Website Teams:
    * `CrispClient.website.createNewTeam`
    * `CrispClient.website.saveTeam`
    * `CrispClient.website.deleteTeam`
  * Website Visitors:
    * `CrispClient.website.countBlockedVisitors`
    * `CrispClient.website.countBlockedVisitorsInRule`
    * `CrispClient.website.clearBlockedVisitorsInRule`
* ⚠️ **Removed** the types that were only used by the removed methods (eg. `WebsiteBatch*`, `WebsiteCampaignItem*`, `WebsiteAuditLog`, `WebsiteCreate`, `WebsiteFilter`).
* ⚠️ **Removed** RTM and Web Hooks events that are only available to the `user` tier, and thus no longer part of the public references:
  * `spam:message`
  * `spam:decision`
  * `people:import:progress`
  * `people:import:done`
  * `campaign:progress`
  * `campaign:dispatched`
  * `campaign:running`
  * `widget:action:processed`
  * `status:health:changed`
  * `media:animation:listed`
* ⚠️ **Removed** the types that were only used by the removed events (eg. `EventsSpamMessage`, `EventsCampaignProgress`, `EventsStatusHealthChanged`, `EventsMediaAnimationListed`).

## v11.4.1

### Changes

* Fixed `WebsiteSettings` type: `websiteID` is now `website_id`, as returned by the REST API.
* Removed `websiteID` from `WebsiteSettingsUpdate` type, as it is not accepted by the REST API.
* Fixed `WebsiteCampaignItemOptions` type: `sender_email_reply` is now `string | null` instead of `boolean`.

## v11.4.0

### Changes

* Added `CrispClient.website.listHelpdeskTreeAlternates` and `CrispClient.website.updateHelpdeskTreeAlternates`.
* Added `order_indexed` to `HelpdeskTreeEntry`.

## v11.3.0

### Changes

* Added `CrispClient.website.resolveHelpdeskPageEntity`.

## v11.2.0

### Changes

* Added `tree_path` in `CrispClient.website.listHelpdeskPages`.

## v11.1.0

### Breaking Changes

* ⚠️ Support for NodeJS 16 has been removed. The minimum version is now NodeJS 18.

### Changes

* Replaced `got` with native `fetch` for REST API requests.
* Updated `socket.io-client` dependency to latest.

## v11.0.0

**⚠️ Do not upgrade yet if you have not been migrated to the new Crisp Knowledge Base administration UI in your Crisp dashboard, and you make requests to the Helpdesk REST API routes with this library!**

### New Features

* Added methods for new Helpdesk content storage system.

### Breaking Changes

* ⚠️ Updated Helpdesk method parameters (method names are unchanged):
  * `CrispClient.website.mapHelpdeskLocaleFeedbackRatings`
  * `CrispClient.website.listHelpdeskLocaleFeedbacks`
  * `CrispClient.website.importExternalHelpdeskToLocale`
  * `CrispClient.website.exportHelpdeskLocaleArticles`
* ⚠️ **Removed** deprecated Helpdesk article methods:
  * `CrispClient.website.listHelpdeskLocaleArticles`
  * `CrispClient.website.addNewHelpdeskLocaleArticle`
  * `CrispClient.website.checkHelpdeskLocaleArticleExists`
  * `CrispClient.website.resolveHelpdeskLocaleArticle`
  * `CrispClient.website.saveHelpdeskLocaleArticle`
  * `CrispClient.website.updateHelpdeskLocaleArticle`
  * `CrispClient.website.deleteHelpdeskLocaleArticle`
  * `CrispClient.website.resolveHelpdeskLocaleArticlePage`
  * `CrispClient.website.resolveHelpdeskLocaleArticleCategory`
  * `CrispClient.website.updateHelpdeskLocaleArticleCategory`
  * `CrispClient.website.listHelpdeskLocaleArticleAlternates`
  * `CrispClient.website.checkHelpdeskLocaleArticleAlternateExists`
  * `CrispClient.website.resolveHelpdeskLocaleArticleAlternate`
  * `CrispClient.website.saveHelpdeskLocaleArticleAlternate`
  * `CrispClient.website.deleteHelpdeskLocaleArticleAlternate`
  * `CrispClient.website.publishHelpdeskLocaleArticle`
  * `CrispClient.website.unpublishHelpdeskLocaleArticle`
* ⚠️ **Removed** deprecated Helpdesk category methods:
  * `CrispClient.website.listHelpdeskLocaleCategories`
  * `CrispClient.website.addHelpdeskLocaleCategory`
  * `CrispClient.website.checkHelpdeskLocaleCategoryExists`
  * `CrispClient.website.resolveHelpdeskLocaleCategory`
  * `CrispClient.website.saveHelpdeskLocaleCategory`
  * `CrispClient.website.updateHelpdeskLocaleCategory`
  * `CrispClient.website.deleteHelpdeskLocaleCategory`
* ⚠️ **Removed** deprecated Helpdesk section methods:
  * `CrispClient.website.listHelpdeskLocaleSections`
  * `CrispClient.website.addHelpdeskLocaleSection`
  * `CrispClient.website.checkHelpdeskLocaleSectionExists`
  * `CrispClient.website.resolveHelpdeskLocaleSection`
  * `CrispClient.website.saveHelpdeskLocaleSection`
  * `CrispClient.website.updateHelpdeskLocaleSection`
  * `CrispClient.website.deleteHelpdeskLocaleSection`

## v10.11.0

### Changes

* Added now-public `WebsiteTeams` service to the `CrispClient.website` prefix.

## v10.10.6

### Changes

* Added missing `url` field on `PeopleProfileCardPersonProfile` type.
* Adding missing fields on RTM events

## v10.10.5

### Changes

* Added typed RTM events, exposing an `EventsMap` of event name to payload type, and typing the `CrispClient.on` event listener accordingly.

## v10.10.4

### Changes

* Added `timestampAfter` and `timestampAround` parameters on `CrispClient.website.getMessagesInConversation` method.

## v10.10.3

### Changes

* Added types for new `verified` and `institutional` field on `Website` payload.

## v10.10.2

### Changes

* Added `CrispClient.website.requestToolCallForConversation` method.

## v10.10.1

### Changes

* Added `CrispClient.website.batchUpdateConversationsData`, `CrispClient.website.batchUpdatePeopleData`, `CrispClient.website.batchUpdateConversationsSegments` and `CrispClient.website.batchUpdatePeopleSegments` methods.

## v10.9.3

### Changes

* Made `inbox_id` parameter optional on `CrispClient.website.updateConversationInbox` method.

## v10.9.2

### Changes

* Fixed return type for `CrispClient.website.getConversationParticipants` method.

## v10.9.1

### Changes

* Added `price` property on the `PluginConnectWebsite` type.

## v10.9.0

### Changes

* Removed support for the `bucket:url:crawler:generated` RTM API event.

## v10.8.6

### Changes

* Bumped package version.

## v10.8.5

### Changes

* Added return type on the `CrispClient.website.getPeopleProfile` method.

## v10.8.4

### Changes

* Added types for new `origin` field on some payloads.

## v10.8.3

### Changes

* Added types for new `user` field on some payloads.

## v10.8.2

### Changes

* Added `mode_initial` and `home` properties on `chatbox` options in website settings.

## v10.8.1

### Changes

* Added `conversations` property on `chatbox` options in website settings.

## v10.8.0

### New Features

* Added support for the `plugin:subscription:updated` RTM API event.

## v10.7.0

### New Features

* Added the new `CrispClient.website.getConversationRelations` method.

### Changes

* Added optional `properties` on all message types.

## v10.6.1

### Changes

* Added missing `PluginConnectWebsitePlan` type in the `PluginConnect` resource.

## v10.6.0

### New Features

* Added now-public `WebsiteInbox` service to the `CrispClient.website` prefix.

## v10.5.0

### New Features

* Added support for the `plan:subscription:updated` RTM API event.

## v10.4.0

### New Features

* Added now-public `subscription` REST API routes for `CrispClient.plan` prefix.

## v10.3.0

### New Features

* Added a new `includePlan` parameter to `CrispClient.plugin.listAllConnectWebsites` and `CrispClient.plugin.listConnectWebsitesSince` methods.

## v10.2.0

### New Features

* Added the new `CrispClient.plugin.getPluginAttestProvenance` method.

## v10.1.0

### New Features

* Added `options` to `CrispClient.website.listConversations`.

## v10.0.18

### New Features

* Added the new `CrispClient.setCustomHeaders` method to set custom headers for all API requests.

## v10.0.17

### New Features

* Add `stamped` to `ConversationMessage`.

## v10.0.16

### Changes

* Harden types on `ConversationVerifyIdentityRequest` and `ConversationVerifyIdentityRedeem`.

## v10.0.15

### Changes

* Update `WebsiteSettingsChatbox` and `WebsiteSettingsUpdateChatbox` types.

## v10.0.14

### Changes

* Provide exports using both CJS and ESM modules.

## v10.0.13

### Changes

* Rename `ConversationContent` to `ConversationMessageContent`.

## v10.0.12

### Changes

* Commonize `Message` types.

## v10.0.11

### Changes

* Fix `Conversation` custom data type.

## v10.0.10

### Changes

* Allow `any` as return type to the WebSocket `.on()` callback.

## v10.0.9

### Changes

* Export missing types.

## v10.0.8

### Changes

* `nickname` is now optional on ConversationMeta.

## v10.0.7

### Changes

* Support types for `address`, `subject` and `origin` on ConversationMeta.

## v10.0.6

### Changes

* Provide more types.

## v10.0.5

### Changes

* Provide more types.

## v10.0.4

### Changes

* Provide more types.

## v10.0.3

### Changes

* Provide more types.

## v10.0.2

### Changes

* No changes.

## v10.0.1

### Changes

* Routes supporting pagination can be used without a page argument (page is set to `1` by default).

## v10.0.0

### New Features

* Added TypeScript support (retro-compatible).

## v9.13.0

### New Features

* Added support for the `identity:verify:request` RTM API event.

## v9.12.1

### New Features

* Changed the prototype of the `CrispClient.website.redeemIdentityVerificationLinkForConversation` method.

## v9.12.0

### New Features

* Added the new `CrispClient.website.redeemIdentityVerificationLinkForConversation` method.

## v9.11.0

### New Features

* Added the new `CrispClient.website.requestIdentityVerificationForConversation` method.

## v9.10.0

### New Features

* Added support for the `bucket:url:crawler:generated` RTM API event.

## v9.9.0

### New Features

* Added support for the `session:set_origin` RTM API event.

## v9.8.0

### New Features

* Added the new `CrispClient.website.markConversationAsUnread` method.

## v9.7.0

### New Features

* Added the new `CrispClient.website.reportConversation` method.

## v9.6.0

### New Features

* Added support for the `session:error` RTM API event.

## v9.5.0

### New Features

* Added support for the `message:acknowledge:ignored` RTM API event.

## v9.4.0

### Breaking Changes

* ⚠️ Changed the `verify` argument of the `CrispClient.website.inviteWebsiteOperator` method (to be a verification challenge).
* ⚠️ Changed the `verify` argument of the `CrispClient.website.deleteHelpdesk` method (to be a verification challenge).
* ⚠️ Changed the `verify` argument of the `CrispClient.website.deleteWebsite` method (to be a verification challenge).

## v9.3.1

### Breaking Changes

* ⚠️ Restored the argument of the `CrispClient.website.inviteWebsiteOperator` method to its specification from pre-`v9.3.0`.

## v9.3.0

### Breaking Changes

* ⚠️ Changed the argument of the `CrispClient.website.inviteWebsiteOperator` method.

## v9.2.0

### New Features

* Added support for the `spam:message` RTM API event.
* Added support for the `spam:decision` RTM API event.

## v9.1.0

### New Features

* Added the new `CrispClient.website.listSpamConversation` method.
* Added the new `CrispClient.website.resolveSpamConversationContent` method.
* Added the new `CrispClient.website.submitSpamConversationDecision` method.

## v9.0.0

### Breaking Changes

* ⚠️ Removed the `CrispClient.website.acquireAnalyticsPoints` method (API route has been removed).
* ⚠️ Removed the `CrispClient.website.listAnalyticsFilters` method (API route has been removed).
* ⚠️ Removed the `CrispClient.website.listAnalyticsClassifiers` method (API route has been removed).

### New Features

* Added the new `CrispClient.website.generateAnalytics` method.

## v8.5.0

### Breaking Changes

* ⚠️ Changed the argument of the `CrispClient.website.batchResolveConversations` method.
* ⚠️ Changed the argument of the `CrispClient.website.batchReadConversations` method.
* ⚠️ Changed the argument of the `CrispClient.website.batchRemoveConversations` method.

### New Features

* Added the new `CrispClient.website.updateConversationInbox` method.

## v8.4.0

### New Features

* Added the new `CrispClient.website.abortWebsiteDeletion` method.

## v8.3.2

### New Features

* Added the new `CrispClient.website.resolveHelpdeskLocaleArticlePage` method.

## v8.3.1

### New Features

* Added the new `CrispClient.plugin.getPluginUsageBills` method.

## v8.3.0

### New Features

* Added the new `CrispClient.plugin.reportPluginUsageToBill` method.

## v8.2.3

### Bug Fixes

* Use a `github:` prefix on dependency `fbemitter` to fix Yarn 3 (closes [#59](https://github.com/crisp-im/node-crisp-api/issues/59)).

## v8.2.2

### Changes

* Added an options parameter on `CrispClient.website.listHelpdeskLocales(websiteID, pageNumber, options)`.

## v8.2.1

### Changes

* Added provenance information upon building NPM package over GitHub Actions.

## v8.2.0

### New Features

* Added support for the `session:sync:topic` RTM API event.

## v8.1.0

### Bug Fixes

* Fixed an issue where `CrispClient.rebindSocket` and `CrispClient._connectLoopback` base methods would not work due to undefined `this` references.

## v8.0.3

### Changes

* Updated `socket.io-client` dependency to latest.

## v8.0.2

### Changes

* Updated TypeScript definitions.

## v8.0.1

### Changes

* Updated TypeScript definitions.

## v8.0.0

### New Features

* Added support for all Helpdesk REST API routes, which have been opened to integrations.

## v7.4.2

### Bug Fixes

* Minor `README.md` title fixes.

## v7.4.1

### Bug Fixes

* Changed type of exported services in JSDoc to `any` so that TypeScript projects can use resource methods without `tsc` throwing errors.

## v7.4.0

### New Features

* Generated up-to-date TypeScript definitions.

### Bug Fixes

* Fixed the automatic generation of TypeScript definitions.

## v7.3.0

### New Features

* Added the new `CrispClient.website.listConversationFiles` method.

## v7.2.0

### New Features

* Automated the package release process via GitHub Actions (ie. `npm publish`).

## v7.1.0

### New Features

* Added `CrispClient.verifyWidget` to verify Widget Events.

## v7.0.0

### Breaking Changes

* ⚠️ Renamed the `CrispClient.rebind` method into `CrispClient.rebindSocket` (update your code if you use it).

### New Features

* Added support for receiving Web Hooks through the RTM events pipeline (via `CrispClient.setRtmMode(Crisp.RTM_MODES.WebHooks)`).

## v6.4.1

### Bug Fixes

* Return more informative error reasons for non `2xx / 3xx` response codes on `HEAD` requests.

## v6.4.0

### New Features

* Added the new `CrispClient.website.requestUserFeedbackForConversation` method.

## v6.3.2

### Bug Fixes

* Prevent Got from throwing errors for non `2xx / 3xx` response codes.
* Fixed body payload type.

## v6.3.1

### Breaking Changes

* ⚠️ Support for NodeJS 8 has been removed. The minimum version is now NodeJS 10.

### Changes

* Upgraded dependencies (closes [#30](https://github.com/crisp-im/node-crisp-api/issues/30)).

## v6.3.0

### New Features

* Added the new `CrispClient.rebind` method, which requests the RTM API to rebind to newly installed/subscribed websites (depending on the authentication tier).

## v6.2.0

### New Features

* Added the new `CrispClient.website.getVerifyStatusForConversation` method.
* Added the new `CrispClient.website.updateVerifyStatusForConversation` method.

## v6.1.0

### New Features

* Added the new `CrispClient.website.removeMessageInConversation` method.
* Added support for the `message:removed` RTM API event.

## v6.0.0

### Breaking Changes

* ⚠️ Support for NodeJS 6 has been removed. The minimum version is now NodeJS 8.
* ⚠️ The `CrispClient.on` method now returns a `Promise`. Please update your code accordingly. We do recommend that you add error catchers.

### New Features

* The RTM API URL is now dynamically pulled from the REST API, based on the authentication tier. This allows for (much) more efficient message routing at Crisp scale, and offers performance and stability benefits to your integration.

### Bug Fixes

* Fixed an issue where the library would not reconnect to the RTM API when it lost connection with the server.

## v5.3.0

### New Features

* Added the new `CrispClient.plugin.getConnectEndpoints` method.

## v5.2.0

### Changes

* Upgraded Socket.IO from v2 to v4, meaning that `node-crisp-api` is now connecting to the RTM API over EIO protocol version 4 (versus EIO 3 before).

## v5.1.0

### New Features

* Added support for the `session:set_subject` RTM API event.

## v5.0.4

### Changes

* Added a new parameter `mode` to the `CrispClient.website.initiateNewCallSessionForConversation` method.

## v5.0.3

### Changes

* Improved `README.md` references to REST API and RTM API resources.

## v5.0.2

### Changes

* Added a new parameter `data` to the `CrispClient.website.deliverWidgetDataFetchActionForConversation` method.

## v5.0.1

### Changes

* Minor `README.md` title change.

## v5.0.0

### Breaking Changes

* ⚠️ The package has been renamed from `node-crisp-api` to `crisp-api`. Since it is typical of NPM packages to skip the `node-` prefix in their name, we chose to normalize the package name to this community standard. The programmatic API did not change, so you can simply update the package name to the new name in your `package.json` and all imports.

## v4.2.0

### New Features

* Added the new `CrispClient.website.updatePeopleData` method.

## v4.1.1

### Bug Fixes

* Fixed TypeScript types not being picked up correctly.

## v4.1.0

### New Features

* Added TypeScript definitions.

## v4.0.2

### Bug Fixes

* Fixed a typo in the `BucketURL` resource include from its `Bucket` service.

## v4.0.1

### Changes

* The `CrispClient.website.debugExistingBrowsingSession` method has been removed, following the sunset of the LiveDebug feature across our products.

## v4.0.0

### Breaking Changes

**🆘 Major changes follow, that will likely require that you update your integration code. If you want to wait to apply those changes, we recommend that you pin `node-crisp-api` to `3.0.0` or lower in your `package.json`.**

* ⚠️ All resource methods have been nested into their parent category, eg. `website`. So all calls to eg. `CrispClient.websiteConversation` or `CrispClient.websitePeople` become `CrispClient.website`. This makes API calls more readable throughout your code.

## v3.0.0

### Breaking Changes

**🆘 Major changes follow, that will likely require that you update your integration code. If you want to wait to apply those changes, we recommend that you pin `node-crisp-api` to `2.0.0` or lower in your `package.json`.**

* ⚠️ The programmatic interface to `node-crisp-api` has been completely revamped, so that all REST API methods specified in [REST API Reference (V1)](https://docs.crisp.chat/references/rest-api/v1/) are also available in this wrapper. Most method names have been changed as to match their name in the reference. Please check the [README](./README.md) for a full list of available methods.
