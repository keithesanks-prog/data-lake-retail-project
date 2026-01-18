# Data Sources Documentation

## Real-Time Sources

### 1. POS (Point-of-Sale) System
**Purpose:** Capture in-store transactions and customer interactions  
**Volume:** Part of 5-10M rows/day  
**Format:** JSON  
**Key Data:**
- Transaction ID
- Store ID
- Product details
- Customer information
- Timestamp
- Payment method

### 2. Mobile/Web App
**Purpose:** Capture online user behavior and app interactions  
**Format:** JSON  
**Key Data:**
- User ID
- Session data
- Page views
- Click events
- Feature usage

### 3. E-commerce Platform (Shopify-like)
**Purpose:** Web store transactions and customer engagement  
**Format:** JSON  
**Key Data:**
- Order ID
- Customer ID
- Cart details
- Abandoned carts
- Product views

## Batch Sources

### 4. ERP (Enterprise Resource Planning)
**Purpose:** Operational data - inventory, supply chain, finance, procurement  
**Format:** Transactional  
**Key Data:**
- Inventory levels
- Supply chain metrics
- Financial transactions
- Procurement orders

### 5. CRM (Customer Relationship Management)
**Purpose:** Track leads, customers, and marketing engagement  
**Format:** Transactional  
**Key Data:**
- Customer profiles
- Lead information
- Marketing campaigns
- Customer interactions

## Data Quality Requirements
- [ ] Define data validation rules
- [ ] Define data cleansing procedures
- [ ] Define error handling strategies
- [ ] Define data retention policies

## PII Handling
- Email, phone, address require:
  - Encryption at rest
  - Masking for non-authorized users
  - RBAC controls
  - Audit trail logging
