# Business Requirements

TITLE: Development of a Web-based Campus Buy-and-Sell Marketplace using Next.js for the Visayas State University Community
TEAM: Far Far Away

## Requirements

```
# Requirements Determination

## User Requirements
1. Users can sign up, sign in, and sign out securely.
2. Authorized administrators can manage user accounts, roles, and marketplace access.
3. Users can find available campus goods and review their price, condition, and pickup area.
4. Eligible members can publish and edit their own offers for physical goods available for campus pickup.
5. Eligible buyers can contact a seller about an available listing and arrange pickup through a private conversation.
6. Sellers can keep their listing availability current until the item is sold, withdrawn, or expired.
7. Members can report unsafe listings or conduct for review by authorized staff.
8. Users can read the privacy notice and request correction or deletion of their personal data.
9. Authorized staff can measure buyer interest and seller-reported exchanges during the pilot.
---
-1. The app will support discovery and contact on mobile screens and keep those flows usable on slower connections.
-2. The app will collect only the personal data needed for marketplace operation and prohibit its commercial sale or sharing without an appropriate legal basis and consent.
-3. The launch owner will approve and apply retention and deletion periods for accounts, listings, messages, reports, and backups before registration opens under the project’s Data Privacy Act of 2012 (RA 10173) requirements.
-4. System administrators will verify service monitoring and restore a scheduled database backup before launch, then continue monitoring and scheduled backups.
-5. The launch owner will confirm approved domains and the seller authorization contact with VSU and assign a report reviewer before launch.
-6. The launch owner will verify the phone-based textbook browse-to-contact flow, both campus membership approval paths, and ineligible users’ guest access before launch.
-7. The launch owner will verify listing state changes in search, old links, and inbox threads, both expiry rules, report handling for a prohibited listing and an abusive message, and enforcement of participant and listing ownership permissions before launch.
-8. The app will defer service listings, in-app payment processing, shipping, and delivery to a later scope review.
-9. The app will defer public seller reviews and a dedicated appeals workflow to a later scope review.

## Functional Requirements
1. Google Sign-In: The system shall allow the users to register and sign in with a verified Google identity, with the server granting membership through an approved hosted-domain claim or an individually approved verified email.
1. Marketplace Sign-Out: The system shall allow the users to sign out by invalidating their SHERK session on the server even when their Google session is still active.
1. Guest Access: The system shall allow the users to continue browsing as guests when they are ineligible for membership and return to the original listing after signing in as eligible members from its contact action.
2. Campus Seller Approval: The system shall allow the users to approve out-of-domain campus sellers as authorized administrators after confirming their eligibility with the VSU contact and recording each seller’s exact verified email.
2. Roles and Settings: The system shall allow the users to manage accounts, role assignments, marketplace settings, and listing categories as authorized administrators, with role permissions enforced on the server and technical configuration and access control settings reserved for system administrators.
2. Account Suspension: The system shall allow the users to suspend or reinstate accounts as authorized administrators, hiding suspended members’ listings and blocking posting and messaging while suspended and restoring visibility only for listings that are still eligible on reinstatement.
2. Display Name: The system shall allow the users to set or edit their own display name as members, with sign-in email addresses kept private.
3. Search and Filters: The system shall allow the users to browse available listings newest first, search by keyword, and filter by category, price, condition, and listing date.
3. Listing Details: The system shall allow the users to view public item details, photos with equivalent text, the listed PHP price, availability, and general campus pickup area, with the seller’s display name visible only to eligible members.
4. Offer Details: The system shall allow the users to publish one campus-pickup offer per listing for physical goods such as textbooks, school supplies, clothing, gadgets, or food and edit their own active listings, with each offer requiring a title, description, category, PHP price, at least one photo with descriptive text, and a general campus pickup area.
4. Condition and Food Details: The system shall allow the users to specify whether an item is new or preloved when applicable and state the portion covered by the price and the last pickup date for food.
4. Permitted Goods Confirmation: The system shall allow the users to review the permitted and prohibited goods rules and confirm compliance before publishing an offer.
5. Private Buyer Inquiry: The system shall allow the users to open one private text thread per eligible buyer and listing after the server confirms that the offer is still available and reuse that thread for later contact.
5. Participant Inbox: The system shall allow the users to open their existing threads from the inbox and view current listing status, with server access limited to the buyer and seller.
5. Pickup and Payment Coordination: The system shall allow the users to agree privately on the exact campus meeting point and arrange payment directly with each other while receiving a first-contact prompt to meet in a public campus area and inspect the item before paying.
6. Listing Status Updates: The system shall allow the users to reserve their own available listing after agreeing on pickup, mark it sold after handoff, return a reservation to available if pickup falls through, withdraw an available or reserved listing, or explicitly confirm availability, with ownership checked on the server.
6. Listing Expiry: The system shall allow the users to see accurate availability as active listings expire 30 days after publication or the latest explicit availability confirmation, with food listings expiring at the earlier of that deadline and the end of the last pickup date in Philippine time.
6. Inquiry Availability: The system shall allow the users to start inquiries only for available listings, including when opening an old link, continue existing threads while listings are reserved, and see the outcome for sold, withdrawn, or expired listings in read-only threads.
7. Report a Listing or Member: The system shall allow the users to submit a report as an eligible member by giving a reason and identifying the relevant listing or message.
7. Moderation Decisions: The system shall allow the users to review reports as moderators or authorized administrators using only the specific content submitted, record a decision and reason, dismiss unfounded reports, remove violating listings, or escalate account restrictions for administrator review.
7. Removal Enforcement: The system shall allow the users to remove violating listings as authorized staff and have their content hidden from search and direct links and their threads closed to new messages.
7. Report Outcome: The system shall allow the users to see the status of reports they submitted and, if a listing or account action affects them, see the applicable rule, reason, and support contact for follow-up while protecting the reporter’s identity and the privacy of submitted messages.
8. Privacy Notice: The system shall allow the users to read the privacy notice before registration and find the published contact for personal data correction or deletion requests.
8. Personal Data Requests: The system shall allow the users to request correction or deletion through the published channel, with authorized staff able to carry out approved requests using the applicable retention and deletion rules.
9. Buyer Inquiry Count: The system shall allow the users to count each listing that receives a buyer inquiry within seven days after publication using existing listing and thread records as authorized pilot staff.
9. Seller-Reported Sale Count: The system shall allow the users to count listings that sellers mark sold and label that measure as seller-reported exchanges using existing listing records as authorized pilot staff.
```
