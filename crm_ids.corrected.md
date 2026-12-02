# Spectra CRM ids and wiring

Non secret CRM identifiers only. First built and verified live on 29 October 2026, when BreakCold was retired; moved onto the Spectra hub on 9 November 2026; checked against live Underfive and Make by the automatic onboarding run on 12, 13, 16 and 17 November 2026, updated on 18 November 2026 with that run's corrected file plus the reply relay, CJ Digital and reminder changes of 16 to 18 November, and corrected on 30 November 2026 against a live read of every Underfive workspace, webhook and agent and every Make scenario (Clover Marketing added, the retired Pipeline Ledger webhooks gone, the Spectra Acquisition workspace now posting to the hub directly, and the per client Make alerts that are now off), then read live again at 13:20 UTC the same day, when AdHance Agency's new workspace and its SDR Queue webhook were added. Read live again on 1 December 2026 at about 09:20 CAT: every workspace, webhook and Make scenario unchanged; LDC Strategies is now archived in the hub. Read live again on 1 December 2026 at about 13:20 CAT: every workspace, webhook, agent and Make scenario unchanged, except that AdHance Agency's GoHighLevel calendar was connected three times today and every connection landed in the LDC Strategies workspace, not Adhance Agency (see the Adhance Agency row). Read live again on 1 December 2026 at about 15:20 CAT: every workspace, webhook and Make scenario unchanged, except that one of Michael's GoHighLevel connections (6b0ea81c4b811e8a8b9ea1b2) is now filed under Adhance Agency; the other two are still under LDC Strategies. Read live again on 2 December 2026 at about 07:20 CAT: every workspace, webhook, calendar connection and Make scenario unchanged since the 1 December 15:20 read, except that the Shipwright Consulting Group Email agent now reads inactive (changed 1 December 2026 at about 21:12 CAT), and Health has a red path_broken alert for Shipwright since then saying no reply agent is switched on. Read live again on 2 December 2026 at about 09:20 CAT: unchanged since the 07:20 read. Read live again on 2 December 2026 at about 11:20 CAT: every workspace webhook, calendar connection and Make scenario unchanged, with two new agents: AdHance Agency Email (6b0fc6655de0cff354277309) in the Adhance Agency workspace, inactive and on human approval, and Outbound Edge Email (6b0fd5ed5de0cff354321721) in the Outbound Edge workspace, active, while that workspace still has no `SDR Queue` webhook. Read live again on 2 December 2026 at about 13:20 CAT: unchanged since the 11:20 read. If this file and any other note disagree, this file wins, and it only holds if it is updated in the same session as any change.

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
Pipeline scenarios active in Make on 30 November 2026, read live.
| id | Name | Hook id | Does |
| --- | --- | --- | --- |
| 10045732 | SDR Queue (live name in Make: SDR Queue, Underfive to open lead sheet) | 4465293 | Fed by each workspace's `SDR Queue` webhook. Posts each lead event and booking to the hub's ingest endpoints, keyed by the `client` value on the webhook's query string, which the hub resolves to the client. It also still writes to the SDR open lead sheet, which Ndiya keeps running while the SDR workflow settles; never switch that step off unless she asks |
| 10063115 | SDR Queue, sync health watchdog | none (scheduled) | Watches the SDR open lead sheet sync and posts SYSTEM alerts to C0B7SSURDHN |
| 10113458 | SDR, EOD submitted DM to Ndiya | 4493481 | DMs Ndiya when the SDR's end of day is submitted |
| 9497536 | Pipeline, Calendly booking alerts | 4246945 | Calendly booking alerts for Regency, Outbound Edge, Red Cell, Sozo, Zeal (Spectra event type only). Its ledger booked on write is retired |
| 9474483 | Pipeline, SmartLead interested alerts | 4236960 | SmartLead interested alerts, deduped, one route per client tag. Its ledger interested on write is retired. Still on, although the SmartLead shared account expired on 19 November 2026 |
| 9474569 | Pipeline, Instantly interested alert (LDC) | 4236999 | LDC interested alert, Spectra test addresses excluded. Still on although LDC is archived in the hub (was paused 17 November 2026) and the hub is the only sender of interested notices; switch off is Ndiya's call |
| 9528977 | Outbound Edge Calendly | 4260890 | Internal Outbound Edge booking note, no CRM write |

