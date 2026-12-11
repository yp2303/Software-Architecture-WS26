# GOSPL Domain Model Specification (Volere Template)

**Project:** GOSPL – Shareholder Governance Platform  
**Specification Style:** [Volere](https://www.volere.org/templates/) Requirements Shell (Section 7 *Relevant Facts & Assumptions* / Data Dictionary) with verifiable *fit criteria*  
**Modeling Notation:** UML 2.5 Class Diagram (conceptual domain model)  
**Source of Truth:** `MASTER-ARCHITECTURAL-CHANGES.xlsx`, sheets **07 (Domain Model)** and **08 (Domain Relationships)**  
**Rendered Diagram:** [`domain-model.png`](./domain-model.png)  

---

## Diagram Overview

![GOSPL Domain Model](./domain-model.png)

### Visual Reading Guide (UML Notation)
* **Class Color Coding:**

  | Color | Meaning | Count |
  |---|---|---|
  | Light blue (`#DAE8FC`) | Unchanged class | 13 |
  | Light yellow (`#FFF2CC`) | Class revised (attributes and/or multiplicities changed) | 12 |
  | Light green (`#D5E8D4`) | New class | 24 |
  | Dashed grey outline | On hold (`CR-DM-001`), shown unchanged | 1 |

* **Line Types:**
  * **Black solid line:** Existing association.
  * **Orange solid line:** Existing association with a revised multiplicity.
  * **Green solid line:** New association (navigability not specified).
  * **Dashed line:** Dependency or "records" trace (for example `AuditEntry ⇢ VoteInstruction`).
  * **Hollow triangle:** Generalization (inheritance).
* **Annotation Conventions:**
  * **`†`:** The attribute name was derived from change-request wording. The workbook gives the concept but not an identifier, so the name **must be confirmed**.
  * **`/name`:** A derived attribute (for example `Proposal./title` is derived from the current `ProposalVersion`).
  * **`{…}`:** A constraint stated in the workbook (see [Section 5](#5-domain-constraints--invariants)).
  * **Red `?`:** A multiplicity that is still unresolved in the workbook and needs human review.

---

## 1. Volere Project Drivers & Specification Conventions

### 1.1 Purpose of the Domain Model
The domain model is the shared vocabulary of the GOSPL platform. It records the business entities, their information content and their relationships, independent of any implementation technology. It operationalizes the **informational dimension** of the goal model (`G0`–`G7`): every `DM-*` entity named in a goal-model fit criterion (for example `DM-RecordDateSnapshot`, `DM-AuthorizationNotification`, `DM-ResultVerificationRecord`) is specified here.

The current revision extends the original voting core (Party, Shareholder, Proxy, Ballot, Resolution, Veto, Audit) with:
* **Version-exact governance records:** `ProxyVersion`, `ProposalVersion`, `VotingConditionSet`, `VotingConfiguration`.
* **External shareholder information exchange and reconciliation:** `S08-C01`.
* **Independent verification and formal result establishment:** `S07-C01`.
* **Compliance review, procedural assessment and compliance-issue tracking:** `S06-C01`–`C03`.
* **Operational exception management:** `S05-C05`.
* **Authorization-change notifications:** `S03-C03`.

### 1.2 Volere Shell Conventions

| Volere Attribute | Convention in This Specification |
|---|---|
| **ID** | `DM-<ClassName>`, identical to the references used in the goal model and use cases (for example `DM-VotingSession`). |
| **Status** | `Unchanged`, `Revised`, `New` or `On hold`, matching the diagram color coding. |
| **Description** | Clear, implementation-neutral statement of what the entity represents inside the `GOSPL Platform` boundary. |
| **Attributes** | Conceptual attributes as listed in sheet 07. Attributes marked `†` need identifier confirmation. |
| **Rationale & Trace** | Goal-model tasks/goals (`Gx`, `Tx.y`, `R3.1`), stakeholder concerns (`S01`–`S10`) and use cases (`UC-01`–`UC-55`) that motivate the entity. |
| **Fit Criterion** | Verifiable acceptance condition on the entity's integrity, versioning, authority or access rules. |

### 1.3 Domain Packages
For readability, the 50 classes are grouped into eight conceptual packages. These packages are a documentation aid only and are not drawn in the diagram.

| # | Package | Classes | Primary Goals |
|---|---|---|---|
| A | Parties & Governance Bodies | 10 | `G0`, `G5`, `G7` |
| B | Share Register, Shareholder Information & Entitlement | 7 | `G3` |
| C | Delegation, Instructions & Notifications | 6 | `G1.2`, `G2` |
| D | Proposals & Proposal Compliance | 5 | `G6` |
| E | Meeting, Voting Conditions & Sessions | 8 | `G7` |
| F | Ballots, Votes & Vetoes | 4 | `G1`, `G4` |
| G | Tallying, Verification & Results | 5 | `G4` |
| H | Audit, Compliance & Exceptions | 5 | `G4`, `G7` |

---

## 2. Class Inventory Summary

| ID | Class | Status | Package | Stereotype |
|---|---|---|---|---|
| DM-Party | Party | Unchanged | A | «abstract» |
| DM-Shareholder | Shareholder | Unchanged | A | «abstract» |
| DM-IndividualShareholder | IndividualShareholder | Unchanged | A | — |
| DM-InstitutionalShareholder | InstitutionalShareholder | Unchanged | A | — |
| DM-Representative | Representative | Unchanged | A | — |
| DM-Company | Company | Unchanged | A | — |
| DM-BoardOfDirectors | BoardOfDirectors | Unchanged | A | — |
| DM-LegalCounsel | LegalCounsel | Revised | A | — |
| DM-VoteScrutineer | VoteScrutineer | Revised | A | — |
| DM-AGMAdministrators | AGMAdministrators | On hold | A | — |
| DM-ShareRegistry | ShareRegistry | Revised | B | — |
| DM-ShareClass | ShareClass | Unchanged | B | — |
| DM-Holding | Holding | Revised | B | — |
| DM-VotingEntitlement | VotingEntitlement | Revised | B | — |
| DM-RecordDateSnapshot | RecordDateSnapshot | New | B | — |
| DM-ShareholderInformationExchange | ShareholderInformationExchange | New | B | — |
| DM-ShareholderInformationReconciliation | ShareholderInformationReconciliation | New | B | — |
| DM-Proxy | Proxy | Revised | C | — |
| DM-ProxyVersion | ProxyVersion | New | C | — |
| DM-OrganizationalAuthorization | OrganizationalAuthorization | New | C | — |
| DM-AssignedVotingInstruction | AssignedVotingInstruction | New | C | — |
| DM-VotingAllocation | VotingAllocation | New | C | — |
| DM-AuthorizationNotification | AuthorizationNotification | New | C | — |
| DM-Proposal | Proposal | Revised | D | — |
| DM-ProposalVersion | ProposalVersion | New | D | — |
| DM-SupportingDocument | SupportingDocument | New | D | — |
| DM-ProposalComplianceReview | ProposalComplianceReview | New | D | — |
| DM-ProposalReviewFeedback | ProposalReviewFeedback | New | D | — |
| DM-AnnualGeneralMeeting | AnnualGeneralMeeting | Revised | E | — |
| DM-Deadline | Deadline | Unchanged | E | — |
| DM-Resolution | Resolution | Revised | E | — |
| DM-VotingConditionSet | VotingConditionSet | New | E | — |
| DM-VotingConfiguration | VotingConfiguration | New | E | — |
| DM-VotingConfigurationReview | VotingConfigurationReview | New | E | — |
| DM-VotingPublication | VotingPublication | New | E | — |
| DM-VotingSession | VotingSession | New | E | — |
| DM-Ballot | Ballot | Unchanged | F | — |
| DM-VoteInstruction | VoteInstruction | Revised | F | — |
| DM-VetoRight | VetoRight | Unchanged | F | — |
| DM-Veto | Veto | Unchanged | F | — |
| DM-VoteCountingRecord | VoteCountingRecord | New | G | — |
| DM-ResolutionOutcome | ResolutionOutcome | Revised | G | — |
| DM-ResultVerificationRecord | ResultVerificationRecord | New | G | — |
| DM-VerificationFinding | VerificationFinding | New | G | — |
| DM-ResultPublication | ResultPublication | New | G | — |
| DM-AuditTrail | AuditTrail | Unchanged | H | — |
| DM-AuditEntry | AuditEntry | Revised | H | — |
| DM-ProceduralComplianceAssessment | ProceduralComplianceAssessment | New | H | — |
| DM-ComplianceIssue | ComplianceIssue | New | H | — |
| DM-OperationalException | OperationalException | New | H | — |

---

## 3. Volere Class Specifications

### 3.1 Package A — Parties & Governance Bodies

| ID | Status | Attributes | Description | Rationale & Trace | Fit Criterion |
|---|---|---|---|---|---|
| **DM-Party** | Unchanged | `name`, `verificationStatus` | Abstract supertype of every identifiable natural or legal person that interacts with the platform. | `G5`, `T5.1`; `S01-C06`; `UC-04` | No `Party` can perform a protected operation while `verificationStatus` is not *verified* (`T5.1`). |
| **DM-Shareholder** | Unchanged | `shareholderNo` | Abstract `Party` that owns holdings and can hold voting rights. Specialized into individual and institutional shareholders. | `G1`, `G3`; `S01`, `S02` | Every `Shareholder` has a unique `shareholderNo`. Voting rights derive only from `Holding`/`VotingEntitlement`, never from the `Shareholder` record itself. |
| **DM-IndividualShareholder** | Unchanged | — | A natural person who holds shares. | `T1.1a`; `S01-C01` | Inherits all `Shareholder` constraints. Cannot use bulk/split voting unless explicitly authorized (`OD-027`). |
| **DM-InstitutionalShareholder** | Unchanged | `legalEntityId` | A legal entity (fund, custodian, company) that holds shares and votes through representatives and assigned instructions. | `G1.2`, `T1.1b`, `T1.3`–`T1.6`; `S02` | `legalEntityId` is unique and verified. All institutional voting is executed through an authorized `Representative` (`T1.4`). |
| **DM-Representative** | Unchanged | `barNo` | A `Party` who acts on behalf of shareholders under a `Proxy` or `OrganizationalAuthorization`. | `G2`, `T2.5`; `S03` | A `Representative` can only act within an effective `ProxyVersion` or `OrganizationalAuthorization` scope (`T2.2`). |
| **DM-Company** | Unchanged | `name`, `registrationNo`, `jurisdiction` | The issuing company that issues share classes and convenes AGMs. | `G0`; `S09-C01` | Every `ShareClass` and `AnnualGeneralMeeting` traces to exactly one `Company`. |
| **DM-BoardOfDirectors** | Unchanged | — | The governing body that proposes resolutions and submits proposals for shareholder consideration. | `G6`, `T6.1`; `S04-C01`; `UC-25` | Only an authorized `BoardOfDirectors` (or an entitled proposer) can create a `Proposal` intake. |
| **DM-LegalCounsel** | Revised | — | Legal or compliance role that advises the Company/Board and checks proposals, voting configurations and procedures. It performs human legal judgment. The platform never automates that judgment (`OD-019`). | `G6`, `G7`, `T6.5`, `T7.14`, `T7.15`; `S06`; `UC-44`, `UC-47`, `UC-48` | Each review/assessment record references a `LegalCounsel` (or a delegated compliance officer) with valid authority evidence. |
| **DM-VoteScrutineer** | Revised | — *(label: `≡ original diagram label: VotingScrutineers`)* | An independent party that supervises the `AuditTrail` and verifies `ResolutionOutcome`s. | `G4`, `T4.10`, `T4.11`; `S07-C01`; `UC-11`–`UC-13`, `UC-51` | Scrutineer access is read-only on counting evidence. A scrutineer can never also act as the AGM coordinator for the same outcome (separation of duties, `OD-022`). |
| **DM-AGMAdministrators** | On hold | — | Administrative staff who work for the Company and coordinate the AGM. **`CR-DM-001` is on hold and was not applied**, so the class is shown unchanged. | `G7`; `S05`; `OD-031` *(pending)* | No new attributes or associations are introduced until `CR-DM-001` is ratified. |

**Generalizations:**
* `Party` ◁— `Shareholder`
* `Party` ◁— `Representative`
* `Shareholder` ◁— `IndividualShareholder`
* `Shareholder` ◁— `InstitutionalShareholder`

### 3.2 Package B — Share Register, Shareholder Information & Entitlement

| ID | Status | Attributes | Description | Rationale & Trace | Fit Criterion |
|---|---|---|---|---|---|
| **DM-ShareRegistry** | Revised | `name`, `jurisdiction` | The external authoritative share register that maintains share classes and is the source of shareholder information exchanges. | `R3.1`; `S08-C01`; `UC-33`, `UC-52` | The platform treats registry data as external authoritative input and never edits shareholdings directly. |
| **DM-ShareClass** | Unchanged | `name`, `votesPerShare`, `isVotingClass` | A class of shares with a fixed voting weight, issued by the Company and maintained by the registry. | `T3.3`; `S01-C02` | `votesPerShare` is a non-negative integer. Weighting uses integer arithmetic only (`NFR-01`). |
| **DM-Holding** | Revised | `quantity`, `asOf` | The number of shares of a given `ShareClass` that a `Shareholder` owns at a given date. | `T3.1`, `T3.3`; `S01-C02`, `S08-C01` | `quantity` is a non-negative integer. A holding used for voting must belong to an accepted `RecordDateSnapshot`. |
| **DM-VotingEntitlement** | Revised | `shares`, `votes` | The voting power a shareholder has for a specific AGM, derived from holdings weighted by share class. | `T3.2`–`T3.4`; `S01-C02`; `UC-01`, `UC-14`, `UC-34` | `votes = Σ(shares × votesPerShare)` with 0 deviations against an independent integer oracle (`NFR-01`). |
| **DM-RecordDateSnapshot** | New | `snapshotId`, `version`, `recordDate`, `obtainedAt`, `acceptedAt`, `sourceReference`, `validationStatus` | An immutable, versioned set of holdings captured at the AGM record date. Derived only from validated and accepted exchange inputs. | `T3.1`, `T7.6`; `S05-C03`, `S08-C01`; `UC-05`, `UC-33` | Once `acceptedAt` is set, a snapshot version is never modified. Unaccepted payloads never overwrite an established snapshot. |
| **DM-ShareholderInformationExchange** | New | `exchangeId`, `sourceOrganizationReference`, `sourceRecordReference`, `scope`, `informationCategories`, `referenceDate`, `sourceVersion`, `receivedAt`, `integrityEvidenceReference`, `validationDisposition`, `limitations`, `acceptedAt`, `predecessorReference` | A single inbound payload of shareholding or representation data from a registry or custody provider, together with its validation outcome. | `R3.1`, `T3.5`; `QG11`; `S08-C01`; `UC-52` | Invalid, stale or unauthenticated payloads get a rejecting `validationDisposition` and are quarantined with audit evidence before reaching `T3.1`. |
| **DM-ShareholderInformationReconciliation** | New | `reconciliationId`, `originalEvidenceReferences`, `correctionEvidenceReferences`, `discrepancyDescription`, `affectedArtifactReferences`, `findings`, `authorityReference`, `disposition`, `recordedAt`, `verificationReferences`, `predecessorReference` | Records a discrepancy, clarification or post-snapshot update concerning exchanged shareholder information, with impact assessment and authorized disposition. | `T3.6`; `S08-C01`; `UC-53`; `OD-024` | Reconciliation never silently migrates or overwrites already established entitlements or accepted votes. Every disposition references authority evidence. |

### 3.3 Package C — Delegation, Instructions & Notifications

| ID | Status | Attributes | Description | Rationale & Trace | Fit Criterion |
|---|---|---|---|---|---|
| **DM-Proxy** | Revised | `scope`, `validFrom`, `validTo`, `status` | A Power of Attorney granted by a shareholder and appointing a representative. Its effective content is held in `ProxyVersion`s. | `G2`, `T2.1`–`T2.4`; `S02-C01`, `S03`; `UC-02`, `UC-16` | A revoked or expired `Proxy` grants 0 voting authority. Revocation takes effect immediately, regardless of notification delivery (`NFR-07`). |
| **DM-ProxyVersion** | New | `versionIdentity`, `effectiveFrom`, `effectiveTo`, `effectiveOrdering`, `resolutionScope`, `allocatedVotingRights`, `authorityStatus`, `applicableRestrictions` | An immutable version of a proxy's scope, validity and allocated rights. Created on grant, modification, expiry or revocation. | `T2.2`, `T2.4`, `T2.5`; `S03-C01`, `S03-C03` | Every scope/validity change creates a new `ProxyVersion`. At most one version is effective at any instant, ordered by `effectiveOrdering`. |
| **DM-OrganizationalAuthorization** | New | `authorizationIdentity`, `permittedOperations`, `scope`, `validFrom`, `validTo`, `historicalAuthorizationState` | An institutional shareholder's internal authorization of a representative to perform specific operations (for example bulk voting or instruction execution). | `G1.2`, `T1.1b`, `T1.4`, `T7.7`; `S02-C01`, `S02-C04` | `{xor principal}`: it references exactly one principal. Operations outside `permittedOperations` or `validFrom..validTo` are rejected (`T5.2`). |
| **DM-AssignedVotingInstruction** | New | `instructionId`, `version`, `choice`, `effectiveFrom`, `status` | A binding, externally determined voting decision assigned by an institution to a representative for a resolution/allocation. | `T1.3`–`T1.5`; `S02-C02`; `UC-17`, `UC-19`, `UC-20` | `{xor principal}`. 0 representative submissions that contradict an active instruction are accepted (`T1.4`). |
| **DM-VotingAllocation** | New | — *(attributes pending)* | A portion of a shareholder's voting rights allocated to a representative, instruction or split-vote line. | `T1.1b`, `T1.3`; `S02-C02`; `UC-18` | The sum of allocations for an entitlement never exceeds `VotingEntitlement.votes`. |
| **DM-AuthorizationNotification** | New | `notificationId`, `sourceEventReference`, `eventType`, `recipientReference`, `principalReference`, `agmReference†`, `authorizationVersionReference`, `instructionVersionReference`, `recordedAt`, `effectiveAt`, `effectiveStatusAtEvent`, `availabilityStatus`, `communicationEvidenceReferences` | An auditable notice that tells a representative about a grant, modification, expiry or revocation of authority or instructions. | `T2.6`; `S03-C03`; `UC-54`, `UC-55`; `OD-025`, `OD-026` | Every authority/instruction change produces exactly one notification record per affected recipient. Notifications never confer or delay effective authority. |

### 3.4 Package D — Proposals & Proposal Compliance

| ID | Status | Attributes | Description | Rationale & Trace | Fit Criterion |
|---|---|---|---|---|---|
| **DM-Proposal** | Revised | `identity†`, `submittedAt†`, `submissionStatus†`, `/title` *(derived)*, `/content` *(derived)* | The lifecycle container for a submitted proposal. Its title and content are derived from the current `ProposalVersion`. It is distinct from a published `Resolution`. | `G6`, `T6.1`, `T6.2`; `S04-C01`; `UC-25`, `UC-26` | Intake never automatically creates a `Resolution` or publishes to the agenda. |
| **DM-ProposalVersion** | New | `versionId`, `versionNumber`, `title`, `content`, `acceptedAt`, `amendmentReason`, `actorAuthorityEvidence†`, `documentReferences†`, `predecessor†` | An immutable snapshot of a proposal's exact text and fixed supporting-document set. | `T6.3`, `T6.4`; `S04-C02`; `UC-26`, `UC-27` | Accepted versions are never overwritten. Published versions cannot be edited in place. Votes and instructions bind to exactly one version. |
| **DM-SupportingDocument** | New | `title†`, `reference†` | A document attached to one or more proposal versions (`{same proposal}`). | `T6.1`, `T6.4`; `S04-C01` | A document linked to a published version cannot be swapped or altered. |
| **DM-ProposalComplianceReview** | New | `reviewId`, `reviewerReference`, `authorityReference`, `assessedAt`, `scope`, `requirementReferences`, `evidenceReferences`, `findings`, `conclusion`, `limitations`, `predecessorReference` | A human legal/compliance assessment of one exact `ProposalVersion`. | `T6.5`; `S06-C01`; `UC-44`; `OD-019` | Binds to exactly one `ProposalVersion` and never transfers automatically to later versions. Contains no automated legal judgment. |
| **DM-ProposalReviewFeedback** | New | `feedbackId`, `findingReference`, `requestedAction`, `permittedRecipientReference`, `recordedAt`, `status`, `responseEvidenceReferences`, `resultingVersionReference` | Feedback or an amendment request sent to an authorized proposer, tracked until it is resolved. | `T6.6`; `S06-C01`; `UC-45` | `{resulting = reviewed version}` lineage is preserved. Open mandatory feedback blocks publication (`T7.5`). |

### 3.5 Package E — Meeting, Voting Conditions & Sessions

| ID | Status | Attributes | Description | Rationale & Trace | Fit Criterion |
|---|---|---|---|---|---|
| **DM-AnnualGeneralMeeting** | Revised | `date`, `recordDate`, `status`, `identity†`, `time†`, `timeZone†` | The master record of an AGM with its schedule and lifecycle state. | `T7.1`, `T7.2`; `S05-C01`; `UC-28`, `UC-29` | Locked/published milestones cannot be changed arbitrarily. Every schedule change is audited. |
| **DM-Deadline** | Unchanged | `type`, `cutoff` | A deadline enforced by the AGM (advance voting, proxy revocation, veto window, and so on). | `G1.1`, `T4.1`, `T7.9`; `NFR-03` | Submissions after `cutoff` (server clock) are rejected without changing prior accepted state. |
| **DM-Resolution** | Revised | `number`, `title`, `type`, `requiredMajority`, `vetoable` | A published agenda item on which shareholders vote. | `G1`, `G4`, `T7.5`; `S01`, `S05-C02` | Each `Resolution` binds to exactly one published `ProposalVersion` and one effective `VotingConfiguration`. |
| **DM-VotingConditionSet** | New | `conditionSetId`, `version`, `scope†`, `resolutionScope†`, `conditionEntries†`, `establishmentAuthorityEvidence†`, `recordedBy`, `recordedAt`, `predecessorReference` | An immutable, versioned record of human-established statutory and articles-of-association voting conditions. | `T7.13`; `S06-C02`; `UC-46`; `OD-020` | `{1 applicable before opening}`. Immutable once versioned. Carries explicit source and authority provenance. |
| **DM-VotingConfiguration** | New | `configurationId`, `version`, `applicablePeriod†`, `allowedChoices†`, `establishedRuleReferences†`, `conditions†`, `openingTimes†`, `acceptedAt` | Operational voting parameters for a resolution, derived from an established condition set. | `T7.4`; `S05-C02`, `S06-C02`; `UC-31` | `{≤1 effective}` per resolution. `{operational config needs ≥1}` referenced condition set. Rejected if it references an unestablished or contradictory set. |
| **DM-VotingConfigurationReview** | New | `reviewId`, `reviewerAuthorityReference†`, `version`, `assessedAt`, `scope`, `findings`, `conclusion`, `evidenceReferences`, `limitations`, `predecessorReference` | A compliance review of one exact configuration version against one exact condition-set version. | `T7.14`; `S06-C02`; `UC-47` | Bound to exact versions. Non-compliant configurations cannot be published (`T7.5`). |
| **DM-VotingPublication** | New | `publicationId†`, `audienceScope`, `publishedAt†`, `authorizationEvidenceReference†` | The authorized publication of resolutions, linked proposal versions, documents and configuration. | `T7.5`; `S05-C02`; `UC-32` | Missing or unknown-applicability compliance evidence blocks publication. Publication does not open voting. |
| **DM-VotingSession** | New | `sessionId`, `periodKind`, `scheduledStart`, `scheduledEnd`, `recordedStatus`, `openedAt`, `closedAt`, `effectiveOrderingReferences†` | An advance or live voting period for a meeting or resolution. | `T7.8`, `T7.9`; `S05-C04`; `UC-36`, `UC-37` | Opening fails safely if prerequisites are missing. Server-clock cutoff stops late submissions immediately. |

### 3.6 Package F — Ballots, Votes & Vetoes

| ID | Status | Attributes | Description | Rationale & Trace | Fit Criterion |
|---|---|---|---|---|---|
| **DM-Ballot** | Unchanged | `status`, `lastRevisedAt` | A shareholder's (or representative's) ballot for an AGM, containing vote instructions. | `G1.1`, `T1.1a`, `T1.1b`; `UC-01`, `UC-18` | Failure of one ballot in a batch never corrupts other valid ballots. |
| **DM-VoteInstruction** | Revised | `choice`, `version`, `submittedAt`, `status`, `executionAttribution` | A versioned vote choice on one resolution. It may be cast under a proxy, and it records who executed it. | `T1.1a`, `T1.2`, `T1.4`; `S01-C04`, `S01-C05`; `UC-01` | Each revision creates a new version plus an `AuditEntry`. A confirmation matching the recorded version is returned 100% of the time. |
| **DM-VetoRight** | Unchanged | `scope`, `validUntil` | A veto right carried by a share class or holder under the established conditions. | `T4.1`; PIBA Problem 4; `S06-C02` | Only holders of a valid `VetoRight` within `validUntil` can file a `Veto`. |
| **DM-Veto** | Unchanged | `filedAt`, `reason`, `status` | A veto filed against a vetoable resolution. | `T4.1`, `T4.2`; `UC-03` | Unauthorized or post-deadline vetoes have 0 effect on tally state (`NFR-03`). |

### 3.7 Package G — Tallying, Verification & Results

| ID | Status | Attributes | Description | Rationale & Trace | Fit Criterion |
|---|---|---|---|---|---|
| **DM-VoteCountingRecord** | New | `countingRecordId`, `countingStatus`, `countedWeight`, `exclusionReason`, `tallyReference`, `countedAt` | Per-instruction evidence of how a vote was counted or excluded in a tally version. | `T4.2`, `T4.4`, `T4.5`; `S01-C05`, `S07-C01`; `UC-41` | Repeated tallies and independent recounts from counting records differ by 0 votes (`NFR-02`). |
| **DM-ResolutionOutcome** | Revised | `votesFor`, `votesAgainst`, `abstentions`, `result`, `tallyVersion†`, `inputBasis†`, `calculatedAt†`, `establishmentState†`, `establishmentEvidence†` | A versioned tally result for one resolution, supervised by the scrutineer. | `T4.2`, `T4.6`, `T4.8`; `S05-C06` | Uncertified outcomes are never presented to voters as final. |
| **DM-ResultVerificationRecord** | New | `verificationRecordId`, `responsibleAuthority`, `evidenceReferences`, `recordedAt`, `findingDisposition†`, `formalEstablishmentEvidence†`, `method†`, `scope†`, `conclusion†`, `limitations†`, `predecessorReference†` | The formal verification and establishment of one exact outcome version. | `T4.8`; `S05-C06`, `S07-C01`; `UC-42` | `{independent assessment: exactly 1}`. Coordinators cannot self-certify. Unresolved mandatory findings block establishment. |
| **DM-VerificationFinding** | New | `findingId`, `classification`, `description`, `evidenceReferences`, `observedAt`, `recordedAt`, `potentialImpact`, `status`, `responsibleRecipient`, `requestedAction`, `disposition`, `verificationReferences`, `closedAt` | A scrutineer conclusion or counting discrepancy linked to an exact tally version. | `T4.10`, `T4.11`; `S07-C01`; `UC-12`, `UC-51` | Open mandatory findings block `T4.8`/`T4.9`. Full history is preserved. |
| **DM-ResultPublication** | New | `publicationId`, `publishedAt`, `audienceScope`, `authorizationEvidenceReference`, `permittedDocumentationReferences` | The authorized release of an established outcome to a defined audience. | `T4.9`; `S05-C06`; `UC-43` | Requires a valid `ResultVerificationRecord` for the exact outcome version and logs an immutable release entry. |

### 3.8 Package H — Audit, Compliance & Exceptions

| ID | Status | Attributes | Description | Rationale & Trace | Fit Criterion |
|---|---|---|---|---|---|
| **DM-AuditTrail** | Unchanged | `timestamp`, `action`, `hash`, `previousHash` | A hash-chained container of audit entries, supervised by the scrutineer. | `T4.3`; PIBA Idea 4; `S07-C01` | Recomputing the hash chain detects any modified, inserted or deleted entry. |
| **DM-AuditEntry** | Revised | `timestamp`, `action`, `hash`, `previousHash`, `eventId`, `eventType`, `occurredAt`, `effectiveAt`, `effectiveOrdering`, `initiatingActor`, `executingActorOrOperation`, `affectedShareholder`, `affectedArtifactVersion`, `authorityEvidence`, `outcome` | An append-only, tamper-evident record of a state-changing governance event. | `T4.3`; `S01-C06`, `S02-C03`, `S06-C03`; `UC-21` | Every state change records actor, authority, affected rights, timestamp, ordering and outcome. If the audit write fails, the state change is aborted. |
| **DM-ProceduralComplianceAssessment** | New | `assessmentId`, `scope`, `reviewerReference`, `authorityReference`, `assessedAt`, `procedureReferences`, `evidenceReferences`, `findings`, `conclusion`, `limitations`, `predecessorReference` | A read-only compliance assessment of AGM procedures based on audit evidence. | `T7.15`; `S06-C03`; `UC-48`, `UC-49` | Preserves ballot secrecy. Findings link to exact audited events. |
| **DM-ComplianceIssue** | New | `issueId`, `classification`, `description`, `observedAt`, `recordedAt`, `status`, `potentialImpact`, `evidenceReferences`, `responsibleRecipient`, `requestedAction`, `disposition`, `verificationReferences`, `closedAt` | A procedural compliance deviation tracked to a verified disposition. | `T7.16`, `T7.12`; `S06-C03`; `UC-50`; `OD-021` | Open mandatory issues surface in the admin overview (`T7.3`) and can only be closed by designated disposition authority. |
| **DM-OperationalException** | New | `caseId`, `category`, `observedAt`, `registeredAt`, `status`, `description`, `potentialImpact`, `disposition`, `evidenceReferences`, `responsiblePartyReference`, `verificationReferences`, `closedAt` | An operational issue, data inconsistency or disruption recorded during the AGM lifecycle. | `T7.10`–`T7.12`; `S05-C05`; `UC-38`–`UC-40` | `{case-specific entry: exactly 1}` audit entry at registration. Closure requires verified disposition and grants no bypass of voting, deadline or tally rules. |

---

## 4. Associations (Domain Relationships)

> **Authoritative source:** sheet **08 (Domain Relationships)**. The rows below are transcribed from the rendered diagram. Ends marked **`?`** are unresolved in the workbook and need human review. Where the diagram lines are dense, verify each row against sheet 08 before baselining.

### 4.1 Core Ownership, Register & Entitlement

| # | Source | Association | Target | Multiplicity (Source → Target) | Status |
|---|---|---|---|---|---|
| A-01 | Company | issues | ShareClass | `1` → `1..*` | Existing |
| A-02 | ShareRegistry | maintains | ShareClass | `1` → `1..*` | Existing |
| A-03 | Company | convenes | AnnualGeneralMeeting | `1` → `0..*` | Existing |
| A-04 | Shareholder | owns | Holding | `1` → `0..*` | Existing |
| A-05 | Holding | of | ShareClass | `*` → `1` | Existing |
| A-06 | Shareholder | has | VotingEntitlement | `1` → `0..*` | Existing |
| A-07 | VotingEntitlement | for | AnnualGeneralMeeting | `*` → `1` | Existing |
| A-08 | VotingEntitlement | weighted by | ShareClass / Holding | `*` → `?` | Revised (multiplicity `?`) |
| A-09 | RecordDateSnapshot | contains | Holding | `1` → `0..*` | New |
| A-10 | AnnualGeneralMeeting | — | RecordDateSnapshot | `1` → `0..*` | New |
| A-11 | ShareholderInformationExchange | — | ShareholderInformationReconciliation | `1..*` → `0..*` | New |
| A-12 | ShareholderInformationExchange | sources | RecordDateSnapshot | `1..*` → `0..*` | New |
| A-13 | ShareRegistry | — | ShareholderInformationExchange | `1` → `0..*` | New |

### 4.2 Governance Bodies & Meeting

| # | Source | Association | Target | Multiplicity | Status |
|---|---|---|---|---|---|
| A-14 | LegalCounsel | advises | Company | `1` → `1..*` | Existing |
| A-15 | LegalCounsel | check | BoardOfDirectors | `1` → `1` | Existing |
| A-16 | AGMAdministrators | work for | Company | unchanged | On hold (`CR-DM-001`) |
| A-17 | AGMAdministrators | coordinate | AnnualGeneralMeeting | unchanged | On hold (`CR-DM-001`) |
| A-18 | BoardOfDirectors | proposes | Resolution | `0..1` → `0..*` | Revised (orange) |
| A-19 | AnnualGeneralMeeting | agenda | Resolution | `1` → `1..*` | Existing |
| A-20 | AnnualGeneralMeeting | enforces | Deadline | `1` → `1..*` | Existing |
| A-21 | AnnualGeneralMeeting | — | VotingSession | `1` → `0..*` | New |
| A-22 | Resolution | — | VotingSession | `1` → `0..*` | New |

### 4.3 Proposals & Compliance Review

| # | Source | Association | Target | Multiplicity | Status |
|---|---|---|---|---|---|
| A-23 | BoardOfDirectors | submits | Proposal | `0..1` → `0..*` | New |
| A-24 | Proposal | — | ProposalVersion | `1` → `1..*` | New |
| A-25 | ProposalVersion | predecessor | ProposalVersion | `0..1` → `0..1` | New |
| A-26 | ProposalVersion | — | SupportingDocument | `*` → `0..*` `{same proposal}` | New |
| A-27 | ProposalVersion | — | ProposalComplianceReview | `1` → `0..*` | New |
| A-28 | ProposalComplianceReview | — | ProposalReviewFeedback | `1` → `0..*` | New |
| A-29 | ProposalReviewFeedback | resulting version | ProposalVersion | `0..*` → `0..1` `{resulting ≠ reviewed version}` | New |
| A-30 | LegalCounsel | performs | ProposalComplianceReview | `1` → `0..*` | New |
| A-31 | Resolution | publishes | ProposalVersion | `0..*` → `1` | New |

### 4.4 Voting Conditions, Configuration & Publication

| # | Source | Association | Target | Multiplicity | Status |
|---|---|---|---|---|---|
| A-32 | Resolution | — | VotingConfiguration | `1` → `0..*` `{≤1 effective}` | New |
| A-33 | VotingConfiguration | — | VotingConditionSet | `0..*` → `1..*` `{operational config needs ≥1}` | New |
| A-34 | AnnualGeneralMeeting | — | VotingConditionSet | `1` → `0..*` `{1 applicable before opening}` | New |
| A-35 | VotingConfiguration | — | VotingConfigurationReview | `1` → `0..*` | New |
| A-36 | VotingConditionSet | — | VotingConfigurationReview | `1` → `0..*` | New |
| A-37 | VotingPublication | — | Resolution / ProposalVersion / VotingConfiguration | `0..*` → `1..*` | New |

### 4.5 Delegation, Instructions & Notifications

| # | Source | Association | Target | Multiplicity | Status |
|---|---|---|---|---|---|
| A-38 | Shareholder | grants | Proxy | `1` → `0..*` | Existing |
| A-39 | Representative | appoints / is appointed by | Proxy | `1` → `*` | Existing |
| A-40 | Proxy | — | ProxyVersion | `1` → `1..*` (`0..*` shown) | New |
| A-41 | InstitutionalShareholder | — | OrganizationalAuthorization | `1` → `0..*` `{xor principal}` | New |
| A-42 | OrganizationalAuthorization | — | Representative | `?` → `?` | New (multiplicity `?`) |
| A-43 | AssignedVotingInstruction | — | Shareholder / Representative / Resolution | `?` → `?` `{xor principal}` | New (multiplicity `?`) |
| A-44 | AssignedVotingInstruction | — | VotingAllocation | `?` → `?` | New (multiplicity `?`) |
| A-45 | VotingAllocation | — | VotingEntitlement / VoteInstruction | `?` → `?` | New (multiplicity `?`) |
| A-46 | AuthorizationNotification | — | ProxyVersion / AssignedVotingInstruction / Party | `0..*` → `0..1` | New |
| A-47 | AuthorizationNotification | — | AuditEntry | `0..*` → `0..1` | New |

### 4.6 Ballots, Votes & Vetoes

| # | Source | Association | Target | Multiplicity | Status |
|---|---|---|---|---|---|
| A-48 | Shareholder | submits | Ballot | `1` → `0..*` | Existing |
| A-49 | Ballot | contains | VoteInstruction | `1` → `0..*` | Existing |
| A-50 | VoteInstruction | for / on | Resolution | `*` → `1` | Existing |
| A-51 | VoteInstruction | cast under | Proxy | `0..*` → `0..1` | Revised |
| A-52 | ShareClass | carries | VetoRight | `1` → `0..*` | Existing |
| A-53 | VetoRight | — | Veto | `1` → `0..*` | Existing |
| A-54 | Veto | blocks | Resolution | `*` → `1` | Existing (multiplicity `?` on one end) |

### 4.7 Tallying, Verification & Results

| # | Source | Association | Target | Multiplicity | Status |
|---|---|---|---|---|---|
| A-55 | Resolution | yields | ResolutionOutcome | `1` → `0..*` | Revised (orange) |
| A-56 | VoteScrutineer | supervise | ResolutionOutcome | `1` → `*` | Existing |
| A-57 | VoteScrutineer | supervise | AuditTrail | `0..1` → `1` | Existing |
| A-58 | ResolutionOutcome | — | VoteCountingRecord | `1` → `0..*` | New |
| A-59 | VoteCountingRecord | — | VoteInstruction | `0..*` → `1` | New |
| A-60 | ResolutionOutcome | — | ResultVerificationRecord | `1` → `0..*` `{independent assessment: exactly 1}` | New |
| A-61 | ResultVerificationRecord | — | VerificationFinding | `0..1` → `0..*` | New |
| A-62 | ResultVerificationRecord | — | ResultPublication | `1` → `0..*` | New |

### 4.8 Audit, Compliance & Exceptions

| # | Source | Association | Target | Multiplicity | Status |
|---|---|---|---|---|---|
| A-63 | AuditTrail | contains | AuditEntry | `1` → `0..*` | Existing |
| A-64 | AuditEntry | records | VoteInstruction | `?` → `*` | Revised (dependency) |
| A-65 | AuditEntry | records | Proxy / ProxyVersion | `?` → `0..*` | Revised (dependency) |
| A-66 | OperationalException | — | AuditEntry | `0..*` → `0..1` `{case-specific entry: exactly 1}` | New |
| A-67 | ProceduralComplianceAssessment | — | ComplianceIssue | `0..1` → `0..*` | New |
| A-68 | ComplianceIssue | — | OperationalException | `0..*` → `0..*` | New |
| A-69 | VerificationFinding | — | ComplianceIssue / OperationalException | `0..*` → `0..*` | New |
| A-70 | ProceduralComplianceAssessment | — | AuditEntry (evidence) | `0..*` → `0..*` | New |

---

## 5. Domain Constraints & Invariants

| ID | Constraint (as stated in workbook) | Context | Meaning | Trace |
|---|---|---|---|---|
| **C-01** | `{xor principal}` | `OrganizationalAuthorization`, `AssignedVotingInstruction` | Each record has exactly one principal (an individual or an institutional shareholder), never both and never none. | `T1.3`, `T1.4`; `S02-C02` |
| **C-02** | `{same proposal}` | `ProposalVersion` ↔ `SupportingDocument` | A supporting document can only be linked to versions of the same `Proposal`. | `T6.3`; `S04-C02` |
| **C-03** | `{resulting ≠ reviewed version}` | `ProposalReviewFeedback` | An amendment produced in response to feedback is a new version, distinct from the reviewed one. | `T6.6`; `S06-C01` |
| **C-04** | `{≤1 effective}` | `Resolution` ↔ `VotingConfiguration` | At most one configuration version is effective for a resolution at any time. | `T7.4`; `S06-C02` |
| **C-05** | `{operational config needs ≥1}` | `VotingConfiguration` ↔ `VotingConditionSet` | Every operational configuration references at least one established condition set. | `T7.4`, `T7.13` |
| **C-06** | `{1 applicable before opening}` | `VotingConditionSet` | Exactly one condition-set version must be applicable before a voting session can open. | `T7.8`; `OD-020` |
| **C-07** | `{independent assessment: exactly 1}` | `ResultVerificationRecord` | Each outcome version that is formally established has exactly one independent assessment. | `T4.8`; `S07-C01`; `OD-022` |
| **C-08** | `{case-specific entry: exactly 1}` | `OperationalException` ↔ `AuditEntry` | Registering an exception creates exactly one case-specific audit entry. | `T7.10`; `S05-C05` |
| **C-09** | `/title`, `/content` derived | `Proposal` | Title and content are always read from the current accepted `ProposalVersion`. | `T6.3`, `T6.4` |
| **C-10** | Immutability of versioned records | All `*Version`, `RecordDateSnapshot`, `VotingConditionSet`, `AuditEntry` | Accepted versions are append-only. Changes create a successor that references its `predecessor`. | `T3.1`, `T4.3`, `T6.3`, `T7.13` |

---

## 6. Goal-to-Domain Traceability Matrix

| Goal | Goal Name | Realizing Domain Classes |
|---|---|---|
| **G1** | Support Flexible Shareholder Voting | `Ballot`, `VoteInstruction`, `Deadline`, `VotingSession`, `IndividualShareholder`, `InstitutionalShareholder` |
| **G1.2** | Faithful Execution of Institutional Voting Instructions | `AssignedVotingInstruction`, `VotingAllocation`, `OrganizationalAuthorization`, `Representative` |
| **G2** | Enable Real-Time Proxy Delegation | `Proxy`, `ProxyVersion`, `Representative`, `AuthorizationNotification` |
| **G3** | Accurate and Understandable Voting Entitlement | `ShareRegistry` (`R3.1`), `ShareClass`, `Holding`, `VotingEntitlement`, `RecordDateSnapshot`, `ShareholderInformationExchange`, `ShareholderInformationReconciliation` |
| **G4** | Compliant Tallying & Transparent Results | `VetoRight`, `Veto`, `VoteCountingRecord`, `ResolutionOutcome`, `ResultVerificationRecord`, `VerificationFinding`, `ResultPublication`, `VoteScrutineer`, `AuditTrail`, `AuditEntry` |
| **G5** | Secure Access & Personal Data Protection | `Party` (`verificationStatus`), `OrganizationalAuthorization`, `AuditEntry` (`authorityEvidence`) — cross-cutting over all classes |
| **G6** | Manage Submitted Proposals | `Proposal`, `ProposalVersion`, `SupportingDocument`, `ProposalComplianceReview`, `ProposalReviewFeedback`, `BoardOfDirectors`, `LegalCounsel` |
| **G7** | Controlled and Efficient AGM Administration | `AnnualGeneralMeeting`, `Resolution`, `VotingConditionSet`, `VotingConfiguration`, `VotingConfigurationReview`, `VotingPublication`, `VotingSession`, `ProceduralComplianceAssessment`, `ComplianceIssue`, `OperationalException`, `AGMAdministrators` *(on hold)* |

### 6.1 Stakeholder Concern Coverage (Summary)

| Stakeholder | Concerns | Key Domain Classes |
|---|---|---|
| **S01** Individual Shareholder | `C01`–`C06` | `IndividualShareholder`, `Ballot`, `VoteInstruction`, `VotingEntitlement`, `VoteCountingRecord` |
| **S02** Institutional Shareholder | `C01`–`C04` | `InstitutionalShareholder`, `OrganizationalAuthorization`, `AssignedVotingInstruction`, `VotingAllocation` |
| **S03** Proxy Representative | `C01`–`C03` | `Representative`, `ProxyVersion`, `AuthorizationNotification` |
| **S04** Board of Directors | `C01`–`C02` | `BoardOfDirectors`, `Proposal`, `ProposalVersion`, `SupportingDocument` |
| **S05** AGM Administration | `C01`–`C06` | `AnnualGeneralMeeting`, `VotingSession`, `VotingPublication`, `OperationalException`, `ResultPublication` |
| **S06** Legal Counsel / Compliance | `C01`–`C03` | `LegalCounsel`, `ProposalComplianceReview`, `VotingConditionSet`, `VotingConfigurationReview`, `ProceduralComplianceAssessment`, `ComplianceIssue` |
| **S07** Voting Scrutineer | `C01` | `VoteScrutineer`, `ResultVerificationRecord`, `VerificationFinding`, `AuditTrail` |
| **S08** Registry / Custody Provider | `C01` | `ShareRegistry`, `ShareholderInformationExchange`, `ShareholderInformationReconciliation`, `RecordDateSnapshot` |
| **S09** Product Owner | `C01`–`C02` | Whole-model scope boundary |
| **S10** Development Team | `C01`–`C02` | Whole-model clarity, versioning conventions, testability |

---

## 7. Volere Assumptions, Open Issues & Waiting Room

1. **Attribute identifiers marked `†`:** These attribute names are derived from change-request wording and still require confirmation against sheet 07. The affected domain classes are `DM-AuthorizationNotification`, `DM-Proposal`, `DM-ProposalVersion`, `DM-SupportingDocument`, `DM-VotingConditionSet`, `DM-VotingConfiguration`, `DM-VotingConfigurationReview`, `DM-VotingPublication`, `DM-VotingSession`, `DM-ResolutionOutcome` and `DM-ResultVerificationRecord`.

2. **Unresolved relationship multiplicities (`?`):** Human review is still required for the relationships identified as unresolved in the diagram: `A-08` (`VotingEntitlement` weighted by `ShareClass` / `Holding`), `A-42`–`A-45` (authorization, assigned instructions and voting allocations), `A-54` (`Veto` blocks `Resolution`), and `A-64`–`A-65` (audit-recording dependencies). The affected classes include `DM-VotingEntitlement`, `DM-OrganizationalAuthorization`, `DM-AssignedVotingInstruction`, `DM-VotingAllocation`, `DM-Veto`, `DM-AuditEntry`, `DM-VoteInstruction`, `DM-Proxy` and `DM-ProxyVersion`.

3. **`DM-VotingAllocation` has no attributes yet:** Its attributes (for example, allocated votes, allocation basis or split line) are not specified in the current model. Its relationships to `DM-AssignedVotingInstruction`, `DM-VotingEntitlement` and `DM-VoteInstruction` remain unresolved (`A-44` and `A-45`); no attributes or multiplicities should be inferred.

4. **Navigability of new relationships is unspecified:** The new relationships are conceptual associations without an established navigability direction. Refer to the new relationship entries in Section 4 (`A-09`–`A-13`, `A-21`–`A-47` and `A-58`–`A-70`). Navigability should be decided in the design model rather than inferred from the diagram.

5. **`DM-VoteScrutineer` naming:** The class name `VoteScrutineer` is used in the specification in place of the original diagram label `VotingScrutineers`. The original label is retained as a naming note; references in other artifacts should use the class identifier `DM-VoteScrutineer`.

6. **Company-neutral governance rules:** `DM-VotingConditionSet` stores human-established voting conditions. The model does not hard-code statutory or articles-of-association rules for a specific company. The applicable-condition requirement is captured by constraint `C-06` and the AGM relationship `A-34`.

7. **Registry exchange protocols and post-snapshot corrections:** Source precedence, freshness thresholds and the activation of post-snapshot corrections remain open for `DM-ShareholderInformationExchange`, `DM-ShareholderInformationReconciliation` and `DM-RecordDateSnapshot`. The related relationships are `A-09`–`A-13`. Reconciliation must not silently change established entitlements or accepted votes.

8. **Personal data protection:** Classes that may hold personal data—including `DM-Party`, `DM-Shareholder`, `DM-Holding`, `DM-VoteInstruction`, `DM-AuditEntry`, `DM-AuthorizationNotification`, `DM-ShareholderInformationExchange` and `DM-ShareholderInformationReconciliation`—are subject to data-minimization and retention rules. Goal-model task `T5.3` is the related protection requirement. **No personal data may be sent to OpenRouter** or other external AI services.

9. **Working status of model extensions:** New and revised domain classes remain subject to team ratification and legal validation. Their identifiers and current status are recorded in the Class Inventory (Section 2); this note does not change any class status, relationship status or CR reference in the inventory or relationship tables.
