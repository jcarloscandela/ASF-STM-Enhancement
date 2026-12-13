# trade-offer-handoff

## Purpose

Guarantees the scan-to-tradeoffer handoff fills the Steam trade offer on both sides for bulk and per-badge flows, and fails loudly instead of rendering an empty offer.

## Requirements

### Requirement: Bulk trade URL selects every matchable trade

The system SHALL build the "Offer a trade for all" URL as the partner base URL plus `source=asfstm` and `match=all`, and the offer page SHALL resolve `match=all` to every appid in the persisted filter that also has a match entry for the resolved partner.

#### Scenario: match=all fills both sides

- **WHEN** the user opens `.../tradeoffer/new/?partner=<id>&token=<t>&source=asfstm&match=all` with persisted matches for that partner
- **THEN** every matchable appid contributes its send cards to the user's side and its receive cards to the partner side

### Requirement: Per-badge trade URL selects exactly that badge

The system SHALL build each per-badge "Offer a trade" URL as the partner base URL plus `source=asfstm` and `match=<appid>`, and the offer page SHALL resolve it to exactly that appid's send/receive cards.

#### Scenario: match=appid fills that badge only

- **WHEN** the user opens the offer URL with `match=<appid>`
- **THEN** only that badge's send cards and receive cards are selected, and no other badge's cards are added

### Requirement: Partner key resolution covers bot and friend modes

The system SHALL persist matches under the truncated partner key and resolve the offer-page `partner` URL param against both the raw value and its truncated form, so bot mode (truncated id in URL) and friend mode (full SteamID in URL) both find their matches.

#### Scenario: Friend-mode full SteamID resolves

- **WHEN** the offer URL carries the full SteamID while matches are keyed by truncated id
- **THEN** the match entry is found and cards are selected

#### Scenario: Unknown partner aborts loudly

- **WHEN** no match entry exists for either key form
- **THEN** the offer flow aborts with a visible error instead of an empty offer

### Requirement: Card-name ids always decode to selectable names

The system SHALL persist the card-name table alongside matches before saving params, and the offer page SHALL decode every send/receive card id to a market-hash name; unknown ids are skipped with a debug log, and a fully-unresolvable selection aborts loudly.

#### Scenario: Empty Cards aborts loudly

- **WHEN** filter/matches resolve but zero card names result
- **THEN** the flow throws "nothing to add, exiting" with a visible dialog and selects nothing silently

### Requirement: Live-inventory shortfall names the missing cards

The system SHALL report, in the visible failure dialog and the debug log, each requested card the live trade inventory could not supply, naming the side, the market-hash name, and the reason the copy could not be supplied: `absent` when no pool item carries the name, `unselectable` when copies are present but every unconsumed copy is trade-held or otherwise untradable, and `exhausted` when tradable copies existed but earlier occurrences of the same offer already consumed them all.

#### Scenario: Missing user-side cards are named

- **WHEN** the user's live inventory cannot supply every requested send card
- **THEN** the dialog lists each unsupplied send-card name with its absent-vs-unselectable-vs-exhausted reason instead of only naming the Params storage key

#### Scenario: Missing partner-side cards are named

- **WHEN** the partner's live inventory cannot supply every requested receive card
- **THEN** the dialog lists each unsupplied receive-card name with its absent-vs-unselectable-vs-exhausted reason

#### Scenario: Exhausted second occurrence is not reported as held

- **WHEN** the user requests two copies of 252010-Geist and the live pool holds one tradable copy that the first occurrence consumes
- **THEN** the second occurrence is reported as `exhausted` (with requested, pool-tradable, and already-allocated counts), never as `present but not tradable right now`

### Requirement: Offer moves require match, filter, and balanced cards

The system SHALL require `match`, a non-empty filter, and non-empty balanced `Cards[2]` (equal counts both sides) before planning any trade-offer moves.

#### Scenario: URL params testable

- **WHEN** a tester varies `partner`, `token`, `source`, or `match` in the offer URL
- **THEN** `partner` selects the match entry, `match` selects all vs one badge, `source=asfstm` gates the auto-fill, and `token` passes through to Steam untouched

### Requirement: Handoff violations surface with params for diagnosis

