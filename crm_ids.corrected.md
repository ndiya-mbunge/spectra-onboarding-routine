# Spectra CRM ids and wiring

Non secret CRM identifiers only. First built and verified live on 29 October 2026, when BreakCold was retired; moved onto the Spectra hub on 9 November 2026; checked against live Underfive and Make by the automatic onboarding run on 12, 13, 16 and 17 November 2026, updated on 18 November 2026 with that run's corrected file plus the reply relay, CJ Digital and reminder changes of 16 to 18 November, corrected on 3 December 2026 (LDC Strategies workspace found deleted), corrected again on 4, 7, 10 and 11 December 2026 from live reads of every workspace, workspace webhook, reply agent and Make scenario, corrected on 14 December 2026 at about 15:20 CAT (Make 10063115, SDR Queue sync health watchdog, found inactive), and corrected on 16 December 2026 at about 13:20 CAT from a live read of every Underfive workspace, every workspace webhook and every Make scenario in team 888326, which found the new Mulberry workspace and its agent, and recorded the `SDR Queue` webhook the automatic onboarding run created on it (reply agents other than Mulberry Email not reread this pass; their detail is as read on 14 December 2026), and corrected on 22 December 2026 at about 15:20 CAT from a live read of every Underfive workspace, workspace webhook, reply agent, attached calendar and meeting reminder workflow, and the Make scenarios in team 888326 (every meeting reminder workflow found switched off). If this file and any other note disagree, this file wins, and it only holds if it is updated in the same session as any change.

Not in this file, by design:
- Hook URLs, relay addresses and any other secret. A Make hook URL or a hub relay address works like a password: refer to it by name and id, and read it where it lives when you need it. Never paste one here.
- Client records, client Slack channel ids and targets. They live in the hub: `list_clients`, `get_client`.
- People, seats and Slack user ids. They live in the hub: `people_and_roles`.

The record of interested, booked, lost, showed and no show is the Spectra hub (`pipeline`), and its alerts are `get_health`.

## Make
- Team 888326, organization 2248499, zone eu2.make.com.
- Slack connection used by every pipeline scenario: 3550475.

### Data stores, retired
| Store | id | Data structure | Status |
| --- | --- | --- | --- |
| Pipeline ledger | 203107 | 651536 | Retired 9 November 2026. Replaced by the hub (`pipeline`, `get_health`). Never read for a figure, never written |
| Pipeline client alerts sent | 203108 | 651537 | Still used by the client alert scenarios so an alert is not sent twice, until they are switched off at the hub migration's step 15. Never a source for a figure. Never written by hand |

The ledger held one row per lead per client, key `Client Label|lead email lowercase`, with set once dates interested_on, booked_on, lost_on and no_show_on. It is history only.

### Live scenarios
Active in Make on 22 December 2026, read live by the automatic onboarding run at about 15:20 CAT, unchanged since 14 December 2026. Since 17 November 2026, 10063097, 9875824 and 9879995 were switched off, and 10063115 was found off on 14 December 2026 and is still off (see the retired list below).
| id | Name | Hook id | Does |
| --- | --- | --- | --- |
| 10045732 | SDR Queue (live name in Make: SDR Queue, Underfive to open lead sheet) | 4465293 | Fed by each workspace's `SDR Queue` webhook. Posts each lead event and booking to the hub's ingest endpoints, keyed by the `client` value on the webhook's query string, which the hub resolves to the client. It also still writes to the SDR open lead sheet, which Ndiya keeps running while the SDR workflow settles; never switch that step off unless she asks |
| 10113458 | SDR, EOD submitted DM to Ndiya | 4493481 | DMs Ndiya when the SDR's end of day is submitted |
| 9497536 | Pipeline, Calendly booking alerts | 4246945 | Calendly booking alerts for Regency, Outbound Edge, Red Cell, Sozo, Zeal (Spectra event type only). Its ledger booked on write is retired |
| 9474483 | Pipeline, SmartLead interested alerts | 4236960 | SmartLead interested alerts, deduped, one route per client tag. Its ledger interested on write is retired |
| 9474569 | Pipeline, Instantly interested alert (LDC) | 4236999 | LDC interested alert, Spectra test addresses excluded. Still active on 22 December 2026 although LDC is paused in the hub and its Underfive workspace is deleted. Switching it off is Ndiya's decision |
| 9528977 | Outbound Edge Calendly | 4260890 | Internal Outbound Edge booking note, no CRM write |

