# GOSPL Domain Model

> Updated from `MASTER-ARCHITECTURAL-CHANGES.xlsx` (sheets **07 – Domain Model** and **08 – Domain Relationships**). **CR-DM-001 (AGMAdministrators) is on hold and has not been applied.**
> The original `domain-model.md` was not supplied; this glossary was rebuilt from the workbook baseline descriptions. Definitions marked *(Not in workbook – drafted from diagram)* must be replaced with your original wording.

![GOSPL domain model](gospl-domain-model.png)

Editable source: [`gospl-domain-model.drawio`](gospl-domain-model.drawio).

**Legend** – class status: unchanged / revised / **new**. `†` = attribute name derived from change-request wording (the workbook names the concept but gives no identifier). `/x` = derived attribute. Multiplicity `unresolved` = deliberately left open by the workbook (see [Open decisions](#open-decisions-and-assumptions-for-human-review)). New associations have **unspecified navigability** (the workbook says "do not infer").

**Totals:** 50 classes (25 new, 11 revised, 13 unchanged, 1 on hold) and 126 relationships.

## Glossary

### Parties and authority

#### Party *(abstract)* — unchanged
(Not in workbook – drafted from diagram.) Abstract generalisation of anyone who takes part in governance: a Shareholder or a Representative. Carries a name and a verification status.

Attributes: `name`, `verificationStatus`

#### Representative — unchanged
(Not in workbook – drafted from diagram.) A party (identified by bar number) who is appointed by a Proxy to exercise voting authority on behalf of a shareholder. A Representative is distinct from a Proxy: the Proxy is the delegation, the Representative is the person acting under it.

Attributes: `barNo`

#### Shareholder *(abstract)* — unchanged
(Not in workbook – drafted from diagram.) Abstract party that owns Holdings, has VotingEntitlements, grants Proxies and submits Ballots. Specialised into IndividualShareholder and InstitutionalShareholder; the distinction is preserved and institutional management permissions are never granted to individual shareholders.

Attributes: `shareholderNo`

#### IndividualShareholder — unchanged
(Not in workbook – drafted from diagram.) A natural-person shareholder. Holds no institutional management permissions.

#### InstitutionalShareholder — unchanged
(Not in workbook – drafted from diagram.) A legal-entity shareholder, identified by legalEntityId. May be the principal of OrganizationalAuthorizations (see open decision on the Board/institution exclusivity).

Attributes: `legalEntityId`

#### OrganizationalAuthorization — new
An externally established authorization permitting a verified party to perform specified governance operations on behalf of an institutional shareholder, within a defined scope and validity period. Each authorization state identifies one verified authorized Party and one principal (institutional shareholder; optionally the Board – representation unvalidated). Historical states are never overwritten; internal approval/issuance stays outside GOSPL.

Attributes: `authorizationIdentity`, `permittedOperations`, `scope`, `validFrom`, `validTo`, `historicalAuthorizationState`

#### Proxy — revised
A revocable delegation of a shareholder's voting rights to a representative for a meeting, with a scope and validity period. A Proxy keeps its delegation identity across its lifecycle; immutable historical authority states are held as ProxyVersions rather than overwriting evidence with the mutable current status.

Attributes: `scope`, `validFrom`, `validTo`, `status`

#### ProxyVersion — new
An immutable historical representation of a proxy's authority state, identifying its effective period, scope, allocated voting rights and applicable status. Each ProxyVersion belongs to exactly one Proxy; at most one authority state is effective for a proxy at a given effective order. Previously accepted votes retain their historical authority evidence; new operations use current applicable authority. External representation evidence alone is not a proxy grant.

Attributes: `versionIdentity`, `effectiveFrom`, `effectiveTo`, `effectiveOrdering`, `resolutionScope`, `allocatedVotingRights`, `authorityStatus`, `applicableRestrictions`

#### AssignedVotingInstruction — new
A versioned voting directive recorded on behalf of a shareholder, specifying the intended voting choice for a resolution and applicable voting allocation, assigned for execution by an authorized representative. Distinct from an actual accepted VoteInstruction. Revisions create new versions; historical versions are retained.

Attributes: `instructionId`, `version`, `choice`, `effectiveFrom`, `status`

#### VotingAllocation — new
An identifiable portion of a shareholder's voting entitlement for a resolution, representing the voting rights available for a particular authorized exercise. Prevents duplicate or excessive exercise of the same underlying rights. No attributes, multiplicities or rounding rules are specified in the workbook.

#### AuthorizationNotification — new
An immutable event record that a representative/principal was notified about an authorization or instruction version for one AGM (exactly one recipient representative, one principal shareholder, one AGM; at least one exact authorization or instruction version reference). Holds no vote choice or unnecessary personal data.

Attributes: `notificationId`, `sourceEventReference`, `eventType`, `recipientReference`, `principalReference`, `agmReference†`, `authorizationVersionReference`, `instructionVersionReference`, `recordedAt`, `effectiveAt`, `effectiveStatusAtEvent`, `availabilityStatus`, `communicationEvidenceReferences`

### Share capital and entitlement

#### ShareRegistry — revised
The authoritative record of who owns how many shares of which class. It is the source of truth for the record-date snapshot. Its source responsibility is distinct from a custody provider; not every provider is a registry.

Attributes: `name`, `jurisdiction`

#### ShareClass — unchanged
(Not in workbook – drafted from diagram.) A class of shares issued by a Company, with a votes-per-share weight and a flag for whether it is a voting class. May carry VetoRights.

Attributes: `name`, `votesPerShare`, `isVotingClass`

#### Holding — revised
The ownership record for a quantity of shares of one class held by a shareholder as of a given date. Snapshots reference immutable holding facts, never mutable current holdings.

Attributes: `quantity`, `asOf`

#### RecordDateSnapshot — new
Immutable accepted evidence of holdings as of the record date for exactly one AGM, from one authoritative source registry in the normal case. Distinguishes accepted evidence from the effective entitlement baseline; multi-source reconciliation is unresolved.

Attributes: `snapshotId`, `version`, `recordDate`, `obtainedAt`, `acceptedAt`, `sourceReference`, `validationStatus`

#### ShareholderInformationExchange — new
An immutable accepted evidence version of shareholder information received from a source organization (reference date distinct from receipt date). Receipt is distinct from validation and from effective rights.

Attributes: `exchangeId`, `sourceOrganizationReference`, `sourceRecordReference`, `scope`, `informationCategories`, `referenceDate`, `sourceVersion`, `receivedAt`, `integrityEvidenceReference`, `validationDisposition`, `limitations`, `acceptedAt`, `predecessorReference`

#### ShareholderInformationReconciliation — new
Immutable accepted disposition evidence for discrepancies/corrections between exchange evidence; never changes effective rights automatically. Unresolved, resolved and authorized dispositions are distinct.

Attributes: `reconciliationId`, `originalEvidenceReferences`, `correctionEvidenceReferences`, `discrepancyDescription`, `affectedArtifactReferences`, `findings`, `authorityReference`, `disposition`, `recordedAt`, `verificationReferences`, `predecessorReference`

#### VotingEntitlement — revised
The number of votes a shareholder may cast at a meeting, derived from holdings and share-class weights at the record date. Each established entitlement references exactly one accepted RecordDateSnapshot and an identifiable applicable rule basis. Missing information is never treated as zero entitlement.

Attributes: `shares`, `votes`

#### VetoRight — unchanged
(Not in workbook – drafted from diagram.) A right attached to a ShareClass that allows its holders to file a Veto, with a scope and validity.

Attributes: `scope`, `validUntil`

#### Veto — unchanged
(Not in workbook – drafted from diagram.) A filed objection exercising a VetoRight that blocks a vetoable Resolution.

Attributes: `filedAt`, `reason`, `status`

### Company and meeting

#### Company — unchanged
(Not in workbook – drafted from diagram.) The company that issues share classes and convenes AGMs.

Attributes: `name`, `registrationNo`, `jurisdiction`

#### AnnualGeneralMeeting — revised
The AGM, with a date, a record date, a status, an agenda and deadlines. Has a stable identity and company context, meeting date/time/timezone, an externally established record date (unknown while in draft) and a preparation/lifecycle status that cannot be edited arbitrarily. Existing agenda and deadlines are preserved. Voting-session lifecycle is separate from the meeting status.

Attributes: `date`, `recordDate`, `status`, `identity†`, `time†`, `timeZone†`

#### AGMAdministrators — on hold (CR-DM-001)
A company staff member or service provider who organises the meeting: setting up the agenda, deadlines and participant access. **CR-DM-001 is on hold – this definition and its associations are unchanged.**

#### BoardOfDirectors — unchanged
The governing body of the company. It calls the AGM and puts resolutions on the agenda. Board origin of a proposal or resolution is optional; other entitled proposers exist. May be the principal of an OrganizationalAuthorization (representation unvalidated).

#### LegalCounsel — revised
A lawyer, law firm or the law department of the company advising the company and checking resolutions for legal compliance. Includes authorized compliance officers for this role without assuming every lawyer has permission; accountable reviewer of proposals, voting configurations and procedural compliance.

#### Deadline — unchanged
A cut-off time for voting, proxy changes or veto filing. Remains the authority for cut-offs; sessions and configurations reference it rather than copying it.

Attributes: `type`, `cutoff`

#### OperationalException — new
A case recording an operational issue, inconsistency or exceptional situation during the voting process for exactly one AGM. Status: Open, Under Investigation, Escalated, Awaiting Verification, Closed; disposition is distinct from status. References exact historical versions, grants no override authority and does not block voting automatically.

Attributes: `caseId`, `category`, `observedAt`, `registeredAt`, `status`, `description`, `potentialImpact`, `disposition`, `evidenceReferences`, `responsiblePartyReference`, `verificationReferences`, `closedAt`

#### ComplianceIssue — new
A tracked compliance issue (open / in assessment / awaiting action / awaiting verification / closed). May exist without an assessment or operational exception; closed does not imply corrected or legally compliant.

Attributes: `issueId`, `classification`, `description`, `observedAt`, `recordedAt`, `status`, `potentialImpact`, `evidenceReferences`, `responsibleRecipient`, `requestedAction`, `disposition`, `verificationReferences`, `closedAt`

#### ProceduralComplianceAssessment — new
An immutable human assessment of procedural compliance for exactly one AGM against exact historical conditions and evidence; findings are scoped observations, not legal certification.

Attributes: `assessmentId`, `scope`, `reviewerReference`, `authorityReference`, `assessedAt`, `procedureReferences`, `evidenceReferences`, `findings`, `conclusion`, `limitations`, `predecessorReference`

### Proposals and review

#### Proposal — new
A submitted prepared matter put forward for shareholder consideration, with stable identity, submission time and status, exactly one target AGM, an identified proposer and a submitting Party. Title and content are authoritative on the accepted ProposalVersion; the Proposal shows derived current values. Creating a proposal does not automatically create a resolution.

Attributes: `identity†`, `submittedAt†`, `submissionStatus†`, `/title (derived)`, `/content (derived)`

#### ProposalVersion — new
An immutable accepted content snapshot of a Proposal (title, content, fixed document references, amendment reason, actor/authority evidence, optional predecessor). A proposal has 1..* accepted versions, at most one current accepted version (distinct from the published version).

Attributes: `versionId`, `versionNumber`, `title`, `content`, `acceptedAt`, `amendmentReason`, `actorAuthorityEvidence†`, `documentReferences†`, `predecessor†`

#### SupportingDocument — new
Identifiable submitted supporting material with a title/reference. Belongs to exactly one Proposal; replacing a document creates a new document identity.

Attributes: `title†`, `reference†`

#### ProposalComplianceReview — new
An identifiable immutable assessment of exactly one ProposalVersion by an authorized reviewer. Subsequent assessments are new records; no automatic clearance.

Attributes: `reviewId`, `reviewerReference`, `authorityReference`, `assessedAt`, `scope`, `requirementReferences`, `evidenceReferences`, `findings`, `conclusion`, `limitations`, `predecessorReference`

#### ProposalReviewFeedback — new
Feedback arising from exactly one ProposalComplianceReview (requested action, recipient, status, response evidence, optional resulting ProposalVersion distinct from the reviewed version).

Attributes: `feedbackId`, `findingReference`, `requestedAction`, `permittedRecipientReference`, `recordedAt`, `status`, `responseEvidenceReferences`, `resultingVersionReference`

### Resolution, configuration and sessions

#### Resolution — revised
An agenda item put to a vote, with its type, required majority and whether it can be vetoed. Retains an immutable published content identity and an optional exact ProposalVersion source. Type/majority/veto attributes must agree with the bound VotingConfiguration – no competing authoritative values.

Attributes: `number`, `title`, `type`, `requiredMajority`, `vetoable`

#### VotingConditionSet — new
An immutable accepted version of human-established voting conditions for exactly one AGM (working assumption), optionally scoped to one resolution; no automatic legal inference; drafts are distinct from accepted versions; unresolved conflicts block use.

Attributes: `conditionSetId`, `version`, `scope†`, `resolutionScope†`, `conditionEntries†`, `establishmentAuthorityEvidence†`, `recordedBy`, `recordedAt`, `predecessorReference`

#### VotingConfiguration — new
An identifiable immutable accepted configuration version for one resolution: allowed choices, rule references, majority/weighting/veto/eligibility conditions, opening times and acceptedAt. Draft revisions create new accepted versions; a published version is never changed in place. Operational use requires at least one accepted VotingConditionSet.

Attributes: `configurationId`, `version`, `applicablePeriod†`, `allowedChoices†`, `establishedRuleReferences†`, `conditions†`, `openingTimes†`, `acceptedAt`

#### VotingConfigurationReview — new
An immutable accepted assessment of exactly one VotingConfiguration version against one or more exact VotingConditionSet versions; corrections create new assessments.

Attributes: `reviewId`, `reviewerAuthorityReference†`, `assessedAt`, `scope`, `findings`, `conclusion`, `evidenceReferences`, `limitations`, `predecessorReference`

#### VotingPublication — new
The effective publication record binding one resolution's exact content identity (optionally a ProposalVersion), one accepted VotingConfiguration, the exact permitted SupportingDocument set, audience scope, publication time and authorization evidence references. One effective publication per resolution in the normal procedure.

Attributes: `publicationId†`, `audienceScope`, `publishedAt†`, `authorizationEvidenceReferences†`

#### VotingSession — new
A resolution-specific permitted voting period and its lifecycle (Scheduled → Open → Closed), bound to an exact publication/configuration. The deadline is a hard acceptance gate; no ordinary reopening; no automatic tally or result publication.

Attributes: `sessionId`, `periodKind`, `scheduledStart`, `scheduledEnd`, `recordedStatus`, `openedAt`, `closedAt`, `effectiveOrderingReferences†`

### Voting, counting and results

#### Ballot — unchanged
(Not in workbook – drafted from diagram.) A shareholder's submission for an AGM that contains VoteInstructions.

Attributes: `status`, `lastRevisedAt`

#### VoteInstruction — revised
A versioned choice (For, Against or Abstain) on one resolution, cast by the shareholder or by a proxy holder. Represents an actual accepted voting choice, distinct from an assigned institutional directive; where relevant it identifies the applicable voting allocation, assigned instruction version, historical ProxyVersion and the actual initiating/executing actor. Identifies exactly one accepting session for newly accepted votes.

Attributes: `choice`, `version`, `submittedAt`, `status`, `executionAttribution`

#### VoteCountingRecord — new
A record of the treatment of an exact VoteInstruction version during tallying, associated with the relevant ResolutionOutcome (counted, or excluded with no counted weight). Evidence originates from actual tally processing; tally versions are never combined.

Attributes: `countingRecordId`, `countingStatus`, `countedWeight`, `exclusionReason`, `tallyReference`, `countedAt`

#### ResolutionOutcome — revised
The weighted tally and final result of a resolution, including whether it was blocked by a veto. An identifiable immutable tally version with exact input basis and calculation time; formal establishment state/evidence is recorded separately from the immutable calculation facts.

Attributes: `votesFor`, `votesAgainst`, `abstentions`, `result`, `tallyVersion†`, `inputBasis†`, `calculatedAt†`, `establishmentState†`, `establishmentEvidence†`

#### ResultPublication — new
A release of exactly one formally established outcome version to an audience scope with authorization evidence. At most one effective release per resolution/audience under the normal procedure; correction/retraction unresolved.

Attributes: `publicationId`, `publishedAt`, `audienceScope`, `authorizationEvidenceReference`, `permittedDocumentationReferences`

#### ResultVerificationRecord — new
An immutable independent assessment of an exact outcome version by a reviewer under a mandate (method, scope, exact evidence, findings, conclusion, limitations, predecessor). Confers no authority by itself and is distinct from formal establishment evidence.

Attributes: `verificationRecordId`, `responsibleAuthority`, `evidenceReferences`, `recordedAt`, `findingDisposition†`, `formalEstablishmentEvidence†`, `method†`, `scope†`, `conclusion†`, `limitations†`, `predecessorReference†`

#### VerificationFinding — new
A specific discrepancy and its disposition arising from exactly one originating ResultVerificationRecord. Transition history is preserved through audit; accepted assessments are never overwritten. May relate many-to-many to operational and compliance issues.

Attributes: `findingId`, `classification`, `description`, `evidenceReferences`, `observedAt`, `recordedAt`, `potentialImpact`, `status`, `responsibleRecipient`, `requestedAction`, `disposition`, `verificationReferences`, `closedAt`

#### VoteScrutineer — revised
Designated individuals who verify the validity of votes and proxies, counts them and certifies the result of a resolution. Holds an assigned mandate with scope and validity – no blanket access. (Original diagram label: VotingScrutineers – owner-approved reconciliation; both labels retained.)

Attributes: `≡ original diagram label: VotingScrutineers`

### Audit

#### AuditEntry — revised
An immutable, tamper-evident record of a governance event identifying affected artifacts, responsible actors, applicable authority, event time, effective ordering and operation outcome. Includes meeting-preparation events and exact review, assessment, finding, notification and reconciliation transitions. Original timestamp/action/hash/previousHash retained.

Attributes: `timestamp`, `action`, `hash`, `previousHash`, `eventId`, `eventType`, `occurredAt`, `effectiveAt`, `effectiveOrdering`, `initiatingActor`, `executingActorOrOperation`, `affectedShareholder`, `affectedArtifactVersion`, `authorityEvidence`, `outcome`

#### AuditTrail — unchanged
(Not in workbook – drafted from diagram.) The ordered, hash-chained collection of AuditEntries.

Attributes: `timestamp`, `action`, `hash`, `previousHash`

## Relationships

Multiplicity convention: *From end* = number of From-instances per one To-instance; *To end* = number of To-instances per one From-instance. Existing associations keep their original names; new associations are unnamed in the workbook.

| # | From | To | Type | Name | From end | To end | Navigability | CR | Constraint / note |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Shareholder | Party | generalization | — | — | — | is-a | baseline |  |
| 2 | Representative | Party | generalization | — | — | — | is-a | baseline |  |
| 3 | IndividualShareholder | Shareholder | generalization | — | — | — | is-a | baseline |  |
| 4 | InstitutionalShareholder | Shareholder | generalization | — | — | — | is-a | baseline |  |
| 5 | Company | ShareClass | association | issues | 1 | 1..* | → | baseline |  |
| 6 | Company | AnnualGeneralMeeting | association | convenes | 1 | 0..* | → | baseline |  |
| 7 | AnnualGeneralMeeting | Resolution | composition | agenda | 1 | 1..* | → | baseline |  |
| 8 | AnnualGeneralMeeting | Deadline | composition | enforces | 1 | 1..* | → | baseline |  |
| 9 | Shareholder | Holding | association | owns | 1 | 0..* | → | baseline |  |
| 10 | Holding | ShareClass | association | of | * | 1 | → | baseline |  |
| 11 | Shareholder | VotingEntitlement | association | has | 1 | 0..* | → | baseline |  |
| 12 | VotingEntitlement | AnnualGeneralMeeting | association | for | * | 1 | → | baseline |  |
| 13 | VotingEntitlement | ShareClass | association | weighted by | * | 1 | → | baseline |  |
| 14 | Shareholder | Proxy | association | grants | 1 | 0..* | → | baseline |  |
| 15 | Proxy | Representative | association | appoints | * | 1 | → | baseline |  |
| 16 | Proxy | AnnualGeneralMeeting | association | valid for | * | 1 | → | baseline |  |
| 17 | Shareholder | Ballot | association | submits | 1 | 0..* | → | baseline |  |
| 18 | Ballot | AnnualGeneralMeeting | association | for | * | 1 | → | baseline |  |
| 19 | Ballot | VoteInstruction | composition | contains | 1 | 0..* | → | baseline |  |
| 20 | VoteInstruction | Resolution | association | on | * | 1 | → | baseline |  |
| 21 | VoteInstruction | Proxy | association | cast under | * | 0..1 | → | baseline |  |
| 22 | ShareClass | VetoRight | association | carries | 1 | 0..* | → | baseline |  |
| 23 | VetoRight | Veto | association | exercised as | 1 | 0..* | → | baseline |  |
| 24 | Veto | Resolution | association | blocks | * | 1 | → | baseline |  |
| 25 | AuditEntry | VoteInstruction | dependency (records) | records | — | — | → | baseline |  |
| 26 | AuditEntry | Proxy | dependency (records) | records | — | — | → | baseline |  |
| 27 | AuditEntry | Veto | dependency (records) | records | — | — | → | baseline |  |
| 28 | ShareRegistry | ShareClass | association | maintains | 1 | 1..* | → | baseline |  |
| 29 | AGMAdministrators | AnnualGeneralMeeting | association | coordinate | — | — | → | baseline |  |
| 30 | AGMAdministrators | Company | association | work for | — | — | → | baseline |  |
| 31 | LegalCounsel | Company | association | advises | — | — | → | baseline |  |
| 32 | LegalCounsel | Resolution | association | check | — | — | → | baseline |  |
| 33 | VoteScrutineer | AuditTrail | association | supervise | — | — | → | baseline |  |
| 34 | VoteScrutineer | ResolutionOutcome | association | supervise | — | — | → | baseline |  |
| 35 | AuditTrail | AuditEntry | composition | contains | 1 | 0..* | → | baseline |  |
| 36 | BoardOfDirectors | Company | association | — | — | — | → | baseline |  |
| 37 | BoardOfDirectors | Resolution | association **(modified)** | proposes | 0..1 | 0..* | → | CR-DM-020 | Board origin optional (was 1); agenda association preserved |
| 38 | Resolution | ResolutionOutcome | association **(modified)** | yields | 1 | 0..* | → | CR-DM-047 | was 0..1; now immutable outcome/tally versions |
| 39 | AnnualGeneralMeeting | OperationalException | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-003 |  |
| 40 | AnnualGeneralMeeting | Proposal | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-004 |  |
| 41 | AnnualGeneralMeeting | RecordDateSnapshot | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-005 |  |
| 42 | AssignedVotingInstruction | OrganizationalAuthorization | association **(new)** | — | unresolved | unresolved | unspecified | CR-DM-007 |  |
| 43 | AssignedVotingInstruction | Proxy | association **(new)** | — | unresolved | unresolved | unspecified | CR-DM-008 |  |
| 44 | AssignedVotingInstruction | Representative | association **(new)** | — | unresolved | unresolved | unspecified | CR-DM-009 |  |
| 45 | AssignedVotingInstruction | Resolution | association **(new)** | — | unresolved | unresolved | unspecified | CR-DM-010 |  |
| 46 | AssignedVotingInstruction | Shareholder | association **(new)** | — | unresolved | unresolved | unspecified | CR-DM-011 |  |
| 47 | AssignedVotingInstruction | VotingAllocation | association **(new)** | — | unresolved | unresolved | unspecified | CR-DM-012 |  |
| 48 | AuditEntry | AssignedVotingInstruction | association **(new)** | — | unresolved | unresolved | unspecified | CR-DM-014 |  |
| 49 | AuditEntry | OrganizationalAuthorization | association **(new)** | — | unresolved | unresolved | unspecified | CR-DM-015 |  |
| 50 | AuditEntry | ProxyVersion | association **(new)** | — | unresolved | unresolved | unspecified | CR-DM-016 |  |
| 51 | BoardOfDirectors | OrganizationalAuthorization | association **(new)** | — | 0..1 | unresolved | unspecified | CR-DM-018 | {xor principal} |
| 52 | BoardOfDirectors | Proposal | association **(new)** | — | 0..1 | 0..* | unspecified | CR-DM-019 |  |
| 53 | Deadline | VotingConfiguration | association **(new)** | — | 0..* | 0..* | unspecified | CR-DM-022 |  |
| 54 | Deadline | VotingSession | association **(new)** | — | 0..* | 0..* | unspecified | CR-DM-023 |  |
| 55 | InstitutionalShareholder | OrganizationalAuthorization | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-025 | {xor principal} |
| 56 | OperationalException | AuditEntry | association **(new)** | — | 0..1 | 0..* | unspecified | CR-DM-027 | {case-specific entry: exactly 1} |
| 57 | Party | OrganizationalAuthorization | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-029 |  |
| 58 | Party | Proposal | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-030 |  |
| 59 | Proposal | ProposalVersion | association **(new)** | — | 1 | 1..* | unspecified | CR-DM-032 | {≤1 current accepted version} |
| 60 | Proposal | Resolution | association **(new)** | — | 0..1 | 0..1 | unspecified | CR-DM-033 |  |
| 61 | Proposal | SupportingDocument | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-034 |  |
| 62 | ProposalVersion | Resolution | association **(new)** | — | 0..1 | 0..1 | unspecified | CR-DM-036 |  |
| 63 | ProposalVersion | SupportingDocument | association **(new)** | — | 1..* | 0..* | unspecified | CR-DM-037 | {same proposal} |
| 64 | ProposalVersion | VotingPublication | association **(new)** | — | 0..1 | 0..* | unspecified | CR-DM-038 |  |
| 65 | Proxy | ProxyVersion | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-040 |  |
| 66 | ProxyVersion | VotingAllocation | association **(new)** | — | unresolved | unresolved | unspecified | CR-DM-042 |  |
| 67 | RecordDateSnapshot | Holding | association **(new)** | — | unresolved | 0..* | unspecified | CR-DM-044 |  |
| 68 | RecordDateSnapshot | VotingEntitlement | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-045 |  |
| 69 | Resolution | VotingConfiguration | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-048 |  |
| 70 | Resolution | VotingPublication | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-049 | {≤1 effective} |
| 71 | Resolution | VotingSession | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-050 |  |
| 72 | ResolutionOutcome | ResultPublication | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-052 |  |
| 73 | ResolutionOutcome | ResultVerificationRecord | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-053 |  |
| 74 | ResolutionOutcome | VoteCountingRecord | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-054 |  |
| 75 | ShareRegistry | RecordDateSnapshot | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-058 |  |
| 76 | SupportingDocument | VotingPublication | association **(new)** | — | 0..* | 0..* | unspecified | CR-DM-060 |  |
| 77 | VoteInstruction | AssignedVotingInstruction | association **(new)** | — | unresolved | unresolved | unspecified | CR-DM-063 |  |
| 78 | VoteInstruction | OrganizationalAuthorization | association **(new)** | — | unresolved | unresolved | unspecified | CR-DM-064 |  |
| 79 | VoteInstruction | Party | association **(new)** | — | unresolved | unresolved | unspecified | CR-DM-065 |  |
| 80 | VoteInstruction | ProxyVersion | association **(new)** | — | 0..* | 0..1 | unspecified | CR-DM-066 |  |
| 81 | VoteInstruction | VoteCountingRecord | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-067 |  |
| 82 | VoteInstruction | VotingAllocation | association **(new)** | — | unresolved | unresolved | unspecified | CR-DM-068 |  |
| 83 | VotingAllocation | Holding | association **(new)** | — | unresolved | unresolved | unspecified | CR-DM-070 |  |
| 84 | VotingAllocation | Proxy | association **(new)** | — | unresolved | unresolved | unspecified | CR-DM-071 |  |
| 85 | VotingAllocation | Resolution | association **(new)** | — | unresolved | unresolved | unspecified | CR-DM-072 |  |
| 86 | VotingAllocation | ShareClass | association **(new)** | — | unresolved | unresolved | unspecified | CR-DM-073 |  |
| 87 | VotingAllocation | VotingEntitlement | association **(new)** | — | unresolved | unresolved | unspecified | CR-DM-074 |  |
| 88 | VotingConfiguration | VotingPublication | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-076 |  |
| 89 | VotingConfiguration | VotingSession | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-077 |  |
| 90 | VotingPublication | VotingSession | association **(new)** | — | 0..1 | 0..* | unspecified | CR-DM-080 | {1 applicable before opening} |
| 91 | VotingSession | VoteInstruction | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-082 |  |
| 92 | ProposalVersion | ProposalComplianceReview | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-095 |  |
| 93 | ProposalComplianceReview | ProposalReviewFeedback | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-096 |  |
| 94 | LegalCounsel | ProposalComplianceReview | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-097 |  |
| 95 | ProposalReviewFeedback | ProposalVersion | association **(new)** | — | 0..* | 0..1 | unspecified | CR-DM-098 | {resulting ≠ reviewed version} |
| 96 | ProposalComplianceReview | VotingPublication | association **(new)** | — | 0..* | 0..* | unspecified | CR-DM-099 |  |
| 97 | AnnualGeneralMeeting | VotingConditionSet | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-100 |  |
| 98 | Resolution | VotingConditionSet | association **(new)** | — | 0..1 | 0..* | unspecified | CR-DM-101 |  |
| 99 | VotingConditionSet | VotingConfiguration | association **(new)** | — | 0..* | 0..* | unspecified | CR-DM-102 | {operational config needs ≥1} |
| 100 | VotingConfiguration | VotingConfigurationReview | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-103 |  |
| 101 | VotingConditionSet | VotingConfigurationReview | association **(new)** | — | 1..* | 0..* | unspecified | CR-DM-104 |  |
| 102 | LegalCounsel | VotingConfigurationReview | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-105 |  |
| 103 | VotingConfigurationReview | VotingPublication | association **(new)** | — | 0..* | 0..* | unspecified | CR-DM-106 |  |
| 104 | AnnualGeneralMeeting | ProceduralComplianceAssessment | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-107 |  |
| 105 | LegalCounsel | ProceduralComplianceAssessment | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-108 |  |
| 106 | AnnualGeneralMeeting | ComplianceIssue | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-109 |  |
| 107 | ProceduralComplianceAssessment | ComplianceIssue | association **(new)** | — | 0..* | 0..* | unspecified | CR-DM-110 |  |
| 108 | OperationalException | ComplianceIssue | association **(new)** | — | 0..* | 0..* | unspecified | CR-DM-111 |  |
| 109 | ComplianceIssue | AuditEntry | association **(new)** | — | 0..1 | 0..* | unspecified | CR-DM-112 |  |
| 110 | ResultVerificationRecord | VerificationFinding | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-113 |  |
| 111 | VerificationFinding | OperationalException | association **(new)** | — | 0..* | 0..* | unspecified | CR-DM-114 |  |
| 112 | VerificationFinding | ComplianceIssue | association **(new)** | — | 0..* | 0..* | unspecified | CR-DM-115 |  |
| 113 | VerificationFinding | AuditEntry | association **(new)** | — | 0..1 | 0..* | unspecified | CR-DM-116 |  |
| 114 | VoteScrutineer | ResultVerificationRecord | association **(new)** | — | 0..1 | 0..* | unspecified | CR-DM-117 | {independent assessment: exactly 1} |
| 115 | AnnualGeneralMeeting | ShareholderInformationExchange | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-118 |  |
| 116 | ShareholderInformationExchange | RecordDateSnapshot | association **(new)** | — | 1..* | 0..* | unspecified | CR-DM-119 |  |
| 117 | AnnualGeneralMeeting | ShareholderInformationReconciliation | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-120 |  |
| 118 | ShareholderInformationExchange | ShareholderInformationReconciliation | association **(new)** | — | 1..* | 0..* | unspecified | CR-DM-121 |  |
| 119 | ShareholderInformationReconciliation | OperationalException | association **(new)** | — | 0..* | 0..* | unspecified | CR-DM-122 |  |
| 120 | ShareholderInformationReconciliation | AuditEntry | association **(new)** | — | 0..1 | 0..* | unspecified | CR-DM-123 |  |
| 121 | Representative | AuthorizationNotification | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-124 |  |
| 122 | Shareholder | AuthorizationNotification | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-125 |  |
| 123 | AnnualGeneralMeeting | AuthorizationNotification | association **(new)** | — | 1 | 0..* | unspecified | CR-DM-126 |  |
| 124 | ProxyVersion | AuthorizationNotification | association **(new)** | — | 0..1 | 0..* | unspecified | CR-DM-127 |  |
| 125 | AssignedVotingInstruction | AuthorizationNotification | association **(new)** | — | 0..1 | 0..* | unspecified | CR-DM-128 |  |
| 126 | AuthorizationNotification | AuditEntry | association **(new)** | — | 0..1 | 0..* | unspecified | CR-DM-129 |  |

## Rules that the notation cannot show

- Immutable records (ProposalVersion, ProxyVersion, VotingConfiguration, VotingConditionSet, RecordDateSnapshot, ShareholderInformationExchange/Reconciliation, ResolutionOutcome tally versions, all review/assessment/notification records) are never overwritten; corrections create new versions.
- Votes accepted earlier keep the authority evidence valid at acceptance; new operations use current authority.
- Individual shareholders receive no institutional management permissions; Proxy ≠ Representative; AssignedVotingInstruction ≠ VoteInstruction.
- Resolution majority/type/veto attributes must agree with the bound VotingConfiguration.
- Related review, issue, exception, session and publication records must share the same AGM and compatible scope.
- No class other than those named in the workbook is given voting, certification or authorization rights; no review/verification record confers authority by itself.

## Open decisions and assumptions for human review

1. **CR-DM-001 on hold.** AGMAdministrators was not changed. Dependent items *reported, not implemented*: the "assigned company/meeting scope, not an unrestricted role" clause, and any extension of OrganizationalAuthorization for company-scoped administration (CR-DM-028). CR-DM-002 (AGM) is implemented only for AGM-specific clauses.
2. **Unresolved multiplicities (shown as `?`/"unresolved", not guessed):** all AssignedVotingInstruction associations (to OrganizationalAuthorization, Proxy, Representative, Resolution, Shareholder, VotingAllocation); AuditEntry ↔ AssignedVotingInstruction / OrganizationalAuthorization / ProxyVersion; ProxyVersion ↔ VotingAllocation; VoteInstruction ↔ AssignedVotingInstruction / OrganizationalAuthorization / Party / VotingAllocation; VotingAllocation ↔ Holding / Proxy / Resolution / ShareClass / VotingEntitlement; Board → OrganizationalAuthorization (authorization-side count); RecordDateSnapshot → Holding (snapshot-side end: "one snapshot *or* immutable shared source record").
3. **InstitutionalShareholder end of OrganizationalAuthorization.** CR-DM-025 states exactly 1 institutional shareholder per authorization, while CR-DM-018/CR-DM-025 also ask for an optional Board principal with an exclusive principal context ("generalize the mandatory end only as necessary"). The diagram keeps `1` as stated and marks both associations `{xor principal}`; the exact representation needs validation.
4. **Board → Resolution (CR-DM-020):** Board end changed from 1 to 0..1; Resolution end shown as 0..* ("Board 0..* resolutions"). The original diagram had no clear Resolution-end label for this edge.
5. **Resolution → ResolutionOutcome (CR-DM-047):** 0..1 changed to 0..* (immutable tally versions); existing association amended, not duplicated.
6. **Attribute names marked `†`** are derived from CR wording; the workbook gives no identifier. No attribute types are specified anywhere in the workbook, so none are shown.
7. **VoteScrutineer:** the glossary name `VoteScrutineer` replaces the diagram label `VotingScrutineers` (CR-DM-092, owner-approved); both labels are kept.
8. **Company-scoped authority gap:** S06 asks that the existing authorization model support company-scoped review authority (LegalCounsel reviews). No company-level OrganizationalAuthorization association exists in the workbook; this is reported, not invented.
9. **Other workbook decisions still open** (see workbook sheet 14): effective-ordering/legal rules, deadline inclusivity and session reopening (VotingSession), exception closure roles, counting formulas and certification authority, multi-source snapshot reconciliation, multiple-resolution proposals, automatic-revision rollback, retention/data rights. None were resolved here.
10. **Classes not covered by the workbook** (Party, Shareholder, Representative, Individual/InstitutionalShareholder, Company, ShareClass, VetoRight, Veto, Ballot, AuditTrail) were left unchanged in the diagram; their glossary text is drafted from the diagram.
11. **Layout:** positions and line routing were generated automatically; open the `.drawio` file to tidy individual lines.