The system SHALL surface handoff-data violations (`missing url parameter`, `invalid url parameter`, `no matches with this partner`, `Different items amount`, `nothing to add`) in a visible dialog naming the failed stage as trade setup, the partner-key candidates tried, the resolved appid filter, per-appid match presence, skipped card-id count, and `Cards[2]` counts, plus localStorage key `TempAsfStm.ASF.STM.Params` (`matches`/`filter`/`cardNames`) for diagnosis.

#### Scenario: No silent empty offer

- **WHEN** any precondition fails (missing match param, empty selection, unbalanced sides)
- **THEN** a visible error names the cause and the storage key, and no partial silent selection is left

### Requirement: Live-inventory shortfalls surface separately with zero moves

Live-inventory shortfalls SHALL surface in a separate visible dialog that names the unsupplied cards per the live-inventory shortfall requirement and SHALL NOT blame the Params key. The offer page SHALL move no item into the trade while any requested card is unsupplied, so a failed offer is left empty rather than partial. Every handoff-data dialog SHALL state explicitly that no items were added.

#### Scenario: Balanced handoff with short inventory leaves an empty offer

- **WHEN** the handoff resolves balanced `Cards[2]` but the live inventory cannot supply every requested card
- **THEN** the flow aborts with a dialog naming each unsupplied card and moves zero items, instead of a partial offer followed by "Cards missing"

### Requirement: Empty-offer abort names its stage and cause

The system SHALL, whenever the trade-offer flow aborts with zero items selected on both sides, surface a visible dialog that names the failed stage (`trade setup` for handoff-data resolution vs `live inventory` for selection) and states explicitly that no items were added.

#### Scenario: Handoff-data empty names keys tried and counts

- **WHEN** handoff resolution yields zero selectable cards (`missing url parameter`, `invalid url parameter`, `no matches with this partner`, `nothing to add, exiting`, or unbalanced `Different items amount`)
- **THEN** the dialog and debug log include the partner-key candidates tried, the resolved appid filter, how many filter appids had a match entry, how many stored card ids were skipped as unknown, and the resulting `Cards[2]` counts, alongside the existing `TempAsfStm.ASF.STM.Params` (`matches`/`filter`/`cardNames`) pointer.

#### Scenario: Live-inventory empty names per-card shortfalls

- **WHEN** handoff resolution succeeds with balanced non-empty `Cards[2]` but the live inventory cannot supply every requested card
- **THEN** the dialog lists each unsupplied card with side and absent-vs-unselectable-vs-exhausted reason, states that zero items were moved, and does not blame the Params key.

#### Scenario: Zero moves preserved on every abort

- **WHEN** any abort above fires (handoff-data, live-inventory shortfall, slot-count mismatch, or non-1:1 type veto)
- **THEN** no item is moved into the trade on either side, so a failed offer is left empty rather than partial.

### Requirement: Offer planning filters to currently-tradable copies

The system SHALL, when planning the trade-offer moves for each requested card name, apply the same currently-tradable verdict as the scan (trade-state flag allows trading AND no future `Tradable After` hold, with unparseable dates failing open to the flag verdict), and SHALL filter the live-inventory pool to currently-tradable copies before applying any ordering.

#### Scenario: Mixed held/tradable copies still fill the offer

- **WHEN** the user requests one copy of card A and the live offer pool holds three copies of A with two trade-held and one currently tradable
- **THEN** the planner selects the tradable copy, records no shortfall for that occurrence, and the offer proceeds

#### Scenario: Tradable copy with the lowest id still fills the offer under SORT

- **WHEN** the user requests one copy of card A and the pool holds two trade-held copies with higher ids and one currently-tradable copy with the lowest id
- **THEN** the planner selects the tradable copy, records no shortfall, and no held copy is moved

#### Scenario: Tradable copy with the lowest id still fills the offer under RANDOM

- **WHEN** the user requests one copy of card A and the pool holds two trade-held copies plus one currently-tradable copy, with RANDOM ordering
- **THEN** the random pick is drawn from tradable copies only, the tradable copy is selected, and no held copy is moved

#### Scenario: Reported 3-copy repro fills the single swap

- **WHEN** the user requests one copy of 72850-Troll (or any Card A) and the live pool holds three copies of that name with two temporally blocked and one currently tradable, requesting one swap (A for B)
- **THEN** the planner selects the tradable copy, records no shortfall, and the offer proceeds instead of aborting with `present but not tradable right now`

### Requirement: Offer planning consumes one tradable copy per occurrence

