# Use Case Model

TITLE: Development of a Web-based Campus Buy-and-Sell Marketplace using Next.js for the Visayas State University Community
TEAM: Far Far Away

## Diagram

```
# Use case diagram

## Use cases
A. Authenticate users
    a. Sign in with Google
    b. End the marketplace session
    c. Return to the selected listing
    d. Continue as a guest
B. Manage user accounts
    e. Approve a campus seller
    f. Configure roles and settings
    g. Suspend or reinstate an account
    h. Edit a display name
C. Find campus goods
    i. Search and filter listings
    j. View listing details
D. Publish and edit offers
    k. Publish an offer
    l. Edit an offer
    m. Confirm goods rules
    n. Enter food details
E. Arrange campus pickup
    o. Open a participant thread
    p. Start a buyer inquiry
    q. Check listing availability
F. Manage listing availability
    r. Change or confirm listing availability
    s. Expire a listing
    t. Update inquiry and thread access
G. Resolve marketplace reports
    u. Submit a report
    v. Review a report
    w. Remove a violating listing
    x. View a report outcome
H. Exercise privacy rights
    y. Request data correction or deletion
    z. Process an approved request
I. Measure pilot outcomes

## Actors
1. Guest
2. Campus Buyer
3. Campus Seller
4. Moderator
5. Marketplace Administrator
6. System Administrator
7. Authorized Privacy Staff
8. Authorized Pilot Staff
9. Google Sign-In

## Generalizations

## Communications
1 -> {A, C, H}
2 -> {A, C, E, G, H, h}
3 -> {A, C, D, F, G, H, h, o}
8 -> I
a <- 9
B <- {5, 6}
E <- 3
G <- {4, 5}
H <- 7

## Relationships
a <- A
b <- A
c <- a
d <- a
e <- B
f <- B
g <- B
h <- B
i <- C
j <- C
k <- D
l <- D
k -> m
n <- k
n <- l
E -> o
p <- o
p -> q
r <- F
s <- F
r -> t
s -> t
G -> {u, v}
w <- v
x <- G
y <- H
z <- y

## Specifications
A:
- pre-condition: The guest can open SHERK or the member has an active session.
- post-condition: The system starts an eligible member’s session, preserves guest access, or ends the active session.
- exception: If Google identity verification fails, then show a sign-in error on the sign-in page.
B:
- pre-condition: The actor is signed in with permission for the selected account action.
- post-condition: The system applies the authorized account, settings, or profile change.
- exception: If the actor lacks permission to make the change, then show an access error on the account screen.
C:
- pre-condition: The visitor can open the marketplace as a guest or a member.
- post-condition: The system shows available matches and the listing details the visitor may view.
- exception: If no available listing matches the query, then show a no-results message on the search page.
D:
- pre-condition: The seller is signed in as an eligible member.
- post-condition: The system saves the valid offer as a new listing or updates the seller’s active listing.
- exception: If required details or publishing confirmation are missing, then show what is missing on the listing editor.
E:
- pre-condition: An eligible buyer is signed in to contact a seller, or a participant is signed in to reopen a thread.
- post-condition: The buyer and seller can coordinate pickup privately within the listing’s messaging permissions.
- exception: If a buyer starts an inquiry after the listing becomes unavailable, then show the current availability on the listing page.
F:
- pre-condition: The listing exists, and the seller owns it when requesting a manual update.
- post-condition: The listing state governs its visibility, new inquiries, and access to existing threads.
- exception: If a seller requests a change that the current state disallows, then show the current status on the listing management screen.
G:
- pre-condition: An eligible member can identify the relevant listing or message, and authorized staff can review submitted reports.
- post-condition: The system records the report and its decision and applies the authorized action.
- exception: If the report lacks a reason or a listing or message reference, then show the missing information on the report form.
H:
- pre-condition: The guest or member can access SHERK.
- post-condition: The visitor can use the published request channel, and authorized staff can apply approved corrections or deletions.
- exception: If the privacy notice cannot be loaded, then show a notice availability message on the privacy page.
I:
- pre-condition: The authorized pilot staff member can access the existing listing and thread records.
- post-condition: The staff member can obtain separate totals for buyer interest and seller-reported exchanges.
- exception: If the required records are unavailable, then show a data availability message on the pilot results view.

## Basic flow
A:
1. The guest chooses Google Sign-In from SHERK or from a listing’s contact action. -> The system opens Google Sign-In and remembers the listing when one was selected.
2. The guest selects a Google account. -> {"The system verifies the Google identity and checks the hosted domain or the exact verified email against the approved entries.", "The system registers an eligible guest if needed, starts their session, and returns them to the selected listing when applicable.", "The system keeps an ineligible guest in guest mode."}
3. The member signs out. -> The system invalidates the SHERK session on the server independently of the Google session.
B:
1. The marketplace administrator confirms an out-of-domain seller’s eligibility with the VSU contact and enters the seller’s verified email. -> The system records approval for that exact address.
2. The marketplace administrator updates accounts, roles, marketplace settings, or categories. -> The system checks role permissions on the server and saves authorized changes.
3. The system administrator updates technical configuration or access controls. -> The system restricts these changes to system administrators and applies the authorized updates.
4. The marketplace administrator suspends or reinstates an account. -> {"The system hides a suspended account’s listings and blocks its posting and messaging.", "The system restores account access on reinstatement and shows only listings that still qualify."}
5. The member edits their own display name. -> The system saves the display name and keeps the sign-in email private.
C:
1. The visitor opens the marketplace. -> The system shows available listings newest first.
2. The visitor searches by keyword or filters by category, price, condition, or listing date. -> The system returns matching available listings.
3. The visitor opens a listing. -> The system shows item details, photos with equivalent text, the PHP price, condition where applicable, availability, and the general pickup area, with the seller’s display name visible only to eligible members.
D:
1. The seller starts a listing or opens their own active listing for editing. -> The system opens the editor, checks ownership for edits, and displays the permitted and prohibited goods rules before publication.
2. The seller enters one physical-goods offer for campus pickup with a title, description, category, PHP price, photo with descriptive text, and general pickup area. -> The system requires those fields and at least one photo with equivalent text.
3. The seller specifies whether the item is new or preloved where applicable and enters the portion covered by the price and last pickup date for food. -> The system checks the applicable condition and requires both food fields for food listings.
4. The seller submits the offer and confirms compliance when publishing. -> The system publishes the new offer after confirmation or saves the edits to the active listing.
E:
1. The eligible buyer selects the listing’s contact action. -> {"The system reuses the buyer’s existing thread or checks current availability on the server before opening one thread for that buyer and listing.", "The system prompts the participants at first contact to meet in a public campus area and inspect the item before paying."}
2. The buyer or seller opens an existing thread from their inbox. -> The system checks that the user is a participant and shows the current listing status.
3. The participants agree on the exact campus meeting point and arrange payment directly. -> The system keeps their text messages private and permits new messages according to the listing status.
F:
1. The seller reserves an item after agreeing on pickup, marks it sold after handoff, reopens a failed reservation, withdraws it, or confirms availability. -> The system checks ownership on the server and applies the permitted action.
2. The visitor checks an active listing. -> The system automatically expires active listings 30 days after publication or the latest explicit availability confirmation, using the earlier of that deadline and the end of the last pickup date in Philippine time for food.
3. The buyer opens a listing, including from an old link, or a participant opens a thread. -> {"The system shows available listings in search and accepts new inquiries only for those listings.", "The system keeps existing threads open for reserved listings and hides those listings from search.", "The system hides sold, withdrawn, or expired listings from search and shows their outcomes to participants in read-only threads."}
G:
1. The eligible member reports a listing or another member’s conduct, provides a reason, and identifies the relevant listing or message. -> The system records the report and its specific submitted evidence.
2. The moderator or authorized marketplace administrator reviews the submitted evidence and records a decision and reason. -> The system limits review to the submitted content and records the decision, including a dismissal when the report is unfounded.
3. The authorized reviewer removes a violating listing or refers a possible account restriction. -> {"The system hides a removed listing from search and direct links and closes its threads to new messages.", "The system routes a referred restriction to the marketplace administrator for review."}
4. The reporting member checks their report, or an affected member checks an action on their listing or account. -> The system shows the reporter their own report status and shows the affected member the applicable rule, reason, and support contact while protecting the reporter’s identity and private messages.
H:
1. The visitor opens the privacy notice before registration or to find the request channel. -> The system shows the notice and the published contact for requesting correction or deletion.
2. The authorized privacy staff member processes an approved request received through the published contact. -> The system authorizes the staff operation and applies the relevant retention and deletion rules.
I:
1. The authorized pilot staff member requests the buyer inquiry count. -> The system counts each listing once when it receives a buyer inquiry within seven days after publication, using the existing listing and thread records.
2. The authorized pilot staff member requests the sale count. -> The system counts listings marked sold by their sellers from existing listing records and labels the result as seller-reported exchanges.
```
