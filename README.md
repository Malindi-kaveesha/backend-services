# FreightFlow — Backend Services (`backend-services`)

Super repository (parent repository) linking the **3 business microservices** as **Git Submodules**:
- `shipment-service` (`:8081`, MySQL) — Shipments, Containers, Freight Rates, Reports
- `booking-service` (`:8082`, MySQL) — Users/Auth (JWT + Roles), Customers, Bookings
- `document-service` (`:8083`, MongoDB + Azure Blob Storage) — Trade Documents (BL, Invoice, Packing List, PDFs)

## Student Information

| Field | Value |
| :--- | :--- |
| **Student Name** | `R.M.M.K Rathnayaka` |
| **Google Classroom Name** | `GDSE73` |
| **Student Number** | `241731055` |
| **Student Email** | `rathnayakamalindi7@gmail.com` |
| **Cloud Project / Account ID** | `e0579be9-82be-4afb-a97d-f737c53ac7d0` |
| **GitHub Username** | `Malindi-kaveesha` |

## Project Description

Business microservice layer for **FreightFlow**, built for **ITS2130 - Enterprise Cloud Architecture (HDSE 73/74)** at IJSE. Uses **both SQL (Azure Database for MySQL)** and **NoSQL (MongoDB Atlas)** plus **Azure Blob Storage** for file storage (binaries in Blob Storage via Managed Identity, metadata in MongoDB). Each microservice runs on **Microsoft Azure VMs / VMSS (IaaS)** with its **own horizontal Auto Scaling group** across Availability Zones 1 & 2 and **PM2** process management (`/var/log/pm2/`).

## Technology Stack

- **Java 25** (Eclipse Temurin)
- Spring Boot `3.5.9`, Spring Cloud `2025.0.0`, Spring Data JPA, Spring Data MongoDB
- Azure Database for MySQL + MongoDB Atlas
- Azure Blob Storage (`azure-storage-blob:12.37.3`, `azure-identity:1.19.0`)
- Spring Security + JJWT (`0.12.6`)
- PM2 Process Manager + GitHub Actions (**Microsoft Entra ID OIDC** Federation)

## Setup / Getting Started

```bash
git clone --recurse-submodules https://github.com/Malindi-kaveesha/backend-services.git
cd backend-services
mvn clean package -DskipTests

# Configure MySQL / MongoDB Atlas / Azure Blob / JWT_SECRET env vars in each service's ecosystem.config.js
sudo mkdir -p /var/log/pm2 && sudo chown $USER:$USER /var/log/pm2
pm2 start ecosystem.config.js
pm2 save
pm2 startup   # run printed sudo command for auto-launch on VM reboot
```

> **GitHub About Section:** Add a concise description in this repository's GitHub **About** panel.
