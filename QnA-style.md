# ONDC FAQs

## Table of Contents
1. [Onboarding Journey](#onboarding-journey)
2. [Registry Lookup](#registry-lookup)
3. [Authorization Headers](#authorization-headers)
4. [Transactional Flow](#transactional-flow)
5. [Issue and Grievance Management (IGM)](#issue-and-grievance-management-igm)
6. [Financial Information Service (FIS) API](#financial-information-service-fis-api)
7. [Logistics Implementation](#logistics-implementation)
8. [Reconciliation and Settlement Framework (RSF)](#reconciliation-and-settlement-framework-rsf)
9. [Retail v1.2.0](#retail-v120)

---

## Onboarding Journey

### Q: What is the first step in the ONDC onboarding process?
**A:** The first step is **key generation**. Participants must create two key pairs:
- **Signing Key Pair**: Using Ed25519 algorithm
- **Encryption Key Pair**: Using X25519 algorithm (in ASN.1 DER format)

### Q: Which programming languages have utilities available for key generation?
**A:** Key generation utilities are available in:
- Java
- Python
- Node.js
- PHP
- Go

### Q: What is required for endpoint setup during onboarding?
**A:** Endpoint setup includes:
1. Generating a unique `request_id`
2. Signing the `request_id`
3. Hosting the `ondc-site-verification.html` file at the appropriate URL for domain verification
4. Implementing and hosting the `/on_subscribe` endpoint to handle challenge decryption using a shared key derived from the encryption keys

### Q: What information must be included in the /subscribe request?
**A:** The `/subscribe` request must include:
- Subscriber ID
- Callback URLs
- Public keys
- Unique key ID
- Operation type (Buyer App, Seller App, or both)

### Q: Which ONDC Registry environments are available for subscription?
**A:** There are three environments:
- Staging
- Pre-Prod
- Production

### Q: How do I know if my onboarding is successful?
**A:** You'll receive an ACK response from the Registry, confirming that your entity is successfully subscribed to the ONDC network.

---

## Registry Lookup

### Q: What is registry lookup and why is it important?
**A:** Registry lookup allows Network Participants (NPs) to perform self-validation after successful subscription. It's crucial for verifying that registration details are correctly recorded in the registry.

### Q: How do I perform a registry lookup?
**A:** Call the `/lookup` API using your own `subscriber_id`.

### Q: What details can I verify through registry lookup?
**A:** You can verify:
- Subscriber type
- Domain
- City
- Signing/public keys
- Endpoint URLs

### Q: What are the benefits of registry lookup?
**A:** Registry lookup helps to:
- Validate presence in the network
- Test connectivity with the registry
- Confirm successful onboarding
- Enable other participants to retrieve public keys and endpoint information for interaction and signature verification

---

## Authorization Headers

### Q: Why is an Authorization header required for ONDC requests?
**A:** The Authorization header maintains trust and ensures message integrity in the ONDC network. Every request initiated by an NP must include this cryptographic signature.

### Q: How is the Authorization header generated?
**A:** The process involves:
1. **Generate Digest**: Create a digest of the request body using BLAKE-512 hash function
2. **Add Timestamps**: Append `created` and `expires` fields
3. **Construct Signing String**: Build the string to be signed
4. **Sign**: Use Ed25519 with the NP's private key
5. **Encode**: Base64 encode the signature
6. **Attach**: Add to Authorization header

### Q: How is the Authorization header validated?
**A:** The receiving NP or Gateway:
1. Retrieves sender's public key using `/lookup` API
2. Verifies the signature
3. Accepts or rejects the request based on validation

### Q: What happens if signature verification fails?
**A:** If signature verification fails, the request is rejected, ensuring that only authentic and untampered payloads are accepted.

---

## Transactional Flow

### Q: What happens when a Buyer App initiates a /search request?
**A:** The flow follows these steps:
1. **Buyer App (BAP)** initiates request to Gateway
2. **Gateway** validates Authorization header by fetching BAP's public key via `/lookup` API
3. **Gateway** performs signature verification and validates schema (context block)
4. **Gateway** signs payload with its own private key, adding `X-Gateway-Authorization` header
5. **Gateway** reads domain and city from context and broadcasts to eligible Seller Apps (BPPs)

### Q: What happens after the Gateway broadcasts the request?
**A:** After broadcasting:
- The flow becomes entirely **peer-to-peer**
- Each Seller App validates both headers
- Seller Apps fetch public keys from registry
- If validation passes, Seller Apps process the `/search` request
- Seller Apps respond with `/on_search` callback sent directly to Buyer App
- No further gateway involvement is needed

### Q: How do Seller Apps know where to send their responses?
**A:** Seller Apps obtain the Buyer App's endpoint by appending `/on_search` to the `subscriber_url` obtained via registry lookup.

---

## Issue and Grievance Management (IGM)

### Q: What is IGM and why is it important?
**A:** Issue and Grievance Management (IGM) is a key component within the ONDC ecosystem that provides a structured and standardized way for participants to raise, manage, and resolve disputes or issues that may arise during or after an order is fulfilled.

### Q: What types of issues can be handled through IGM?
**A:** IGM can handle various problems such as:
- Wrong items delivered
- Damaged products
- Delivery delays
- Payment discrepancies
- Incomplete orders

### Q: What are the differences between IGM 1.0.0 and IGM 2.0.0?

**IGM 1.0.0:**
- Only buyers can raise issues
- Issues addressed by seller or seller app
- Two issue levels: Item-level and Fulfillment-level
- Resolution involves replacement, refund, or clarification

**IGM 2.0.0:**
- **Bi-directional process** - both buyers and sellers can raise issues
- Greater flexibility and balanced dispute resolution
- Both parties can raise issues against each other and provide resolutions
- Supports scenarios like sellers raising issues for fraudulent buyer claims

### Q: What are the two levels of issues in IGM?
**A:** 
- **Item-level**: Specific to particular items in the order (e.g., one item damaged or missing)
- **Fulfillment-level**: Related to delivery or overall order experience (e.g., delayed shipment, incomplete order)

---

## Financial Information Service (FIS) API

### Q: What is the FIS API and what does it do?
**A:** The Financial Information Service (FIS) API transforms the process of securing a personal loan into a structured, transparent, and efficient journey. It connects borrowers and lenders seamlessly through the open network.

### Q: Who are the main participants in the FIS API journey?
**A:** 
- **Borrower Platform (BAP)**: Represents borrowers seeking loans
- **Lender Platforms (BPPs)**: Represent lenders offering loan services

### Q: How does the loan search process work?
**A:** 
1. Borrower engages the Borrower Platform (BAP) seeking a personal loan
2. BAP initiates search request through network's gateway to registry
3. Registry identifies available Lender Platforms (BPPs) offering personal loan services
4. Gateway forwards search request to BPPs
5. BPPs respond with `on_search` callback, publishing their loan catalogs with details like interest rates, repayment terms, and eligibility criteria

### Q: What happens after receiving loan offers?
**A:** 
1. BAP presents borrower with comprehensive catalog from multiple BPPs
2. Borrower compares options side-by-side
3. Borrower selects preferred loan offer
4. BAP sends `select` request to chosen BPP

### Q: What is the role of dynamic forms in the FIS process?
**A:** Dynamic forms collect specific information at different stages:
- **Loan Details Form**: Loan amount, repayment term preferences
- **KYC Forms**: Know Your Customer information
- **Bank Details Form**: Account information for loan disbursement
- **e-Mandate Form**: Setup for automatic repayments
- **Loan Agreement Form**: Final terms review and e-signature

### Q: How does the loan application process work?
**A:** 
1. BAP sends `init` request to formalize application
2. BPP responds with `on_init` callback, potentially providing additional forms
3. Borrower completes required forms (KYC, Bank Details, e-Mandate)
4. BAP sends another `init` request with `submission_id`
5. BPP processes information and updates loan status

### Q: What happens during loan confirmation?
**A:** 
1. BPP sends loan agreement form for review
2. Borrower reviews terms and provides e-signature
3. BAP sends `confirm` request to finalize application
4. BPP responds with `on_confirm` callback providing final confirmation
5. Loan is ready for sanctioning or disbursement

### Q: How is loan status monitored after confirmation?
**A:** BAP can send periodic `status` requests to BPP to check loan progress (sanctioned, disbursed, in repayment). BPP responds with updates, ensuring borrower remains informed throughout the loan lifecycle.

---

## Logistics Implementation

### Q: What is Logistic v1.2.5 and how does it relate to previous versions?
**A:** Logistic v1.2.5 introduces new baseline and enhanced features while building upon v1.2.0. It's considered an incremental update that layers new features over the base version 1.2.0.

### Q: How do LSPs and LBNPs handle feature implementation?
**A:** 
- LSPs and LBNPs can **selectively enable features** based on their business needs
- They must **publish the features they support** to allow for mutual discovery
- For APIs using new features, `context.version` must be set to "1.2.5"

### Q: Are versions 1.2.0 and 1.2.5 fully compatible?
**A:** **General Backward Compatibility**: Most APIs in version 1.2.5 are backward compatible with version 1.2.0, allowing seamless communication.

**Exception**: The updated RTO (Return to Origin) flow is NOT backward compatible with version 1.2.0. Because of this, 1.2.5 and 1.2.0 are considered **side-by-side compatible** rather than fully backward compatible.

### Q: What happens when different versions interact?
**A:** 
- An LBNP using 1.2.0 may receive responses in either 1.2.0 or 1.2.5 from LSPs
- An LBNP using 1.2.5 may also receive responses in either version
- When responding with version 1.2.5, the LSP must include the list of features it supports
- An LBNP using 1.2.5 can activate business workflows dynamically based on discovered feature support

### Q: How can systems handle version compatibility?
**A:** Systems may implement a version check for compatibility with "1.2.*" to support both 1.2.0 and 1.2.5 flexibly.

---

## Reconciliation and Settlement Framework (RSF)

### Q: What is RSF 2.0 and what does it govern?
**A:** The Reconciliation and Settlement Framework (RSF) 2.0 governs how money flows between buyers, sellers, and other network participants (NPs) on the ONDC network. It introduces a claim-based payout system.

### Q: Who are the key participants in RSF?
**A:** 
- **Collectors**: Buyer Apps (collect funds from buyers)
- **Receivers**: Seller Apps (receive funds for transactions)
- **Settlement Agency (SA)**: Manages the settlement process

### Q: How does the standard RSF flow work?
**A:** 
1. **Order and Payment**: Buyer places order and makes payment to Buyer App (becomes Collector)
2. **Settlement Claims**: Both Seller App (Receiver) and Buyer App (Collector) send `/settle` calls to SA
3. **Order Matching**: SA matches orders from both apps based on order details
4. **Balance Check**: SA verifies Buyer App's ONDC settlement account has sufficient funds
5. **Fund Transfer**: SA instructs banks to transfer funds between various accounts
6. **Confirmation**: SA notifies both apps via `/on_settle` with settlement status

### Q: What fund transfers occur during settlement?
**A:** If sufficient balance exists:
- Buyer App's settlement account → Seller App's settlement account
- Seller App's settlement account → Seller on Record's bank account (if last-mile settlement opted)
- Buyer App's settlement account → Buyer App's operating account (for Buyer Finder Fee)
- Seller App's settlement account → Seller App's operating account (for commission)

### Q: How do I start the SA onboarding process?
**A:** 
- Contact Settlement Agency via email: **rohan.vachharajani@npci.org.in**
- Reference information available on ONDC website (ondc.org)
- Open account for ONDC settlement with banks onboarded on NPCI-NBBL NOCS

### Q: What are the onboarding steps for Buyer Apps or Marketplace Seller Apps?
**A:** 
1. Check published list of SA-onboarded banks on ONDC & SA websites
2. Open ONDC settlement account with a listed bank
3. Confirm account creation on ONDC's NP portal
4. Pursue SA integration and share keys & API endpoints
5. Disclose settlement and operative account details with SA
6. Declare integration completion on NP portal
7. Start making claims to SA post go-live

### Q: What options do Inventory Seller Apps have for onboarding?
**A:** 
**Option 1**: Follow same steps as Buyer Apps/MSN

**Option 2**: Alternative approach based on role:
- **If never Collector or using on-network logistics**: Continue with existing bank account
- **If potential Collector or future on-network logistics**: Open new ONDC settlement account
- Complete API integration process and declare completion
- Start making receivables claims post go-live

---

## Retail v1.2.0

### Q: What are the main stages in the Retail v1.2.0 transaction flow?
**A:** The main stages are:
1. Search and Discovery
2. Product Selection and Quotation
3. Order Initialization
4. Order Confirmation
5. Order Fulfillment and Tracking
6. Order Cancellation and Returns
7. Payment and Settlement
8. Post-Transaction Activities

### Q: How does the search and discovery process work?
**A:** 
- **`/search`** (Buyer NP → Gateway → Seller NPs): Initiates search query, propagated through gateway
- **`/on_search`** (Seller NPs → Gateway → Buyer NP): Seller NPs respond with matching products/services

**v1.2.0 Enhancements:**
- Support for product variants, add-ons, and customization options
- Incremental catalog refresh capability
- Ability to fetch only updated catalog entries since last refresh

### Q: What happens during product selection?
**A:** 
- **`/select`** (Buyer NP → Seller NP): Buyer selects specific product/service and requests detailed quotation
- **`/on_select`** (Seller NP → Buyer NP): Seller provides detailed quotation including pricing, availability, and terms

**Key considerations:**
- Handling out-of-stock scenarios with appropriate error messages
- Inclusion of detailed fulfillment information (delivery timelines, logistics options)

### Q: How does order initialization work?
**A:** 
- **`/init`** (Buyer NP → Seller NP): Buyer initiates order placement with necessary details
- **`/on_init`** (Seller NP → Buyer NP): Seller responds with order initialization confirmation, order ID, and terms

**Key elements:**
- Inclusion of provider tax numbers for verification
- Specification of cancellation terms and fulfillment details

### Q: What happens during order confirmation?
**A:** 
- **`/confirm`** (Buyer NP → Seller NP): Buyer confirms order, finalizing purchase intent
- **`/on_confirm`** (Seller NP → Buyer NP): Seller acknowledges confirmation with final order details

**Important aspects:**
- Digital signing of transaction-level contract between Buyer NP and Seller NP
- Inclusion of settlement terms and payment instructions

### Q: How is order fulfillment and tracking handled?
**A:** 
- **`/status`** (Buyer NP → Seller NP): Buyer requests current order status
- **`/on_status`** (Seller NP → Buyer NP): Seller provides latest status updates including shipment and delivery information

**Enhancements:**
- Provision of tracking URLs and estimated delivery times
- Handling of logistics through integrated logistics partners

### Q: How do cancellations and returns work?
**A:** 
- **`/cancel`** (Buyer NP → Seller NP): Buyer initiates order cancellation
- **`/on_cancel`** (Seller NP → Buyer NP): Seller acknowledges cancellation request
- **`/update`** (Buyer NP → Seller NP): Used for initiating returns or order modifications
- **`/on_update`** (Seller NP → Buyer NP): Seller responds to update request with actions taken

**Key considerations:**
- Accurate timestamping of cancellation and return requests
- Inclusion of reasons for cancellation or return in responses

### Q: How are payments and settlements processed?
**A:** 
- **`/payment`** (Buyer NP → Seller NP): Buyer processes payment for the order
- **`/on_payment`** (Seller NP → Buyer NP): Seller acknowledges receipt of payment

**Settlement Process:**
- Involvement of Reconciliation Service Providers (RSPs) and Settlement Agencies
- Facilitates fund transfers between Network Participants

### Q: What post-transaction activities are supported?
**A:** 
- **Issue and Grievance Management**: Framework for resolving disputes through Online Dispute Resolution (ODR) mechanisms
- **Feedback and Ratings**: Buyers can provide feedback and ratings for products and services, contributing to overall network trust and reliability