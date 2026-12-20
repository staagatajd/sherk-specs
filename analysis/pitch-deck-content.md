# SHERK pitch deck

[Open the editable PowerPoint](Pitch%20Deck.pptx)

**Audience and decision.** The pitch invites Visayas State University (VSU) representatives to help prepare a campus pilot. The tagline and invitation are proposed wording based on the project scope. The deck makes no claim that VSU has committed to a pilot.

**Evidence boundary.** This draft uses the latest non-proposed specifications in `sherk-specs` at `4038cb1ef792b2f8035382c58e9a318e538ad1e1`. Commit `136e790` refers to approved specifications collectively. The repository has no itemized sign-off record or approval tag. The [requirements procedure](LT3-Procedure4-Requirements.md#L7-L13) names the latest business logic and the Markdown findings. The [use case procedure](LT3-Procedure5-UseCaseModeling.md#L7-L13) links those requirements to the use cases. This is the basis for selecting the four substantive sources below. The earlier CSV, v1.0, proposed v1.1, manuscript draft and manuscript template supply no pitch claims.

**Type and visuals.** Use **Arial** as the primary sans-serif for titles, figures and body copy. Use **Georgia Italic** for the tagline, buyer question and pilot request. Body slides use 35 pt titles and 18–21 pt supporting text. The listing diagram uses editable PowerPoint labels and arrows. No approved product screenshots were available.

Red brackets identify gaps on slides 1, 4, 5 and 6. The PowerPoint speaker notes include presentation cues and sources.

## 1. SHERK

**Find campus goods and reach the seller**

A web marketplace for the Visayas State University (VSU) community. Team **Far Far Away**.

**Evidence.** [Business logic v1.1, positioning](business-logic-v1.1.md#L3-L7) names SHERK, the team and the buyer journey. [Business requirements, title and team](business-requirements.md#L3-L4) identify the project and audience.

**Gap.** Confirm a team email or other public contact channel. The specifications provide no official tagline or team address. The privacy and seller authorization contacts serve different purposes.

## 2. A campus post can outlast the offer

*Is this textbook still available?*

Scattered offers can leave a buyer contacting a seller about a book someone else has already reserved. In a study of **217 potential online book shoppers**, familiarity with the seller and trust in the seller were associated with intentions to inquire and buy.

**Evidence.** [Business logic v1.1, positioning](business-logic-v1.1.md#L3-L7) describes scattered posts. The [launch checks](business-logic-v1.1.md#L51-L56) supply the textbook example. [Sense Making, Social](../planning/sense-making.md#L13) reports Gefen (2000). The question illustrates a scenario. The study measured intentions and does not establish how often VSU buyers encounter stale listings.

## 3. One listing tracks a textbook through pickup

Sellers post a photo, price and pickup area. Guests can search and filter by category and price. Eligible buyers sign in with Google to message sellers privately. Members can report a listing or message for review.

| Listing status | What the buyer and seller can do |
| --- | --- |
| Available | Buyers can find the book and start an inquiry. |
| Reserved | New inquiries stop. Existing participants can coordinate pickup. The seller can reopen the listing if pickup falls through. |
| Sold | After pickup the seller marks the book sold. Participants can read the conversation. |

**Evidence.** [Functional requirements 1 and 3–7](business-requirements.md#L33-L54) and [use cases A and C–G](use-case-model.md#L140-L171) define access, search, publishing, messaging, availability and moderation. [Business logic v1.1](business-logic-v1.1.md#L41-L56) supplies the status rules and textbook scenario. The diagram follows one pickup and omits withdrawal and expiry for clarity.

## 4. Campus selling and mobile shopping

*Could a mobile marketplace connect VSU sellers with campus buyers?*

| Figure | Population and period | Evidence in Sense Making |
| --- | --- | --- |
| **34** | Income-generating projects VSU monitored in 2025, including food and agricultural production | [Political, Yepes (2026)](../planning/sense-making.md#L34) |
| **31.6%** | Eastern Visayas internet users who bought goods or services online in 2024 | [Social, Philippine Statistics Authority](../planning/sense-making.md#L11) |
| **70.4%** | Eastern Visayas online purchasers aged 10 or older who used a smartphone to buy online in 2024 | [Technological, Philippine Statistics Authority](../planning/sense-making.md#L16) |

The [Society of Agribusiness Students fundraising booth](../planning/sense-making.md#L12) gives the presenter a campus example. The regional figures are preliminary and use different denominators.

**Gap.** There is no supported campus market size or adoption estimate. Do not count the projects as sellers or apply regional percentages to the VSU population.

## 5. Buyers pay sellers directly

**On SHERK.** Sellers list their goods and prices. Buyers and sellers agree privately on a meeting point.

**At pickup.** The buyer can inspect the item before paying the seller. The MVP excludes payment processing, shipping and delivery.

**Evidence.** [Business logic v1.1, scope](business-logic-v1.1.md#L5-L7), [requirements, scope item −8 and functions 4–5](business-requirements.md#L29-L47) and [use cases D–E](use-case-model.md#L154-L162) establish the transaction model.

**Gap.** The [requirements procedure](LT3-Procedure4-Requirements.md#L13) references `planning/feasibility-analysis.md`, which is absent at this revision. The deck cannot verify a revenue model, fee policy, cost recovery plan or financial results. A seller’s item price says nothing about platform revenue.

## 6. Far Far Away’s work on SHERK

The team defined the MVP requirements and mapped what happens when a buyer misses a pickup. The seller can reopen the listing.

- **Launch owner.** Confirm membership rules with VSU and assign a report reviewer.
- **System administrator.** Check service monitoring and restore a scheduled backup.

**Evidence.** [Business requirements, team and launch checks](business-requirements.md#L3-L28), [use case model, team](use-case-model.md#L3-L4), [flow F](use-case-model.md#L163-L166) and [business logic v1.1, responsibilities](business-logic-v1.1.md#L19-L27) document the work and required duties.

**Gap.** The specifications do not identify assignees or individual credentials. These are responsibilities before launch. No one is presented as having filled a role or completed its checks.

## 7. Help pilot SHERK at VSU

Confirm which email domains qualify for membership. Name a VSU contact to verify sellers outside those domains.

**What the pilot would measure**

1. How many listings receive a buyer inquiry within seven days of posting? Count each qualifying listing once.
2. How many listings do sellers mark as sold after pickup? Report these separately as seller-reported exchanges.

**Evidence.** [Business logic v1.1, launch checks and pilot evidence](business-logic-v1.1.md#L51-L58), [launch check −5](business-requirements.md#L26), [functional requirement 9](business-requirements.md#L57-L58) and [use case I](use-case-model.md#L175-L177) define the request and measures. Both counts are prospective. Neither verifies a payment.
