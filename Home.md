# ONDC Developer Wiki

Welcome to the Open Network for Digital Commerce (ONDC) Developer Wiki. This comprehensive guide will help you understand, integrate, and go live on the ONDC network.

## Table of Contents

- [Getting Started](#getting-started)
- [Key Concepts and Roles](#key-concepts-and-roles)
- [Technical Architecture](#technical-architecture)
- [Environments and Integration Flow](#environments-and-integration-flow)
- [Integration Support & Developer Tools](#integration-support--developer-tools)
- [Onboarding Process](#onboarding-process)
- [Signature & Verification](#signature--verification)
- [Registry Lookup v2.0 API](#registry-lookup-v20-api)
- [Implementation Guides](#implementation-guides)
- [Domain-Specific FAQs](#domain-specific-faqs)
- [Error Codes and Troubleshooting](#error-codes-and-troubleshooting)
- [Advanced Features](#advanced-features)

---

## Getting Started

### What is ONDC?

ONDC (Open Network for Digital Commerce) is an Indian government-backed initiative aimed at democratizing digital commerce by enabling an open, inclusive, and interoperable e-commerce ecosystem. It allows buyers and sellers to connect across different platforms, similar to how UPI transformed digital payments.

### Key Benefits

**For Sellers:**
- Low Fees: No 20-30% commission typically charged by traditional platforms
- Wider Reach: Sell across multiple apps without separate listings
- Control: Own pricing, inventory, and customer data

**For Buyers:**
- More Choices: Access to local sellers and niche products
- Better Prices: No platform-driven surge pricing

**For India:**
- Digital Inclusion: Empowers small businesses in Tier 2/3 cities
- Innovation: Startups can build apps on ONDC's open network

### How ONDC Works

ONDC operates as a protocol-based open network:

1. **Protocol-Based**: Uses open-source Beckn Protocol to standardize transactions
2. **Interoperability**: A seller listed on one app becomes visible on all ONDC buyer apps
3. **No Middleman**: Sellers set prices, manage inventory, and choose logistics independently

When a customer places an order on a buyer app, ONDC matches it with a seller and delivery provider from different platforms—all seamlessly integrated.

### Cost Structure

ONDC itself does not charge buyers or sellers for using the network. However, individual Network Participants may apply their own fees for onboarding, transactions, or services. These fees are typically lower than those on traditional e-commerce platforms.

---

## Key Concepts and Roles

### Network Participants (NPs)

Network Participants are entities that directly integrate with ONDC protocols and exchange protocol messages on the network.

| Role | Full Form | Key Function |
|------|-----------|--------------|
| **BAP** | Beckn Application Platform | Connects buyers to the ONDC network. Handles customer support, shopping experience, and checkout across categories |
| **BPP** | Beckn Provider Platform | Connects sellers to the ONDC network. Responsible for digitizing seller catalogs and payment dispersal |

### Ecosystem Participants

| Type | Examples | Role |
|------|----------|------|
| **TSPs** | Protean, Marble, Plotch, MP2 | Technology Service Providers offering software solutions for ONDC participation |
| **RSF 2.0** | Protean, Aarambh, Plotch | Reconciliation Service Providers for fund settlement and audit trails |
| **Settlement Agency** | NBBL | RBI regulated entity for direct fund settlement between NP accounts |
| **ODR** | Presolv360, Sama, Webnyay, WeVaad | Online Dispute Resolution Service Providers |
| **NP Account Providers** | Axis Bank, HSBC, ICICI Bank, etc. | Banks providing non-operative accounts for secure fund settlement |

### Reconciliation and Settlement Framework (RSF)

RSF defines the process by which Network Participants settle funds for on-network transactions, ensuring:
- Standardized messaging and audit trails
- Digital signatures for non-repudiation
- Integration with banks via Settlement Agencies
- Final settlement within T+1 days

---

## Technical Architecture

### Gateway

The Gateway facilitates discovery by routing search requests from Buyer Apps (BAPs) to all registered Seller Apps (BPPs). It multicasts search requests but does not send responses back—BPPs respond directly to BAPs.

**Gateway Endpoints:**

| Environment | URL |
|-------------|-----|
| Staging | `https://staging.gateway.proteantech.in/search` |
| Pre-Production | `https://preprod.gateway.ondc.org/search` |
| Production | `https://prod.gateway.ondc.org/search` |

### Registry

The ONDC Registry is a central directory of all Network Participants, storing:
- NP's base API URLs
- Supported domains (e.g., Grocery, Mobility)
- Public keys for digital signature validation

**Registry Endpoints:**

| Environment | Registry URL |
|-------------|--------------|
| Staging | `https://staging.registry.ondc.org/v2.0/lookup` |
| Pre-Production | `https://preprod.registry.ondc.org/v2.0/lookup` |
| Production | `https://prod.registry.ondc.org/v2.0/lookup` |

### Message Flow

1. **Discovery Phase**: Only `/search` messages go through the Gateway
2. **Transaction Phase**: All other protocol messages (`/select`, `/init`, `/confirm`, etc.) are exchanged directly between BAP and BPP over secure channels

### Supported Domains

ONDC currently supports these domains:

- **Retail (RET)**: General merchandise, fashion, electronics, beauty
- **Food & Beverage (F&B)**: Restaurants, cloud kitchens, food delivery
- **Grocery**: Daily essentials, fresh produce, household items
- **Health & Wellness**: Pharmacies, health supplements
- **Mobility, Travel and Tourism (TRV)**: Ride-hailing, public transport, hotels
- **Logistics**: Shipping, delivery, supply chain services
- **Financial Services (FIS)**: Loans, insurance, investments
- **Services (SRV)**: Home maintenance, repair, professional services

---

## Environments and Integration Flow

### Environment Structure

ONDC operates across three isolated environments:

1. **Staging**: For development and alpha testing
2. **Pre-Production**: For beta testing and final validation
3. **Production**: Live environment with real orders

> **Important**: Participants must separately onboard and subscribe to each environment. Cross-environment communication is not possible.

### Testing Tools

ONDC provides several testing utilities:
- Reference apps (sample BAP/BPP)
- Mock servers for simulating responses
- Log submission portal
- Pramaan platform for credential issuance and validation

All tools are available on the [official GitHub page](https://github.com/ONDC-Official).

---

## Integration Support & Developer Tools

### Available Resources

ONDC provides these open-source utilities:

- [ONDC Buyer Reference App](https://github.com/ONDC-Official/buyer-app-sdk)
- [ONDC Seller Reference App](https://github.com/ONDC-Official/seller-app-sdk)
- [ONDC Logistics Seller Reference App](https://github.com/ONDC-Official/logistics-seller-app)
- [Signature & Verification Utilities](https://github.com/ONDC-Official/reference-implementations)
- [On_subscribe Utilities](https://github.com/ONDC-Official/reference-implementations)
- [Log Validation Utility](https://log-validation.ondc.org/)

### ONDC Portal

The ONDC Portal is a centralized platform for:
- Initiating and managing onboarding
- Submitting and tracking integration journey
- Accessing protocol documentation and compliance checklists
- Monitoring progress across integration stages

### Technical Support

For technical support, contact: **tech-support@ondc.org**

### Key Management Best Practices

- Store private keys securely in `.env` files
- Never expose private keys in code repositories
- Only public keys are stored in the Registry
- Add `.env` to `.gitignore` to prevent accidental commits

---

## Onboarding Process

### Step-by-Step Onboarding

1. **Role Identification**: Determine your role (BAP, BPP, etc.)
2. **Registry Subscription**: Subscribe via the ONDC NP support portal
3. **API Integration**: Implement APIs per protocol specifications
4. **Log Submission**: Submit transaction logs for conformance testing
5. **ONDC Integration Test Bench**: Complete testing via Pramaan
6. **Environment Promotion**: Move to Production after approval

### Subscriber ID vs Subscriber URL

| Field | Meaning | Example |
|-------|---------|---------|
| `subscriber_id` | Unique identifier (usually a domain) | `sellerapp.example.com` |
| `subscriber_url` | Base URL where APIs are hosted | `https://api.sellerapp.example.com` |

### Site Verification Process

ONDC requires domain verification for subscriber onboarding:

1. **Generate Request ID**: Create a unique identifier (UUID/alphanumeric)
2. **Sign the Request ID**: Use your signing private key with Ed25519 algorithm
3. **Create Verification File**: Host `ondc-site-verification.html` at domain root
4. **Include Signed ID**: Place the signed request ID in the HTML file

### Key Generation

Generate signing and encryption key pairs using the [Key Generation Utilities](https://github.com/ONDC-Official/reference-implementations).

**Key Formats:**
- **Raw**: Base64 encoded raw bytes (more prevalent)
- **PEM**: Base64 encoded X509 public key (used by JCA/JCE)

---

## Signature & Verification

### Why Signing is Required

Signing ensures:
- **Authenticity**: Proves the request originated from a legitimate participant
- **Integrity**: Confirms the message wasn't tampered with in transit
- **Non-repudiation**: Prevents denial of message transmission

### Authorization Header Format

```
Authorization: Signature keyId="<subscriber_id>|<key_id>|ed25519", algorithm="ed25519", created="<timestamp>", expires="<timestamp>", headers="(created)(expires)digest", signature="<base64-encoded-signature>"
```

### Signature Generation Process

1. **Create Signing String**: Combine headers as specified
2. **Generate Digest**: Use BLAKE-512 (2b) hashing algorithm for request body
3. **Sign**: Use Ed25519 algorithm to sign the signing string
4. **Encode**: Base64 encode the signature

### Common Signature Errors

| Error | Cause | Resolution |
|-------|-------|------------|
| Auth header not found | Missing authorization header | Generate and include proper authorization header |
| Authentication failed | Wrong unique key ID or subscriber_id | Use correct IDs from registry lookup |
| Invalid Signature | Wrong private key used | Use the private key matching your registered public key |
| Signature Verification failed | Payload mismatch | Ensure payload is minified and unchanged after signing |
| Signature is forged | Header format issues | Follow exact header format specification |
| Algorithm Mismatched | Wrong encryption/decryption method | Use ONDC-specified algorithms (Ed25519) |

---

## Registry Lookup v2.0 API

### Overview

Lookup v2.0 allows participants to securely query network details using signed requests.

### Authentication Requirements

All requests must include:
- **Authorization header** with Ed25519 signature
- **Created and expires timestamps** (ISO8601 UTC format)
- **Digest** (Blake-2b hash of request body)

### Request Parameters

Provide at least **any two** of these parameters:
- `subscriber_id`
- `country`
- `ukId`
- `city`
- `domain`
- `type` (BAP or BPP)

### Example Request

```bash
curl --location 'https://prod.registry.ondc.org/v2.0/lookup' \
--header 'Authorization: Signature keyId="example-bap.com|bap1234|ed25519", algorithm="ed25519", created="2024-05-04T12:00:00Z", expires="2024-05-04T12:05:00Z", headers="(created)(expires)digest", signature="<base64_signature>"' \
--data '{"country": "IND", "domain": "ONDC:RET10"}'
```

### Response Data

The lookup response includes:
- `subscriber_id`
- `domain`
- `signing_public_key`
- `callback_urls`
- `city` and `country` codes
- `status` (SUBSCRIBED, UNSUBSCRIBED, etc.)

### Caching Recommendations

- Cache lookup responses for performance optimization
- Refresh cache periodically (every few hours)
- Use real-time lookups for critical operations like order confirmations

---

## Implementation Guides

### Log Submission and Validation

Logs are detailed records of API requests and responses used for debugging, validation, and certification.

**Log Validation Endpoints:**
- Travel (TRV): `https://log-validation.ondc.org/api/validate/trv/trv11`
- Retail: `https://log-validation.ondc.org/api/validate`

**Sample Log Structure for TRV:**
```json
{
  "domain": "ONDC:TRV11",
  "version": "2.0.0",
  "flow": "STATION_CODE",
  "payload": {
    "search_1": {},
    "on_search_1": {},
    "select": {},
    "on_select": {},
    "init": {},
    "on_init": {},
    "confirm": {},
    "on_confirm": {},
    "status": {},
    "on_status": {}
  }
}
```

### API Flow and Sequence

1. **Discovery**: `/search` → `on_search`
2. **Selection**: `/select` → `on_select`
3. **Initialization**: `/init` → `on_init`
4. **Confirmation**: `/confirm` → `on_confirm`
5. **Status Updates**: `/status` → `on_status`

---

## Domain-Specific FAQs

### Retail API Queries
- Product catalog management
- Inventory synchronization
- Order fulfillment workflows

### Mobility & Travel FAQs
- Station code vs GPS-based searches
- Booking confirmations and cancellations
- Multi-modal journey planning

### Logistics Queries
- Delivery partner integration
- Real-time tracking implementation
- Return and reverse logistics

### Financial Services (FIS)
- Loan application processing
- Insurance policy management
- Investment product integration

---

## Error Codes and Troubleshooting

### Common Error Scenarios

| Error Code | Message | Cause | Resolution |
|------------|---------|-------|------------|
| 144 | Subscriber Id not whitelisted | Subscriber not approved by ONDC | Request domain whitelisting through ONDC Portal |
| 132 | Domain verification failed | Request ID mismatch or signing key issues | Use same request_id in subscribe payload and verification file |
| 132 | ondc-site-verification file not found | Missing verification file | Create and host verification file at domain root |
| 132 | OCSP failed | Invalid SSL certificate | Obtain valid SSL certificate supporting OCSP validation |

### Network Observability

Monitor your integration using:
- API response times and success rates
- Error code distribution
- Transaction completion rates
- Signature verification success rates

---

## Advanced Features

### Issue & Grievance Management (IGM)

Three-tier dispute resolution process:
1. **Automated Resolution**: Chatbots and automated tools
2. **Participant Level**: Grievance Redressal Officers
3. **Network Level**: Online Dispute Resolution providers

### XInput: Buyer-Seller Form Interaction

Dynamic form handling for:
- Custom product configurations
- Additional buyer information collection
- Seller-specific requirements

### Priority Features

Advanced capabilities including:
- Multi-vendor checkouts
- Subscription-based ordering
- B2B marketplace features
- Advanced analytics and reporting

---

## Support and Resources

### Getting Help

- **Technical Support**: tech-support@ondc.org
- **General Support**: https://support.anthropic.com
- **API Documentation**: https://docs.anthropic.com
- **GitHub Resources**: https://github.com/ONDC-Official

### Additional Documentation

- Protocol specifications
- API reference guides
- Integration checklists
- Compliance requirements

---

## Glossary

| Term | Definition |
|------|------------|
| **BAP** | Beckn Application Platform - Buyer-side application |
| **BPP** | Beckn Provider Platform - Seller-side application |
| **TSP** | Technology Service Provider |
| **RSF** | Reconciliation and Settlement Framework |
| **IGM** | Issue and Grievance Management |
| **NP** | Network Participant |
| **UKID** | Unique Key ID |
| **ODR** | Online Dispute Resolution |

---

*Last updated: December 2024*

*This wiki is maintained by the ONDC community. For updates or corrections, please contact the technical support team.*