Since 18 November 2026 the hub posts every interested notice itself, for every active and onboarding client, five minutes after the lead lands, unless a notice naming the lead is already in the client channel; if it cannot post or read the channel it raises a red `interest_notice_missed` alert on Health. No Make interested alert is cloned for a new client any more. Updated 20 November 2026: every Instantly client has TWO webhooks to the same hub relay address from `/admin/relay`, both All Campaigns: Reply Received (named Spectra Reply Sync) and Lead Interested (named Spectra Interested Sync). The second lets the hub announce an interested lead within seconds of Instantly marking it, instead of two to three minutes later when Underfive opens its thread. The hub is the only sender of interested notices: never clone or keep a Make interested alert for a client the hub covers, because two senders name the same lead differently (Make by email, the hub by company) and read as duplicates. Where the notice goes is the client record setting "Interested lead notices go to" (client channel, internal, or off). CJ Digital and Gauge Digital have none and need none. (On 17 November Gauge's first interested lead never reached its channel because the per client clone had not been made; that gap is why the hub now does it.)

Since 17 November 2026 the hub also checks every booking itself, and since 19 November it does so about 45 seconds after the booking lands (a five minute run is the backup): it looks in the client facing channel for a notice naming the lead and posts "Booked by Spectra for [client]" if none is there. The Make booking alerts above still run; the hub only fills gaps.

GHL booking clients (`bookingPath` ghl) send every appointment to the hub from their own GHL through a workflow named "Spectra hub, appointment sync" (Appointment Status on each booking calendar, Webhook POST to the hub's `/api/ingest/ghl-appointment?client=<slug>&token=<INGEST_TOKEN>`), so a booking made there reaches the hub in seconds rather than about 20 minutes later through Underfive. Built for Gauge Digital on 19 November 2026 (sub account Gauge Digital Media, both calendars). The hub's hourly check flags any GHL booking client whose bookings arrive without it. The hub passes a GHL appointment on only when it already has that person for that client (an interested lead or an earlier booking, by email or phone), so the client's own bookings on the same calendar (their funnels, ads, referrals) are never counted or announced as Spectra's (Gauge Digital, 20 November 2026: a booking from Joe's own funnel was posted as "Booked by Spectra" before this rule). The address is now the client's booking address on the hub's Reply relay page (`/admin/relay`, the client's own key), not the shared token.

iClosed booking clients (`bookingPath` iclosed) send every call to the hub from a webhook in their own iClosed (Settings, Webhooks), on Call booked, Call rescheduled and Call cancelled, to the client's booking address on `/admin/relay` (`/api/ingest/iclosed`). Added 27 November 2026 after an SDR booking for CJ Digital on Ion's iClosed page never reached the hub. Same rule as GHL: only people the hub already has for that client are counted. CJ Digital: webhook to be added by whoever holds CJ's iClosed login. Until then every CJ call is booked with Book Meeting on the lead's Underfive thread (Underfive is connected to Ion's iClosed, calendar ionprodaus/cj-growth-audit), never straight on the iClosed page; the rule heads CJ's booking notes in the hub.

### Retired, off, do not turn back on
Read live 30 November 2026, every one inactive: 9652484 Red Cell Calendly, 9528957 Regency Calendly, 9634193 NMRK, 9489573, 9507251, 10103844 SDR Queue brief writer (hook 4489427, wrote to the retired sheet), 9875824 Pipeline, Instantly interested alert (Zeal Media) (hook 4398759), 9879995 Pipeline, Instantly interested alert (Hubrig) (hook 4400477), and 10063097 Pipeline, Underfive events to ledger and booking alerts (hook 4472879). Also off and never to be revived: 2592227 Adhance Positive Response to Pipeline Sheet (hook 1231326), a pre hub scenario from AdHance's earlier time with Spectra; AdHance's leads reach the hub only through its SDR Queue webhook. The two interested alerts went off by 24 November 2026 under the 20 November rule that the hub is the only sender of interested notices; 10063097 went off by 30 November 2026, so Hubrig and Shipwright booking notices now come from the hub's own booking check only.

The Google Calendar booking path, scenario 9923022 with hook 4417003, is off with the rest of the BreakCold set.

History: BreakCold was cancelled on 27 October 2026; every BreakCold scenario (9923022, 9507708, 9484929, 9486028, 9486744, 9486752, 9485016) and its Make keychain are off and stay off.

## Hub reply relay
Since 17 November 2026 each Instantly client's workspace has one webhook named `Spectra Reply Sync`, on All Campaigns, event Reply Received, pointing at that client's hub relay address (shown on the hub's `/admin/relay` page; never written anywhere else). The hub forwards a reply to the client's Underfive agent only when Spectra created the campaign on or after the client's `campaignsFrom` day, retries every five minutes and raises `reply_relay_stuck` after fifteen. Never a webhook per campaign, never routing by campaign name, never an Instantly reply webhook straight to Underfive. Live for CJ Digital, Zeal Media and Hubrig Crew Marketing on 17 November 2026, and Gauge Digital the same day. Start days: Zeal Media 28 September 2026, CJ Digital 15 November 2026.

## Underfive
Workspaces, every workspace webhook and every agent's status read live 30 November 2026, and again 2 December 2026 at about 07:20, 09:20, 11:20 and 13:20 CAT. The `SDR Queue` webhook is the one that feeds the hub; its `client` query value is what the hub resolves, and it is recorded here exactly as it is live.
| Workspace (client label) | Workspace id | Agent | SDR Queue webhook id, client value | Pipeline Ledger webhook id (retired) |
| --- | --- | --- | --- | --- |
| LDC Strategies | 6a8bf89cf5678264c4287a9a | LDC Email 6a8bf94cf5678264c4287b4b, inactive. Client paused in the hub 17 November 2026, archived by 1 December 2026. Holds three calendar connections that are not LDC's, all filed here on 1 December 2026: two GoHighLevel connections of AdHance's Michael Young (6b0e92144b811e8a8b951043, 6b0ea3394b811e8a8b9c7ead) and one Google connection for sam@spectraacquisition.com (6b0e69054b811e8a8b7d795e) | 6adf67b7f47c0265bc4661d2, `LDC` | 6ae2af68a67c83630b3fcdda, still enabled, the only one left |
| Zeal Media | 6ab579e5640a1f27d4badef0 | Zeal Media Solutions 6ab9152536e7fd637cc3baef, active, human approval on every reply. Four GoHighLevel trade calendars of Reece's attached | 6adf67b1f47c0265bc466140, `Zeal Media` | none, removed by 30 November 2026, never add one |
| Shipwright Consulting Group | 6ab9104136e7fd637cc394a1 | Shipwright Consulting Group Email 6ab9154236e7fd637cc3bc35, inactive since 1 December 2026 at about 21:12 CAT (was active, human approval), so Shipwright replies get no draft; Health path_broken open for it. Meeting reminders: workflow 6afbf5592a00d9ce62f054cb, live from 18 November 2026 | 6adf67bdf47c0265bc4661fc, `Shipwright` | none, removed by 30 November 2026, never add one |
| Hubrig Crew Marketing | 6ab9104236e7fd637cc394b1 | Hubrig Crew Marketing Email 6ab9155c36e7fd637cc3bd77, active, human approval. Meeting reminders: workflow 6afbf5582a00d9ce62f054b2, live from 18 November 2026 | 6adf67c4f47c0265bc46623b, `Hubrig` | none, removed by 30 November 2026, never add one |
| Spectra Acquisition (Outbound Edge) | 6aaf2fe99f2dd69ea9f78b5b | Spectra Acquisition Email 6a8ba036f5678264c427756c, active. Spectra LinkedIn 6a8f0096d2c24a3e7cf29d40 also sits here, inactive | Named `Spectra hub direct`, not `SDR Queue`: 6b0bf2ccddee7379b2716cc0, `Spectra Acquisition`, posting straight to the hub's Underfive ingest with `sheet=off`, not through the SDR Queue scenario. It replaced `Spectra hub` 6aefd0af837da83785bc3d36 by 30 November 2026 | none, removed by 30 November 2026, never add one |
| CJ Digital | 6af300ba94d3c6ec646f09ca | CJ Digital Email 6afa998b51d9e2e7ee754196, created 16 November 2026, switched on 17 November 2026 on Ndiya's yes, every reply and every meeting on human approval, follow ups configured and off. iClosed calendar connection 6af33a6694d3c6ec6474630f attached, single calendar mode. Slack `#inbox-cj-digital` linked (connection 6afce93d7d43569880805dc1). Reminders left to iClosed | 6af54ceaf150f73dd062da5d, `CJ Digital`, created 12 November 2026 | none, never add one |
| Gauge Digital | 6afb2dd82a00d9ce62d42f2b, created 16 November 2026 | Gauge Digital Email 6afb678e2a00d9ce62e303e6, switched on by Zane 16 November 2026, every reply and every meeting on human approval, follow ups configured and off, Slack connected. GoHighLevel calendar connection 6afb5d1a2a00d9ce62dfb378 (Lead Flow Discovery Session, plumbing and HVAC) attached, single calendar mode; a second connection, 6afb5d7d2a00d9ce62dfd433 (water treatment), is connected and deliberately not attached. No Underfive meeting reminders: the client's own GoHighLevel workflows send them | 6afbe3b42a00d9ce62ee8e4e, `Gauge Digital`, created 17 November 2026 by the automatic onboarding run | none, never add one |
| Clover Marketing | 6b08320cd069a8fe6a789725, created 26 November 2026 | Clover Marketing Email 6b083732d069a8fe6a7eb19d, active | 6b083731d069a8fe6a7eb0f7, `Clover Marketing` | none, never add one |
| Adhance Agency (hub client AdHance Agency, onboarding) | 6b0d468ef169b1e47a39e35d, created 30 November 2026 | AdHance Agency Email 6b0fc6655de0cff354277309, created 2 December 2026 at about 09:19 CAT, inactive (paused), every reply and every meeting on human approval, follow ups off, Slack not connected, email connection Instantly. GoHighLevel calendar connection 6b0ea81c4b811e8a8b9ea1b2 (michael.young96@hotmail.com, GHL calendar srIR9UIncKOnURN9SktF, Booked Consultations Call) attached, single calendar mode; booking path ghl and that booking link on the hub record. Reminders to be built in Michael's GHL, not Underfive (Zane, 30 November call). Michael's two other GoHighLevel connections of the same day (6b0e92144b811e8a8b951043, 6b0ea3394b811e8a8b9c7ead) are still under LDC Strategies 6a8bf89cf5678264c4287a9a; confirm which calendar is the booking calendar | 6b0d5ba1f169b1e47a447a16, `Adhance Agency`, created 30 November 2026 by the automatic onboarding run | none, never add one |
| Outbound Edge (hub client Outbound Edge, paused) | 6b0d86e2f169b1e47a69f8ec, created 30 November 2026 at 16:23 CAT | Outbound Edge Email 6b0fd5ed5de0cff354321721, created 2 December 2026 at about 10:25 CAT, active, human approval, email connection Instantly, Slack connected. GoHighLevel calendar gohighlevel:6YQ5wHkBrnEZNqxnouxN (zane@outboundedge.io, connection 6b0fd55e5de0cff35431c2d2) attached, single calendar mode | none. No webhooks at all, read live 2 December 2026 at about 11:20 and 13:20 CAT, although the agent is now active; until `SDR Queue` (client value `Outbound Edge`) is added, a lead or meeting here never reaches the hub. Add it once Ndiya confirms the hub client (paused) should take these leads | none, never add one |
| Sozo Labs | 6aaf33db9f2dd69ea9f7a96b, not returned by `underfive_list_workspaces` since 16 November 2026. Inactive client | Sozo Labs Email 6ab9150436e7fd637cc3b70f, inactive, filed under no workspace | none, inactive client | none, inactive client |

The agents RegencyFN, Smartlead (6aa8ba351dde28fff71f4526, inactive) and Sozo Labs Email (6ab9150436e7fd637cc3b70f, inactive) belong to no workspace. Underfive lists ten workspaces on 30 November 2026 (read at about 17:20 CAT): Spectra Acquisition, LDC Strategies, Zeal Media, Shipwright Consulting Group, Hubrig Crew Marketing, CJ Digital, Gauge Digital, Clover Marketing, Adhance Agency and Outbound Edge. The Outbound Edge workspace is new since the 15:21 CAT read and holds no agent and no webhook; the hub client Outbound Edge is paused, and Spectra's own pipeline stays in the Spectra Acquisition workspace. The Adhance Agency workspace has an agent since 2 December 2026 (inactive) and its SDR Queue webhook has carried no real lead. The Outbound Edge workspace has an active agent since 2 December 2026 and still no webhook.

Every active client workspace carries a webhook to the SDR Queue scenario with the three events `lead.category_set`, `lead.category_changed` and `meeting.scheduled`; the Spectra Acquisition workspace carries the same three events on `Spectra hub direct` instead. The `Pipeline Ledger` webhooks are retired and only LDC's remains: never add one to a new workspace. The old `Spectra booking intake` webhooks were deleted from Hubrig and Shipwright on 29 October 2026.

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
| not set yet, set at onboarding step 73 | Clover Marketing |
| not set yet, set at onboarding step 73 | Adhance Agency |

Zeal's Spectra Calendly event type: `ee833f53-8a71-4294-aa64-4890e3eab88a`. Zeal campaigns created before its start day are excluded; the list lived in scenarios 9875824 and 10063097 (both off since November 2026), and the hub applies the same start day through `campaignsFrom`.

## Pipeline infrastructure Slack channels
Context only. The record of alerts is `get_health`.
- SYSTEM alert posts: C0B7SSURDHN (renamed `#spectra-internal` on 17 November 2026; it was `#outbound-edge`).
- Booking notes and Slack failures on booking alerts: C0BEC4A0WEQ.

Client alert channels are on each client's hub record (`get_client`).
