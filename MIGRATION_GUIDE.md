# Migration Commands Guide

This guide provides all the Entity Framework Core migration commands you'll need for the Product Management System.

## 📋 Prerequisites

Ensure you have the following installed:
- .NET 8.0 SDK
- Entity Framework Core Tools

Install EF Core Tools if not already installed:
```bash
dotnet tool install --global dotnet-ef
```

## 🚀 Initial Setup

### 1. Create Initial Migration
```bash
dotnet ef migrations add InitialCreate
```

### 2. Update Database
```bash
dotnet ef database update
```

## 🔄 Common Migration Commands

### Add New Migration
```bash
# Add a new migration with a descriptive name
dotnet ef migrations add AddNewFieldToProduct

# Example: Add a new field to the Product model
dotnet ef migrations add AddCategoryToProduct
```

### Update Database
```bash
# Apply all pending migrations
dotnet ef database update

# Apply specific migration
dotnet ef database update MigrationName

# Rollback to previous migration
dotnet ef database update PreviousMigrationName
```

### Remove Migration
```bash
# Remove the last migration (if not applied to database)
dotnet ef migrations remove

# Remove specific migration
dotnet ef migrations remove MigrationName
```

### Generate SQL Script
```bash
# Generate SQL script for all migrations
dotnet ef migrations script

# Generate SQL script from specific migration
dotnet ef migrations script FromMigrationName

# Generate SQL script to specific migration
dotnet ef migrations script ToMigrationName

# Generate SQL script between migrations
dotnet ef migrations script FromMigrationName ToMigrationName
```

## 🗄️ Database Commands

### Drop Database
```bash
# Drop the entire database
dotnet ef database drop

# Drop database with confirmation
dotnet ef database drop --force
```

### Create Database
```bash
# Create database from migrations
dotnet ef database update
```

## 🔍 Information Commands

### List Migrations
```bash
# List all migrations
dotnet ef migrations list

# List migrations with details
dotnet ef migrations list --verbose
```

### Database Information
```bash
# Show database connection info
dotnet ef dbcontext info

# Show database connection info with details
dotnet ef dbcontext info --verbose
```

## 🛠️ Development Workflow

### Typical Development Process

1. **Modify Model**
   ```csharp
   // Add new property to Product model
   public string Category { get; set; }
   ```

2. **Create Migration**
   ```bash
   dotnet ef migrations add AddCategoryToProduct
   ```

3. **Review Migration**
   ```bash
   # Check the generated migration file in Migrations folder
   ```

4. **Apply Migration**
   ```bash
   dotnet ef database update
   ```

5. **Test Application**
   ```bash
   dotnet run
   ```

### Rollback Process

If you need to rollback a migration:

1. **Check Current State**
   ```bash
   dotnet ef migrations list
   ```

2. **Rollback to Previous Migration**
   ```bash
   dotnet ef database update PreviousMigrationName
   ```

3. **Remove Migration (if not applied)**
   ```bash
   dotnet ef migrations remove
   ```

## 🚨 Troubleshooting

### Common Issues

1. **Migration Already Exists**
   ```bash
   # Remove the migration first
   dotnet ef migrations remove
   
   # Then create new one
   dotnet ef migrations add NewMigrationName
   ```

2. **Database Connection Issues**
   ```bash
   # Check connection string in appsettings.json
   # Ensure SQL Server LocalDB is running
   ```

3. **Migration Conflicts**
   ```bash
   # Generate SQL script to review changes
   dotnet ef migrations script
   
   # Apply manually if needed
   ```

### Reset Database

If you need to completely reset the database:

```bash
# Drop database
dotnet ef database drop --force

# Remove all migrations
# Delete the Migrations folder manually

# Create new initial migration
dotnet ef migrations add InitialCreate

# Update database
dotnet ef database update
```

## 📝 Best Practices

1. **Always review migrations** before applying them
2. **Use descriptive names** for migrations
3. **Test migrations** on a copy of production data
4. **Backup database** before major migrations
5. **Use transactions** for complex migrations
6. **Document breaking changes** in migration comments

## 🔗 Useful Resources

- [Entity Framework Core Migrations](https://docs.microsoft.com/en-us/ef/core/managing-schemas/migrations/)
- [EF Core CLI Reference](https://docs.microsoft.com/en-us/ef/core/cli/dotnet)
- [Migration Best Practices](https://docs.microsoft.com/en-us/ef/core/managing-schemas/migrations/best-practices)

---

**Happy Migrating! 🚀**
