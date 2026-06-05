# Cloud Nexus HR - Database

MySQL schema and seed data

## Files

- `schema.sql` - Database schema and table definitions
- `sample-data.sql` - Sample HR data

## Setup

```bash
mysql -h rds-endpoint -u admin -p cloudnexushr < schema.sql
mysql -h rds-endpoint -u admin -p cloudnexushr < sample-data.sql
```

## Tables

- employees
- jobs
- applicants
- applications
- leave_requests
- support_tickets
- users
