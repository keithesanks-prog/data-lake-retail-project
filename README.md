# Data Lake Implementation for Retail Chain

**Team Members:** Keith & Basher  
**Assignment:** DE Academy - System Design

## 📋 Project Overview

This project implements an end-to-end data lake architecture for XYZ Retail, a global retailer operating across physical stores and digital commerce channels.

### Business Problem
- Siloed reporting across POS, ERP, and e-commerce systems
- Delayed decision-making due to overnight batch ETL
- Inconsistent metrics across departments
- High maintenance costs of on-prem systems
- Limited scalability for new regions and IoT devices

### Objectives
1. **Centralized Data Lake** - Consolidate all retail, CRM, and operational data
2. **Real-time Ingestion** - Stream POS, App, and e-commerce events
3. **Unified Governance** - Centralized security, access control, and data cataloging
4. **Advanced Analytics** - Support predictive analytics and ML workloads
5. **Self-Service BI** - 360° customer understanding

## 📊 Data Sources

| Source | Type | Volume | Format |
|--------|------|--------|--------|
| POS System | Real-time | 5-10M rows/day | JSON |
| Mobile/Web App | Real-time | - | JSON |
| E-commerce (Shopify) | Real-time | - | JSON |
| ERP System | Batch | - | Transactional |
| CRM System | Batch | - | Transactional |

**Daily Volume:** ~2 TB/day  
**Growth Projection:** 3-5x over 1-3 years

## 🏗️ Architecture Approach

**Basher's Contribution:**
- 4 S3 buckets approach
- Snowflake with Medallion architecture (Bronze → Silver → Gold)

## 📁 Project Structure

```
data_lake_project/
├── docs/               # Documentation and diagrams
├── architecture/       # Architecture diagrams and design docs
├── tracking/          # Link to Google Sheet (see tracking/README.md)
├── scripts/           # Implementation scripts
└── README.md          # This file
```

## 📊 Project Tracking

**All tracking happens in Google Sheets for real-time collaboration:**

[📋 Open Project Tracking Sheet](https://docs.google.com/spreadsheets/d/1J8wLZQupcz7kexFHHERbHJ5BsHI2t6AkWQDk9EyPOYU/)

- **time_keeping** - Log hours worked
- **project_status** - Track phase progress
- **contribution** - Document ideas and contributions

## 🎯 Success Metrics

- Report latency: 24h → 1h
- Increase % of self-service reports
- Accuracy of real-time inventory alerts
- Customer satisfaction uplift

## 📝 Notes

- **Compliance:** PII encryption, masking, RBAC, audit trails required
- **Primary Users:** Business analysts, inventory managers, data scientists, marketing analysts
- **Key Use Cases:** Abandoned cart recovery, store performance dashboard, inventory optimization, customer segmentation
