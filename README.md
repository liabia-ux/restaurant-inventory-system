# Restaurant Inventory System

## Overview
Comprehensive database design project for optimizing restaurant inventory operations. Designed normalized and denormalized data models with detailed Entity-Relationship Diagrams to manage relationships among managers, staff, suppliers, POS systems, and inventory.

## Project Description
Created a scalable database architecture to streamline restaurant inventory management. The system defines clear relationships between key entities and includes risk assessments and use cases to identify vulnerabilities and improve operational resilience.

## Entity-Relationship Diagrams

### Normalized Data Model
![Normalized ERD](normalized-erd.png)

The normalized model eliminates data redundancy and ensures data integrity through proper table relationships and normalization rules (3NF). This structure optimizes for data consistency and maintenance.

---

### Denormalized Data Model
![Denormalized ERD](denormalized-erd.png)

The denormalized model is optimized for query performance in high-transaction scenarios. Strategic denormalization reduces join operations for frequently accessed data patterns in restaurant operations.

---

### Entity Relationships Overview
![Entity Relationships](entity-relationships.png)

Comprehensive view showing relationships among all system entities including managers, staff, suppliers, POS systems, and inventory items.

## Key Features

### Data Models
- **Normalized Design**: Ensures data integrity and eliminates redundancy
- **Denormalized Design**: Optimized for query performance and reporting
- **Flexible Architecture**: Supports both OLTP and OLAP requirements

### Entity Management
- **Manager Entities**: Role-based access and responsibility tracking
- **Staff Management**: Employee scheduling and task assignment
- **Supplier Relations**: Vendor management and ordering workflows
- **POS Integration**: Real-time inventory updates from sales
- **Inventory Control**: Stock levels, reorder points, and usage tracking

### Risk Assessment
- Identified system vulnerabilities and failure points
- Developed mitigation strategies for data loss scenarios
- Implemented backup and recovery procedures
- Security considerations for sensitive business data

## Use Cases

1. **Inventory Restocking**: Automated alerts when stock reaches reorder points
2. **Supplier Order Management**: Track orders from placement to delivery
3. **Staff Access Control**: Role-based permissions for inventory modifications
4. **POS Transaction Processing**: Real-time inventory deduction on sales
5. **Manager Reporting**: Generate inventory reports and analytics

## Technologies Used
- **Visual Paradigm**: Database modeling and ERD creation
- **SQL**: Database schema design and queries
- **ERD Modeling**: Entity-relationship diagram development
- **Database Design Principles**: Normalization, denormalization, optimization

## Database Schema Highlights
- Properly defined primary and foreign keys
- Referential integrity constraints
- Indexed fields for performance optimization
- Scalable architecture for business growth

## Business Impact
- Streamlined inventory tracking and management
- Reduced manual data entry errors
- Improved supplier relationship management
- Enhanced operational resilience through risk mitigation
- Scalable design accommodates restaurant expansion

## Author
**Khalia Anderson**  
Information Systems & Analytics Student  
Specializing in Database Design and Information Systems