Other active scenarios in team 888326 that are not part of the CRM pipeline, listed so a reader does not mistake them for gaps: 9782730 Anvil, Campaign Completed Notification; 9793657 Instantly Leads To CSV; 9793643 Instantly v2 Passthrough; 9943494 Onboarding, Instantly call for a client (key held in data store, never returned); 9466772 Outbound Edge, Intake alert; 9467499 Outbound Edge, Paid to client channel.

Since 18 November 2026 the hub posts every interested notice itself, for every active and onboarding client, five minutes after the lead lands, unless a notice naming the lead is already in the client channel; if it cannot post or read the channel it raises a red `interest_notice_missed` alert on Health. No Make interested alert is cloned for a new client any more. Updated 20 November 2026: every Instantly client has TWO webhooks to the same hub relay address from `/admin/relay`, both All Campaigns: Reply Received (named Spectra Reply Sync) and Lead Interested (named Spectra Interested Sync). The second lets the hub announce an interested lead within seconds of Instantly marking it, instead of two to three minutes later when Underfive opens its thread. The hub is the only sender of interested notices: never clone or keep a Make interested alert for a client the hub covers, because two senders name the same lead differently (Make by email, the hub by company) and read as duplicates. Where the notice goes is the client record setting "Interested lead notices go to" (client channel, internal, or off). CJ Digital and Gauge Digital have none and need none. (On 17 November Gauge's first interested lead never reached its channel because the per client clone had not been made; that gap is why the hub now does it.)

Since 17 November 2026 the hub also checks every booking itself, and since 19 November it does so about 45 seconds after the booking lands (a five minute run is the backup): it looks in the client facing channel for a notice naming the lead and posts "Booked by Spectra for [client]" if none is there. The Make booking alerts above still run; the hub only fills gaps.

GHL booking clients (`bookingPath` ghl) send every appointment to the hub from their own GHL through a workflow named "Spectra hub, appointment sync" (Appointment Status on each booking calendar, Webhook POST to the hub's `/api/ingest/ghl-appointment?client=<slug>&token=<INGEST_TOKEN>`), so a booking made there reaches the hub in seconds rather than about 20 minutes later through Underfive. Built for Gauge Digital on 19 November 2026 (sub account Gauge Digital Media, both calendars). The hub's hourly check flags any GHL booking client whose bookings arrive without it. The hub passes a GHL appointment on only when it already has that person for that client (an interested lead or an earlier booking, by email or phone), so the client's own bookings on the same calendar (their funnels, ads, referrals) are never counted or announced as Spectra's (Gauge Digital, 20 November 2026: a booking from Joe's own funnel was posted as "Booked by Spectra" before this rule). The address is now the client's booking address on the hub's Reply relay page (`/admin/relay`, the client's own key), not the shared token.

iClosed booking clients (`bookingPath` iclosed) send every call to the hub from a webhook in their own iClosed (Settings, Webhooks), on Call booked, Call rescheduled and Call cancelled, to the client's booking address on `/admin/relay` (`/api/ingest/iclosed`). Added 27 November 2026 after an SDR booking for CJ Digital on Ion's iClosed page never reached the hub. Same rule as GHL: only people the hub already has for that client are counted. CJ Digital: webhook to be added by whoever holds CJ's iClosed login. Until then every CJ call is booked with Book Meeting on the lead's Underfive thread (Underfive is connected to Ion's iClosed, calendar ionprodaus/cj-growth-audit), never straight on the iClosed page; the rule heads CJ's booking notes in the hub.

### Retired, off, do not turn back on
Read live 3 December 2026, every one inactive: 9652484 Red Cell Calendly, 9528957 Regency Calendly, 9634193 NMRK, 9489573, 9507251, 10103844 SDR Queue brief writer (hook 4489427, wrote to the retired sheet). Also inactive on 3 December 2026, switched off after 17 November 2026: 10063097 Pipeline, Underfive events to ledger and booking alerts (hook 4472879), so Hubrig and Shipwright booking notices now come from the hub alone; 9875824 Pipeline, Instantly interested alert (Zeal Media) (hook 4398759) and 9879995 Pipeline, Instantly interested alert (Hubrig) (hook 4400477), consistent with the hub being the only sender of interested notices. Zeal's pre Spectra campaign exclusions stay in those two scenarios as history; the live rule is `campaignsFrom` and `excludedCampaigns` on the hub record.

Found inactive on 14 December 2026 at about 15:20 CAT and still inactive on 22 December 2026: 10063115 SDR Queue, sync health watchdog (scheduled, no hook). It watched the SDR open lead sheet sync and posted SYSTEM alerts to C0B7SSURDHN, so nothing now watches that sync from Make; the hub's own nightly Underfive check (`get_health`) still raises missing leads and bookings. Confirm with Ndiya whether it was switched off on purpose before it is listed as retired for good.

The Google Calendar booking path, scenario 9923022 with hook 4417003, is off with the rest of the BreakCold set. Hubrig and Shipwright booking alerts ran from 10063097 until it was switched off; the hub now posts them.

History: BreakCold was cancelled on 27 October 2026; every BreakCold scenario (9923022, 9507708, 9484929, 9486028, 9486744, 9486752, 9485016) and its Make keychain are off and stay off.

## Hub reply relay
Since 17 November 2026 each Instantly client's workspace has one webhook named `Spectra Reply Sync`, on All Campaigns, event Reply Received, pointing at that client's hub relay address (shown on the hub's `/admin/relay` page; never written anywhere else). The hub forwards a reply to the client's Underfive agent only when Spectra created the campaign on or after the client's `campaignsFrom` day, retries every five minutes and raises `reply_relay_stuck` after fifteen. Never a webhook per campaign, never routing by campaign name, never an Instantly reply webhook straight to Underfive. Live for CJ Digital, Zeal Media and Hubrig Crew Marketing on 17 November 2026, and Gauge Digital the same day. Start days: Zeal Media 28 September 2026, CJ Digital 15 November 2026. On 22 December 2026 Health (`path_broken`) reports that the relay webhooks are missing from the Instantly workspaces of Zeal Media, Hubrig Crew Marketing, Shipwright Consulting Group, Spectra, Gauge Digital, CJ Digital, Clover Marketing and AdHance Agency. This run could not read the Instantly webhook lists itself, so check them in Instantly and remove this sentence once Health clears.

## Underfive
Workspaces, every workspace webhook, every reply agent's status and attached calendars, and every meeting reminder workflow read live 22 December 2026 at about 15:20 CAT by the automatic onboarding run. The `SDR Queue` webhook is the one that feeds the hub; its `client` query value is what the hub resolves, and it is recorded here exactly as it is live.
| Workspace (client label) | Workspace id | Agent | SDR Queue (or hub direct) webhook id, client value | Pipeline Ledger webhook id (retired) |
| --- | --- | --- | --- | --- |
| LDC Strategies | 6a8bf89cf5678264c4287a9a, deleted in Underfive between about 07:20 and 09:20 CAT on 3 December 2026 (not returned by `underfive_list_workspaces`). Client paused in the hub. Its reminder workflow 6adf32ddf47c0265bc40f405 is off | LDC Email 6a8bf94cf5678264c4287b4b, inactive, still exists in Underfive under no workspace | none, 6adf67b7f47c0265bc4661d2 (`LDC`) gone with the workspace | none, 6ae2af68a67c83630b3fcdda gone with the workspace |
| Zeal Media | 6ab579e5640a1f27d4badef0 | Zeal Media Solutions 6ab9152536e7fd637cc3baef, active, human approval on every reply. Multi calendar mode with four GoHighLevel trade calendars attached (Decks, Flooring, Screen Rooms, Tree Service), closer Isaiah from 3 December 2026. Meeting reminders: workflow 6adf362af47c0265bc411083, switched off, last edited 12 December 2026 | 6adf67b1f47c0265bc466140, `Zeal Media` | none, deleted after 17 November 2026 |
| Shipwright Consulting Group | 6ab9104136e7fd637cc394a1 | Shipwright Consulting Group Email 6ab9154236e7fd637cc3bc35, inactive since about 21:12 CAT on 1 December 2026 (Health raised path_broken), still inactive on 22 December 2026; human approval when on. Health path_broken reopened 9 December 2026: 33 interested leads in two weeks and no booking in the hub. Google calendar of Asa's attached, single calendar mode. Meeting reminders: workflow 6afbf5592a00d9ce62f054cb, created 17 November 2026, switched off when read on 22 December 2026, last edited 2 December 2026 | 6adf67bdf47c0265bc4661fc, `Shipwright` | none, deleted after 17 November 2026 |
| Hubrig Crew Marketing | 6ab9104236e7fd637cc394b1 | Hubrig Crew Marketing Email 6ab9155c36e7fd637cc3bd77, active, human approval. Meeting reminders: workflow 6afbf5582a00d9ce62f054b2, created 17 November 2026, switched off when read on 22 December 2026, last edited 14 December 2026 | 6adf67c4f47c0265bc46623b, `Hubrig` | none, deleted after 17 November 2026 |
| Spectra Acquisition (Outbound Edge) | 6aaf2fe99f2dd69ea9f78b5b | Spectra Acquisition Email 6a8ba036f5678264c427756c, active. GoHighLevel calendar connection 6b0d9572f169b1e47a788920, single calendar mode, one calendar gohighlevel:PLBMoMPUM9g9sdO3NhVa under Zane's Spectra login. Meeting reminders: workflow 6adf3ec1f47c0265bc418f58, filed under no workspace, switched off, last edited 14 December 2026. Spectra LinkedIn 6a8f0096d2c24a3e7cf29d40 also sits here, inactive | Named `Spectra hub direct`, not `SDR Queue`: 6b0bf2ccddee7379b2716cc0, `Spectra Acquisition`, posts straight to the hub's Underfive ingest with `sheet=off` (replaced 6aefd0af837da83785bc3d36, which no longer exists) | none, deleted after 17 November 2026 |
| CJ Digital | 6af300ba94d3c6ec646f09ca | CJ Digital Email 6afa998b51d9e2e7ee754196, created 16 November 2026, switched on 17 November 2026 on Ndiya's yes, every reply and every meeting on human approval, follow ups configured and off. iClosed calendar connection 6af33a6694d3c6ec6474630f attached, single calendar mode. Slack `#inbox-cj-digital` linked (connection 6afce93d7d43569880805dc1). Reminders left to iClosed | 6af54ceaf150f73dd062da5d, `CJ Digital`, created 12 November 2026 | none, never add one |
| Gauge Digital | 6afb2dd82a00d9ce62d42f2b, created 16 November 2026 | Gauge Digital Email 6afb678e2a00d9ce62e303e6, switched on by Zane 16 November 2026, every reply and every meeting on human approval, follow ups configured and off, Slack connected. GoHighLevel calendar connection 6afb5d1a2a00d9ce62dfb378. Since 17 November 2026 it changed to multi calendar mode: read 22 December 2026, two GoHighLevel calendars are active, gohighlevel:OZHgWkK6KVv96Y6FtUFj (Joe's main calendar, Lead Flow Discovery Session, plumbing and HVAC) and gohighlevel:wr2VgF1vC5A1JuuqhkPb (Water Treatment Industry Pipeline Strategy Session Calendar). Both are intended: the hub booking notes of 6 December 2026 route leads between them by niche. No Underfive meeting reminders: the client's own GoHighLevel workflows send them | 6afbe3b42a00d9ce62ee8e4e, `Gauge Digital`, created 17 November 2026 by the automatic onboarding run | none, never add one |
| Clover Marketing | 6b08320cd069a8fe6a789725, created 26 November 2026 | Clover Marketing Email 6b083732d069a8fe6a7eb19d, active, approval mode from 27 November 2026. Calendar connection 6b16d2277b446fc9571dbe66, single calendar mode, one GoHighLevel calendar gohighlevel:UQF5QOnlppDqvWU2oith, Orcrest Free Trial Call. Intended: confirmed by Zane on 3 December 2026 per the hub booking notes. No Underfive meeting reminder workflow | 6b083731d069a8fe6a7eb0f7, `Clover Marketing` | none, never add one |
| Adhance Agency | 6b0d468ef169b1e47a39e35d, created 30 November 2026 | AdHance Agency Email 6b0fc6655de0cff354277309, active since 3 December 2026, approval mode, GHL calendar Booked Consultations Call attached. No Underfive meeting reminder workflow | 6b0d5ba1f169b1e47a447a16, `Adhance Agency` | none, never add one |
| Outbound Edge | 6b0d86e2f169b1e47a69f8ec, created 30 November 2026 | Outbound Edge Email 6b0fd5ed5de0cff354321721, active from about 10:25 CAT on 2 December 2026, inactive on 11 December 2026 at about 11:20 CAT and still inactive on 22 December 2026, so replies in this workspace get no draft; Health path_broken lists it. GoHighLevel calendar connection 6b0fd55e5de0cff35431c2d2; on 22 December 2026 it is in multi calendar mode with two GoHighLevel calendars active, gohighlevel:6YQ5wHkBrnEZNqxnouxN (Zane's Outbound Edge calendar) and gohighlevel:hFVYiPg4KRg3SHPc2zuF (Strategy call with Matt). Health path_broken open since 2 December 2026 (no platform key in the hub, no client channel on the record, no GHL appointment feed) | Named `Spectra hub direct`, not `SDR Queue`: 6b10939a763a504a10fbac0f, `outbound-edge` (the hub slug), posts straight to the hub's Underfive ingest with `sheet=off` | none, never add one |
| Mulberry | 6b22705e67e24d8c7a36ea3c, created 16 December 2026 at about 13:05 CAT (onboarding client, on the hub record as underfiveWorkspace Mulberry) | Mulberry Email 6b22730c67e24d8c7a38f78f, created 16 December 2026, still inactive on 22 December 2026 (build in progress), human approval, Instantly email connection 6b2272a967e24d8c7a38b6b2 connected, no calendar connected yet, Slack connection 6b22737667e24d8c7a39aa3c, follow ups configured and off. No meeting reminders yet | 6b2273e567e24d8c7a3a408f, `Mulberry`, created 16 December 2026 by the automatic onboarding run (step 72b) | none, never add one |
| Sozo Labs | 6aaf33db9f2dd69ea9f7a96b, not returned by `underfive_list_workspaces` since 16 November 2026. Inactive client | Sozo Labs Email 6ab9150436e7fd637cc3b70f, inactive, filed under no workspace | none, inactive client | none, inactive client |

The agents RegencyFN, Smartlead (6aa8ba351dde28fff71f4526, inactive), Sozo Labs Email (6ab9150436e7fd637cc3b70f, inactive) and, since 3 December 2026, LDC Email (6a8bf94cf5678264c4287b4b, inactive) belong to no workspace. On 22 December 2026 `underfive_list_inbox_managers` returns eleven agents: the ten in the workspaces above plus LDC Email. Underfive lists ten workspaces on 22 December 2026: Spectra Acquisition, Zeal Media, Shipwright Consulting Group, Hubrig Crew Marketing, CJ Digital, Gauge Digital, Clover Marketing, Adhance Agency, Outbound Edge and Mulberry. No workspace exists yet for the onboarding client Traffik Digital.

Meeting reminders: on 22 December 2026 all seven reminder workflows in Underfive are switched off (LDC, Spectra, Zeal Media, Hubrig, Shipwright, and the two old replaced ones, 6adf3745f47c0265bc4127a5 Hubrig and 6adf36b3f47c0265bc41237e Shipwright), so Underfive sends no reminder for any client. Ndiya to confirm this was intended.

Every active client workspace carries a webhook with the three events `lead.category_set`, `lead.category_changed` and `meeting.scheduled`: `SDR Queue` to the SDR Queue scenario, except Spectra Acquisition and Outbound Edge, whose `Spectra hub direct` webhook posts straight to the hub. The `Pipeline Ledger` webhooks are retired and none is left; never add one to a new workspace. The old `Spectra booking intake` webhooks were deleted from Hubrig and Shipwright on 29 October 2026.

The hub client record holds each client's Underfive workspace name and id (`underfiveWorkspace`, `underfiveWorkspaceId`). Where the hub and this table disagree, check Underfive live (`underfive_list_workspaces`) and correct whichever is wrong.

## Client labels and tags
The client label is the Underfive workspace name. The platform tag is the route key in the alert scenarios and the hub record's `platformTag`.
| Platform tag | Client label |
| --- | --- |
| regency | Regency |
| redcell | Red Cell Therapy |
| oe, outboundedge | Spectra Acquisition |
| sozo, sozo_labs | Sozo Labs |
| anvil, anvil_partners | Anvil Partners |
| shipwright | Shipwright Consulting Group |
| zeal, zeal_media | Zeal Media |
| hubrig | Hubrig Crew Marketing |
| ldc | LDC Strategies |
| nmrk | NMRK (Newmark), archived |
| not set yet, set at onboarding step 73 | CJ Digital |
| not set yet, set at onboarding step 73 | Gauge Digital |
| not set yet on the hub record | Clover Marketing |
| not set yet on the hub record | Adhance Agency |
| not set yet on the hub record | Outbound Edge |
| not set yet, set at onboarding step 73 | Mulberry |
| not set yet, set at onboarding step 73 | Traffik Digital |

Zeal's Spectra Calendly event type: `ee833f53-8a71-4294-aa64-4890e3eab88a`. Zeal campaigns created before its start day are excluded; the list was kept in scenarios 9875824 and 10063097, both now off, and the hub applies the same start day through `campaignsFrom`.

## Pipeline infrastructure Slack channels
Context only. The record of alerts is `get_health`.
- SYSTEM alert posts: C0B7SSURDHN (renamed `#spectra-internal` on 17 November 2026; it was `#outbound-edge`).
- Booking notes and Slack failures on booking alerts: C0BEC4A0WEQ.

Client alert channels are on each client's hub record (`get_client`).
