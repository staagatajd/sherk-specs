# Project Estimation (COSMIC)

TITLE: Development of a Web-based Campus Buy-and-Sell Marketplace using Next.js for the Visayas State University Community
TEAM: Far Far Away

## Estimate

```
# Project Estimation (Target)
SHERK

## Data List
Data Group
Marketplace Accounts
Campus Eligibility Settings
Listing Categories
Listings
Buyer-Seller Conversations
Marketplace Reports
Google Identities

## Process List
Process,Functional Process,Layer,Trigger,User
Authenticate users,Resolve Google sign-in,Back-end,Google supplies the guest's selected verified identity,Google Sign-In
Authenticate users: Sign in with Google,Resolve Google sign-in,Back-end,Google supplies the guest's selected verified identity,Google Sign-In
Authenticate users: End the marketplace session,,,,
Authenticate users: Return to the selected listing,,,,
Authenticate users: Continue as a guest,,,,
Manage user accounts,Approve a campus seller,Back-end,Administrator submits the verified email for approval,Marketplace Administrator
Manage user accounts,Save account changes,Back-end,Administrator submits account changes,Marketplace Administrator
Manage user accounts,Save a role assignment,Back-end,Administrator submits a role assignment,Marketplace Administrator
Manage user accounts,Save a listing category,Back-end,Administrator submits a category change,Marketplace Administrator
Manage user accounts,Suspend an account,Back-end,Administrator requests account suspension,Marketplace Administrator
Manage user accounts,Reinstate an account,Back-end,Administrator requests account reinstatement,Marketplace Administrator
Manage user accounts,Save a display name,Back-end,Member submits their own display name,Campus Buyer / Campus Seller
Manage user accounts: Approve a campus seller,Approve a campus seller,Back-end,Administrator submits the verified email for approval,Marketplace Administrator
Manage user accounts: Configure roles and settings,Save account changes,Back-end,Administrator submits account changes,Marketplace Administrator
Manage user accounts: Configure roles and settings,Save a role assignment,Back-end,Administrator submits a role assignment,Marketplace Administrator
Manage user accounts: Configure roles and settings,Save a listing category,Back-end,Administrator submits a category change,Marketplace Administrator
Manage user accounts: Suspend or reinstate an account,Suspend an account,Back-end,Administrator requests account suspension,Marketplace Administrator
Manage user accounts: Suspend or reinstate an account,Reinstate an account,Back-end,Administrator requests account reinstatement,Marketplace Administrator
Manage user accounts: Edit a display name,Save a display name,Back-end,Member submits their own display name,Campus Buyer / Campus Seller
Find campus goods,Retrieve available listings,Back-end,Visitor requests available listings with default or selected filters,Guest / Campus Buyer / Campus Seller
Find campus goods,Retrieve a listing and apply expiry,Back-end,Visitor opens a listing,Guest / Campus Buyer / Campus Seller
Find campus goods: Search and filter listings,Retrieve available listings,Back-end,Visitor requests available listings with default or selected filters,Guest / Campus Buyer / Campus Seller
Find campus goods: View listing details,Retrieve a listing and apply expiry,Back-end,Visitor opens a listing,Guest / Campus Buyer / Campus Seller
Publish and edit offers,Save a new offer,Back-end,Seller submits the offer and confirms compliance,Campus Seller
Publish and edit offers,Retrieve an offer for editing,Back-end,Seller opens their own active offer for editing,Campus Seller
Publish and edit offers,Save changes to an offer,Back-end,Seller submits edits to their active offer,Campus Seller
Publish and edit offers: Publish an offer,Save a new offer,Back-end,Seller submits the offer and confirms compliance,Campus Seller
Publish and edit offers: Edit an offer,Retrieve an offer for editing,Back-end,Seller opens their own active offer for editing,Campus Seller
Publish and edit offers: Edit an offer,Save changes to an offer,Back-end,Seller submits edits to their active offer,Campus Seller
Publish and edit offers: Confirm goods rules,,,,
Publish and edit offers: Enter food details,,,,
Arrange campus pickup,Open an inquiry thread,Back-end,Buyer selects a listing's contact action,Campus Buyer
Arrange campus pickup,Retrieve a participant thread,Back-end,Buyer or seller opens a thread from their inbox,Campus Buyer / Campus Seller
Arrange campus pickup,Record a private message,Back-end,Buyer or seller sends a message in a permitted thread,Campus Buyer / Campus Seller
Arrange campus pickup: Open a participant thread,Retrieve a participant thread,Back-end,Buyer or seller opens a thread from their inbox,Campus Buyer / Campus Seller
Arrange campus pickup: Start a buyer inquiry,Open an inquiry thread,Back-end,Buyer selects a listing's contact action,Campus Buyer
Arrange campus pickup: Check listing availability,,,,
Manage listing availability,Reserve a listing,Back-end,Seller requests reservation of an available listing,Campus Seller
Manage listing availability,Mark a listing sold,Back-end,Seller marks an item sold after handoff,Campus Seller
Manage listing availability,Return a listing to available,Back-end,Seller reopens a reserved listing after pickup falls through,Campus Seller
Manage listing availability,Withdraw a listing,Back-end,Seller withdraws an available or reserved listing,Campus Seller
Manage listing availability,Confirm listing availability,Back-end,Seller submits an explicit availability confirmation,Campus Seller
Manage listing availability,Retrieve a listing and apply expiry,Back-end,Visitor opens a listing,Guest / Campus Buyer / Campus Seller
Manage listing availability,Retrieve a participant thread,Back-end,Buyer or seller opens a thread from their inbox,Campus Buyer / Campus Seller
Manage listing availability: Change or confirm listing availability,Reserve a listing,Back-end,Seller requests reservation of an available listing,Campus Seller
Manage listing availability: Change or confirm listing availability,Mark a listing sold,Back-end,Seller marks an item sold after handoff,Campus Seller
Manage listing availability: Change or confirm listing availability,Return a listing to available,Back-end,Seller reopens a reserved listing after pickup falls through,Campus Seller
Manage listing availability: Change or confirm listing availability,Withdraw a listing,Back-end,Seller withdraws an available or reserved listing,Campus Seller
Manage listing availability: Change or confirm listing availability,Confirm listing availability,Back-end,Seller submits an explicit availability confirmation,Campus Seller
Manage listing availability: Expire a listing,Retrieve a listing and apply expiry,Back-end,Visitor opens a listing,Guest / Campus Buyer / Campus Seller
Manage listing availability: Update inquiry and thread access,Retrieve a listing and apply expiry,Back-end,Visitor opens a listing,Guest / Campus Buyer / Campus Seller
Manage listing availability: Update inquiry and thread access,Retrieve a participant thread,Back-end,Buyer or seller opens a thread from their inbox,Campus Buyer / Campus Seller
Resolve marketplace reports,Record a marketplace report,Back-end,Member submits a reason and a listing or message reference,Campus Buyer / Campus Seller
Resolve marketplace reports,Retrieve submitted evidence,Back-end,Reviewer opens a submitted report to inspect its evidence,Moderator / Marketplace Administrator
Resolve marketplace reports,Save a moderation decision,Back-end,Reviewer submits a decision and reason,Moderator / Marketplace Administrator
Resolve marketplace reports,Refer an account restriction,Back-end,Reviewer refers a possible account restriction to an administrator,Moderator / Marketplace Administrator
Resolve marketplace reports,Remove a violating listing,Back-end,Reviewer applies a removal to the reported listing,Moderator / Marketplace Administrator
Resolve marketplace reports,Retrieve a submitted report's status,Back-end,Reporter checks their own report,Campus Buyer / Campus Seller
Resolve marketplace reports,Retrieve an affected member's action outcome,Back-end,Affected member checks an action on their account or listing,Campus Buyer / Campus Seller
Resolve marketplace reports: Submit a report,Record a marketplace report,Back-end,Member submits a reason and a listing or message reference,Campus Buyer / Campus Seller
Resolve marketplace reports: Review a report,Retrieve submitted evidence,Back-end,Reviewer opens a submitted report to inspect its evidence,Moderator / Marketplace Administrator
Resolve marketplace reports: Review a report,Save a moderation decision,Back-end,Reviewer submits a decision and reason,Moderator / Marketplace Administrator
Resolve marketplace reports: Review a report,Refer an account restriction,Back-end,Reviewer refers a possible account restriction to an administrator,Moderator / Marketplace Administrator
Resolve marketplace reports: Remove a violating listing,Remove a violating listing,Back-end,Reviewer applies a removal to the reported listing,Moderator / Marketplace Administrator
Resolve marketplace reports: View a report outcome,Retrieve a submitted report's status,Back-end,Reporter checks their own report,Campus Buyer / Campus Seller
Resolve marketplace reports: View a report outcome,Retrieve an affected member's action outcome,Back-end,Affected member checks an action on their account or listing,Campus Buyer / Campus Seller
Exercise privacy rights,Apply an approved account data correction,Back-end,Privacy staff applies an approved correction,Authorized Privacy Staff
Exercise privacy rights,Apply an approved account data deletion,Back-end,Privacy staff applies an approved deletion,Authorized Privacy Staff
Exercise privacy rights: Request data correction or deletion,,,,
Exercise privacy rights: Process an approved request,Apply an approved account data correction,Back-end,Privacy staff applies an approved correction,Authorized Privacy Staff
Exercise privacy rights: Process an approved request,Apply an approved account data deletion,Back-end,Privacy staff applies an approved deletion,Authorized Privacy Staff
Measure pilot outcomes,Return the seven-day buyer inquiry count,Back-end,Pilot staff requests the buyer inquiry count,Authorized Pilot Staff
Measure pilot outcomes,Return the seller-reported exchange count,Back-end,Pilot staff requests the seller-reported sale count,Authorized Pilot Staff

## Movement List
Process,Functional Process,Movement,Data Group
Authenticate users,Resolve Google sign-in,Entry,Google Identities
Authenticate users,Resolve Google sign-in,Read,Campus Eligibility Settings
Authenticate users,Resolve Google sign-in,Read,Marketplace Accounts
Authenticate users,Resolve Google sign-in,Write,Marketplace Accounts
Authenticate users: Sign in with Google,Resolve Google sign-in,Entry,Google Identities
Authenticate users: Sign in with Google,Resolve Google sign-in,Read,Campus Eligibility Settings
Authenticate users: Sign in with Google,Resolve Google sign-in,Read,Marketplace Accounts
Authenticate users: Sign in with Google,Resolve Google sign-in,Write,Marketplace Accounts
Manage user accounts,Approve a campus seller,Entry,Campus Eligibility Settings
Manage user accounts,Approve a campus seller,Write,Campus Eligibility Settings
Manage user accounts,Save account changes,Entry,Marketplace Accounts
Manage user accounts,Save account changes,Write,Marketplace Accounts
Manage user accounts,Save a role assignment,Entry,Marketplace Accounts
Manage user accounts,Save a role assignment,Write,Marketplace Accounts
Manage user accounts,Save a listing category,Entry,Listing Categories
Manage user accounts,Save a listing category,Write,Listing Categories
Manage user accounts,Suspend an account,Entry,Marketplace Accounts
Manage user accounts,Suspend an account,Write,Marketplace Accounts
Manage user accounts,Reinstate an account,Entry,Marketplace Accounts
Manage user accounts,Reinstate an account,Write,Marketplace Accounts
Manage user accounts,Save a display name,Entry,Marketplace Accounts
Manage user accounts,Save a display name,Write,Marketplace Accounts
Manage user accounts: Approve a campus seller,Approve a campus seller,Entry,Campus Eligibility Settings
Manage user accounts: Approve a campus seller,Approve a campus seller,Write,Campus Eligibility Settings
Manage user accounts: Configure roles and settings,Save account changes,Entry,Marketplace Accounts
Manage user accounts: Configure roles and settings,Save account changes,Write,Marketplace Accounts
Manage user accounts: Configure roles and settings,Save a role assignment,Entry,Marketplace Accounts
Manage user accounts: Configure roles and settings,Save a role assignment,Write,Marketplace Accounts
Manage user accounts: Configure roles and settings,Save a listing category,Entry,Listing Categories
Manage user accounts: Configure roles and settings,Save a listing category,Write,Listing Categories
Manage user accounts: Suspend or reinstate an account,Suspend an account,Entry,Marketplace Accounts
Manage user accounts: Suspend or reinstate an account,Suspend an account,Write,Marketplace Accounts
Manage user accounts: Suspend or reinstate an account,Reinstate an account,Entry,Marketplace Accounts
Manage user accounts: Suspend or reinstate an account,Reinstate an account,Write,Marketplace Accounts
Manage user accounts: Edit a display name,Save a display name,Entry,Marketplace Accounts
Manage user accounts: Edit a display name,Save a display name,Write,Marketplace Accounts
Find campus goods,Retrieve available listings,Entry,Listings
Find campus goods,Retrieve available listings,Read,Listings
Find campus goods,Retrieve available listings,Exit,Listings
Find campus goods,Retrieve a listing and apply expiry,Entry,Listings
Find campus goods,Retrieve a listing and apply expiry,Read,Listings
Find campus goods,Retrieve a listing and apply expiry,Write,Listings
Find campus goods,Retrieve a listing and apply expiry,Read,Marketplace Accounts
Find campus goods,Retrieve a listing and apply expiry,Exit,Listings
Find campus goods,Retrieve a listing and apply expiry,Exit,Marketplace Accounts
Find campus goods: Search and filter listings,Retrieve available listings,Entry,Listings
Find campus goods: Search and filter listings,Retrieve available listings,Read,Listings
Find campus goods: Search and filter listings,Retrieve available listings,Exit,Listings
Find campus goods: View listing details,Retrieve a listing and apply expiry,Entry,Listings
Find campus goods: View listing details,Retrieve a listing and apply expiry,Read,Listings
Find campus goods: View listing details,Retrieve a listing and apply expiry,Write,Listings
Find campus goods: View listing details,Retrieve a listing and apply expiry,Read,Marketplace Accounts
Find campus goods: View listing details,Retrieve a listing and apply expiry,Exit,Listings
Find campus goods: View listing details,Retrieve a listing and apply expiry,Exit,Marketplace Accounts
Publish and edit offers,Save a new offer,Entry,Listings
Publish and edit offers,Save a new offer,Write,Listings
Publish and edit offers,Retrieve an offer for editing,Entry,Listings
Publish and edit offers,Retrieve an offer for editing,Read,Listings
Publish and edit offers,Retrieve an offer for editing,Exit,Listings
Publish and edit offers,Save changes to an offer,Entry,Listings
Publish and edit offers,Save changes to an offer,Write,Listings
Publish and edit offers: Publish an offer,Save a new offer,Entry,Listings
Publish and edit offers: Publish an offer,Save a new offer,Write,Listings
Publish and edit offers: Edit an offer,Retrieve an offer for editing,Entry,Listings
Publish and edit offers: Edit an offer,Retrieve an offer for editing,Read,Listings
Publish and edit offers: Edit an offer,Retrieve an offer for editing,Exit,Listings
Publish and edit offers: Edit an offer,Save changes to an offer,Entry,Listings
Publish and edit offers: Edit an offer,Save changes to an offer,Write,Listings
Arrange campus pickup,Open an inquiry thread,Entry,Listings
Arrange campus pickup,Open an inquiry thread,Read,Listings
Arrange campus pickup,Open an inquiry thread,Read,Buyer-Seller Conversations
Arrange campus pickup,Open an inquiry thread,Write,Buyer-Seller Conversations
Arrange campus pickup,Open an inquiry thread,Exit,Buyer-Seller Conversations
Arrange campus pickup,Open an inquiry thread,Exit,Listings
Arrange campus pickup,Retrieve a participant thread,Entry,Buyer-Seller Conversations
Arrange campus pickup,Retrieve a participant thread,Read,Buyer-Seller Conversations
Arrange campus pickup,Retrieve a participant thread,Read,Listings
Arrange campus pickup,Retrieve a participant thread,Exit,Buyer-Seller Conversations
Arrange campus pickup,Retrieve a participant thread,Exit,Listings
Arrange campus pickup,Record a private message,Entry,Buyer-Seller Conversations
Arrange campus pickup,Record a private message,Write,Buyer-Seller Conversations
Arrange campus pickup: Open a participant thread,Retrieve a participant thread,Entry,Buyer-Seller Conversations
Arrange campus pickup: Open a participant thread,Retrieve a participant thread,Read,Buyer-Seller Conversations
Arrange campus pickup: Open a participant thread,Retrieve a participant thread,Read,Listings
Arrange campus pickup: Open a participant thread,Retrieve a participant thread,Exit,Buyer-Seller Conversations
Arrange campus pickup: Open a participant thread,Retrieve a participant thread,Exit,Listings
Arrange campus pickup: Start a buyer inquiry,Open an inquiry thread,Entry,Listings
Arrange campus pickup: Start a buyer inquiry,Open an inquiry thread,Read,Listings
Arrange campus pickup: Start a buyer inquiry,Open an inquiry thread,Read,Buyer-Seller Conversations
Arrange campus pickup: Start a buyer inquiry,Open an inquiry thread,Write,Buyer-Seller Conversations
Arrange campus pickup: Start a buyer inquiry,Open an inquiry thread,Exit,Buyer-Seller Conversations
Arrange campus pickup: Start a buyer inquiry,Open an inquiry thread,Exit,Listings
Manage listing availability,Reserve a listing,Entry,Listings
Manage listing availability,Reserve a listing,Read,Listings
Manage listing availability,Reserve a listing,Write,Listings
Manage listing availability,Reserve a listing,Exit,Listings
Manage listing availability,Mark a listing sold,Entry,Listings
Manage listing availability,Mark a listing sold,Read,Listings
Manage listing availability,Mark a listing sold,Write,Listings
Manage listing availability,Mark a listing sold,Exit,Listings
Manage listing availability,Return a listing to available,Entry,Listings
Manage listing availability,Return a listing to available,Read,Listings
Manage listing availability,Return a listing to available,Write,Listings
Manage listing availability,Return a listing to available,Exit,Listings
Manage listing availability,Withdraw a listing,Entry,Listings
Manage listing availability,Withdraw a listing,Read,Listings
Manage listing availability,Withdraw a listing,Write,Listings
Manage listing availability,Withdraw a listing,Exit,Listings
Manage listing availability,Confirm listing availability,Entry,Listings
Manage listing availability,Confirm listing availability,Read,Listings
Manage listing availability,Confirm listing availability,Write,Listings
Manage listing availability,Confirm listing availability,Exit,Listings
Manage listing availability,Retrieve a listing and apply expiry,Entry,Listings
Manage listing availability,Retrieve a listing and apply expiry,Read,Listings
Manage listing availability,Retrieve a listing and apply expiry,Write,Listings
Manage listing availability,Retrieve a listing and apply expiry,Read,Marketplace Accounts
Manage listing availability,Retrieve a listing and apply expiry,Exit,Listings
Manage listing availability,Retrieve a listing and apply expiry,Exit,Marketplace Accounts
Manage listing availability,Retrieve a participant thread,Entry,Buyer-Seller Conversations
Manage listing availability,Retrieve a participant thread,Read,Buyer-Seller Conversations
Manage listing availability,Retrieve a participant thread,Read,Listings
Manage listing availability,Retrieve a participant thread,Exit,Buyer-Seller Conversations
Manage listing availability,Retrieve a participant thread,Exit,Listings
Manage listing availability: Change or confirm listing availability,Reserve a listing,Entry,Listings
Manage listing availability: Change or confirm listing availability,Reserve a listing,Read,Listings
Manage listing availability: Change or confirm listing availability,Reserve a listing,Write,Listings
Manage listing availability: Change or confirm listing availability,Reserve a listing,Exit,Listings
Manage listing availability: Change or confirm listing availability,Mark a listing sold,Entry,Listings
Manage listing availability: Change or confirm listing availability,Mark a listing sold,Read,Listings
Manage listing availability: Change or confirm listing availability,Mark a listing sold,Write,Listings
Manage listing availability: Change or confirm listing availability,Mark a listing sold,Exit,Listings
Manage listing availability: Change or confirm listing availability,Return a listing to available,Entry,Listings
Manage listing availability: Change or confirm listing availability,Return a listing to available,Read,Listings
Manage listing availability: Change or confirm listing availability,Return a listing to available,Write,Listings
Manage listing availability: Change or confirm listing availability,Return a listing to available,Exit,Listings
Manage listing availability: Change or confirm listing availability,Withdraw a listing,Entry,Listings
Manage listing availability: Change or confirm listing availability,Withdraw a listing,Read,Listings
Manage listing availability: Change or confirm listing availability,Withdraw a listing,Write,Listings
Manage listing availability: Change or confirm listing availability,Withdraw a listing,Exit,Listings
Manage listing availability: Change or confirm listing availability,Confirm listing availability,Entry,Listings
Manage listing availability: Change or confirm listing availability,Confirm listing availability,Read,Listings
Manage listing availability: Change or confirm listing availability,Confirm listing availability,Write,Listings
Manage listing availability: Change or confirm listing availability,Confirm listing availability,Exit,Listings
Manage listing availability: Expire a listing,Retrieve a listing and apply expiry,Entry,Listings
Manage listing availability: Expire a listing,Retrieve a listing and apply expiry,Read,Listings
Manage listing availability: Expire a listing,Retrieve a listing and apply expiry,Write,Listings
Manage listing availability: Expire a listing,Retrieve a listing and apply expiry,Read,Marketplace Accounts
Manage listing availability: Expire a listing,Retrieve a listing and apply expiry,Exit,Listings
Manage listing availability: Expire a listing,Retrieve a listing and apply expiry,Exit,Marketplace Accounts
Manage listing availability: Update inquiry and thread access,Retrieve a listing and apply expiry,Entry,Listings
Manage listing availability: Update inquiry and thread access,Retrieve a listing and apply expiry,Read,Listings
Manage listing availability: Update inquiry and thread access,Retrieve a listing and apply expiry,Write,Listings
Manage listing availability: Update inquiry and thread access,Retrieve a listing and apply expiry,Read,Marketplace Accounts
Manage listing availability: Update inquiry and thread access,Retrieve a listing and apply expiry,Exit,Listings
Manage listing availability: Update inquiry and thread access,Retrieve a listing and apply expiry,Exit,Marketplace Accounts
Manage listing availability: Update inquiry and thread access,Retrieve a participant thread,Entry,Buyer-Seller Conversations
Manage listing availability: Update inquiry and thread access,Retrieve a participant thread,Read,Buyer-Seller Conversations
Manage listing availability: Update inquiry and thread access,Retrieve a participant thread,Read,Listings
Manage listing availability: Update inquiry and thread access,Retrieve a participant thread,Exit,Buyer-Seller Conversations
Manage listing availability: Update inquiry and thread access,Retrieve a participant thread,Exit,Listings
Resolve marketplace reports,Record a marketplace report,Entry,Marketplace Reports
Resolve marketplace reports,Record a marketplace report,Write,Marketplace Reports
Resolve marketplace reports,Retrieve submitted evidence,Entry,Marketplace Reports
Resolve marketplace reports,Retrieve submitted evidence,Read,Marketplace Reports
Resolve marketplace reports,Retrieve submitted evidence,Read,Listings
Resolve marketplace reports,Retrieve submitted evidence,Read,Buyer-Seller Conversations
Resolve marketplace reports,Retrieve submitted evidence,Exit,Marketplace Reports
Resolve marketplace reports,Retrieve submitted evidence,Exit,Listings
Resolve marketplace reports,Retrieve submitted evidence,Exit,Buyer-Seller Conversations
Resolve marketplace reports,Save a moderation decision,Entry,Marketplace Reports
Resolve marketplace reports,Save a moderation decision,Write,Marketplace Reports
Resolve marketplace reports,Refer an account restriction,Entry,Marketplace Reports
Resolve marketplace reports,Refer an account restriction,Write,Marketplace Reports
Resolve marketplace reports,Refer an account restriction,Exit,Marketplace Reports
Resolve marketplace reports,Remove a violating listing,Entry,Listings
Resolve marketplace reports,Remove a violating listing,Write,Listings
Resolve marketplace reports,Retrieve a submitted report's status,Entry,Marketplace Reports
Resolve marketplace reports,Retrieve a submitted report's status,Read,Marketplace Reports
Resolve marketplace reports,Retrieve a submitted report's status,Exit,Marketplace Reports
Resolve marketplace reports,Retrieve an affected member's action outcome,Entry,Marketplace Reports
Resolve marketplace reports,Retrieve an affected member's action outcome,Read,Marketplace Reports
Resolve marketplace reports,Retrieve an affected member's action outcome,Exit,Marketplace Reports
Resolve marketplace reports: Submit a report,Record a marketplace report,Entry,Marketplace Reports
Resolve marketplace reports: Submit a report,Record a marketplace report,Write,Marketplace Reports
Resolve marketplace reports: Review a report,Retrieve submitted evidence,Entry,Marketplace Reports
Resolve marketplace reports: Review a report,Retrieve submitted evidence,Read,Marketplace Reports
Resolve marketplace reports: Review a report,Retrieve submitted evidence,Read,Listings
Resolve marketplace reports: Review a report,Retrieve submitted evidence,Read,Buyer-Seller Conversations
Resolve marketplace reports: Review a report,Retrieve submitted evidence,Exit,Marketplace Reports
Resolve marketplace reports: Review a report,Retrieve submitted evidence,Exit,Listings
Resolve marketplace reports: Review a report,Retrieve submitted evidence,Exit,Buyer-Seller Conversations
Resolve marketplace reports: Review a report,Save a moderation decision,Entry,Marketplace Reports
Resolve marketplace reports: Review a report,Save a moderation decision,Write,Marketplace Reports
Resolve marketplace reports: Review a report,Refer an account restriction,Entry,Marketplace Reports
Resolve marketplace reports: Review a report,Refer an account restriction,Write,Marketplace Reports
Resolve marketplace reports: Review a report,Refer an account restriction,Exit,Marketplace Reports
Resolve marketplace reports: Remove a violating listing,Remove a violating listing,Entry,Listings
Resolve marketplace reports: Remove a violating listing,Remove a violating listing,Write,Listings
Resolve marketplace reports: View a report outcome,Retrieve a submitted report's status,Entry,Marketplace Reports
Resolve marketplace reports: View a report outcome,Retrieve a submitted report's status,Read,Marketplace Reports
Resolve marketplace reports: View a report outcome,Retrieve a submitted report's status,Exit,Marketplace Reports
Resolve marketplace reports: View a report outcome,Retrieve an affected member's action outcome,Entry,Marketplace Reports
Resolve marketplace reports: View a report outcome,Retrieve an affected member's action outcome,Read,Marketplace Reports
Resolve marketplace reports: View a report outcome,Retrieve an affected member's action outcome,Exit,Marketplace Reports
Exercise privacy rights,Apply an approved account data correction,Entry,Marketplace Accounts
Exercise privacy rights,Apply an approved account data correction,Write,Marketplace Accounts
Exercise privacy rights,Apply an approved account data deletion,Entry,Marketplace Accounts
Exercise privacy rights,Apply an approved account data deletion,Write,Marketplace Accounts
Exercise privacy rights: Process an approved request,Apply an approved account data correction,Entry,Marketplace Accounts
Exercise privacy rights: Process an approved request,Apply an approved account data correction,Write,Marketplace Accounts
Exercise privacy rights: Process an approved request,Apply an approved account data deletion,Entry,Marketplace Accounts
Exercise privacy rights: Process an approved request,Apply an approved account data deletion,Write,Marketplace Accounts
Measure pilot outcomes,Return the seven-day buyer inquiry count,Entry,Listings
Measure pilot outcomes,Return the seven-day buyer inquiry count,Read,Listings
Measure pilot outcomes,Return the seven-day buyer inquiry count,Read,Buyer-Seller Conversations
Measure pilot outcomes,Return the seven-day buyer inquiry count,Exit,Listings
Measure pilot outcomes,Return the seller-reported exchange count,Entry,Listings
Measure pilot outcomes,Return the seller-reported exchange count,Read,Listings
Measure pilot outcomes,Return the seller-reported exchange count,Exit,Listings
```