The planner SHALL consume one tradable copy per requested occurrence in request order (SORT: highest tradable id first; RANDOM: random index among tradable copies only), SHALL never move a held copy when a tradable copy of the same name exists, and SHALL report a shortfall only when zero unconsumed tradable copies remain for that occurrence.

#### Scenario: Fully-held name shortfalls with held reason

- **WHEN** every pool copy of a requested name is trade-held, so no tradable copy was ever available to this offer
- **THEN** the planner records one `unselectable` shortfall for that occurrence (present but not tradable right now) and contributes zero moves for it

#### Scenario: Absent name shortfalls with absent reason

- **WHEN** no pool item carries a requested name at all
- **THEN** the planner records one `absent` shortfall for that occurrence

### Requirement: Consumed copies exhaust later occurrences

An occurrence that finds no remaining copy only because earlier occurrences of the same offer consumed them all SHALL be recorded as `exhausted`, not `unselectable`.

#### Scenario: Twice-requested single copy exhausts the second occurrence

- **WHEN** the user requests two copies of one card name and the live pool holds exactly one tradable copy of it
- **THEN** the first occurrence consumes that copy with no shortfall, and the second occurrence is recorded as `exhausted` with zero moves

### Requirement: Offer retry attempts each present copy in turn

The system SHALL, when a requested card name is present in the live trade inventory but no copy passes the metadata tradability verdict, attempt each present copy against the live trade in turn and keep only the copies the trade accepts, recording a shortfall only for requested occurrences no present copy could fill.

#### Scenario: Metadata-held copy that Steam accepts still fills the offer

- **WHEN** the user requests one copy of card A, the pool holds three copies judged unselectable by metadata, and the live trade accepts the second copy attempted
- **THEN** that copy is kept in the offer, no shortfall is recorded for the occurrence, and the offer proceeds

#### Scenario: Copies Steam truly rejects still abort loudly

- **WHEN** no present copy of a requested name is accepted by the live trade
- **THEN** one `unselectable` shortfall is recorded for that occurrence and the offer aborts with zero items moved, as before

### Requirement: Failed retries leave zero net moves

The retry SHALL skip copies already consumed by the metadata plan, SHALL remove every trial move when any occurrence remains unfilled so a failed retry leaves zero net moves, and SHALL never leave a held copy in the trade when the trade rejects it.

#### Scenario: Failed retry removes its trial moves

- **WHEN** the retry keeps some copies but at least one requested occurrence remains unfilled
- **THEN** every trial-kept copy is removed again so the offer is left empty rather than partial

### Requirement: Unselectable shortfalls carry per-copy diagnostics

The system SHALL attach to every `unselectable` shortfall the diagnostic facts needed to explain the divergence: how many pool copies carried the name, which `tradable` flag values were seen, any parsed `Tradable After` hold dates, and the scan-time tradable count for that card when available.

#### Scenario: Next occurrence is diagnosable from the log

- **WHEN** an `unselectable` shortfall is recorded for a card the scan counted as tradable
- **THEN** the debug log shows per-copy flag values, parsed hold dates, and the scan-time tradable count, identifying whether the pool, the verdict, or a stale scan diverged

### Requirement: Exhausted shortfalls carry occurrence diagnostics

Every `exhausted` shortfall SHALL instead carry occurrence-aware facts: the occurrence index within the request order, how many tradable pool copies existed, and how many this offer already allocated. The debug log SHALL always carry the full record; the visible dialog SHALL keep naming side, card, and reason plus rescan guidance.

#### Scenario: Exhausted occurrence is diagnosable from the log

- **WHEN** an `exhausted` shortfall is recorded for the second requested copy of a single-copy pool card
- **THEN** the debug log shows the occurrence index, the tradable pool-copy count, and the already-allocated count, identifying the double request rather than a hold

### Requirement: Offer planning waits for complete live inventories

The system SHALL NOT plan trade-offer moves until both sides' live trade inventories are fully loaded, and SHALL treat a partially loaded inventory as not-ready (continuing to poll) rather than planning against an incomplete pool that would manufacture exhaustion shortfalls for copies present on unloaded pages.

#### Scenario: Partial inventory delays planning instead of shortfalling

- **WHEN** the offer page opens with one side's trade inventory still loading further pages
- **THEN** no selection is planned and no shortfall is recorded until both inventories report fully loaded, after which planning proceeds against the complete pools
