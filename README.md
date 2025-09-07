# Product Management System

A complete ASP.NET Core MVC web application implementing full CRUD operations for product management. Built with .NET 8, Entity Framework Core, SQL Server, and Bootstrap 5.

## 🚀 Features

- **Full CRUD Operations**: Create, Read, Update, Delete products
- **Server-side Validation**: Data annotations with custom error messages
- **Entity Framework Core**: Code-first approach with migrations
- **SQL Server Database**: LocalDB with seeded sample data
- **Responsive UI**: Bootstrap 5 with Font Awesome icons
- **Clean Architecture**: Separate layers for Models, Data, Controllers, and Views
- **TempData Messages**: Success notifications after operations
- **Professional Design**: Modern, interview-ready code structure

## 🛠️ Technology Stack

- **.NET 8.0**
- **ASP.NET Core MVC**
- **Entity Framework Core 9.0**
- **SQL Server LocalDB**
- **Bootstrap 5**
- **Font Awesome 6.0**
- **jQuery Validation**

## 📋 Prerequisites

- .NET 8.0 SDK
- SQL Server LocalDB (included with Visual Studio)
- Visual Studio 2022 or VS Code (optional)

## 🚀 Getting Started

### 1. Clone or Download the Project

```bash
# If using git
git clone <repository-url>
cd ProductManagement

# Or simply download and extract the project
```

### 2. Restore Dependencies

```bash
dotnet restore
```

### 3. Update Connection String (Optional)

The default connection string uses SQL Server LocalDB. If you need to change it, edit `appsettings.json`:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=ProductManagementDB;Trusted_Connection=true;MultipleActiveResultSets=true"
  }
}
```

### 4. Run Database Migrations

```bash
# Create migration (already done)
dotnet ef migrations add InitialCreate

# Update database
dotnet ef database update
```

### 5. Run the Application

```bash
dotnet run
```

The application will be available at:
- **HTTP**: http://localhost:5000
- **HTTPS**: https://localhost:5001

## 📊 Database Schema

### Product Entity

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| Id | int | Primary Key, Identity | Unique product identifier |
| Name | string | Required, MaxLength(100) | Product name |
| Price | decimal(18,2) | Required, Range(0.01, MaxValue) | Product price |
| Description | string | Required, MaxLength(500) | Product description |

### Sample Data

The application comes with 3 sample products:
1. **Laptop** - $999.99 - High-performance laptop for professional use
2. **Smartphone** - $699.99 - Latest smartphone with advanced features  
3. **Tablet** - $399.99 - Portable tablet for entertainment and productivity

## 🎨 User Interface

### Pages and Features

1. **Home Page** (`/`)
   - Welcome page with feature overview
   - Navigation to product management
   - Responsive design showcase

2. **Product List** (`/Product`)
   - Display all products in a responsive table
   - Action buttons for CRUD operations
   - Empty state with call-to-action

3. **Product Details** (`/Product/Details/{id}`)
   - View complete product information
   - Edit and Delete action buttons
   - Professional layout with product ID display

4. **Create Product** (`/Product/Create`)
   - Form with validation
   - Real-time validation feedback
   - Currency input formatting

5. **Edit Product** (`/Product/Edit/{id}`)
   - Pre-populated form with existing data
   - Same validation as create form
   - Update confirmation

6. **Delete Product** (`/Product/Delete/{id}`)
   - Confirmation page with product details
   - Warning message
   - Safe deletion with confirmation

### UI Components

- **Bootstrap 5**: Responsive grid system and components
- **Font Awesome**: Professional icons throughout the interface
- **Custom Styling**: Enhanced visual appeal with cards and shadows
- **Form Validation**: Client-side and server-side validation
- **Success Messages**: TempData-based notifications

## 🔧 Project Structure

```
ProductManagement/
├── Controllers/
│   ├── HomeController.cs
│   └── ProductController.cs
├── Data/
│   └── ApplicationDbContext.cs
├── Models/
│   ├── ErrorViewModel.cs
│   └── Product.cs
├── Views/
│   ├── Home/
│   ├── Product/
│   │   ├── Index.cshtml
│   │   ├── Details.cshtml
│   │   ├── Create.cshtml
│   │   ├── Edit.cshtml
│   │   └── Delete.cshtml
│   └── Shared/
│       └── _Layout.cshtml
├── wwwroot/
│   ├── css/
│   ├── js/
│   └── lib/
├── Migrations/
├── Program.cs
├── appsettings.json
└── README.md
```

## 🧪 Validation Rules

### Product Model Validation

- **Name**: Required, 2-100 characters
- **Price**: Required, must be greater than 0
- **Description**: Required, 10-500 characters

### Error Messages

- Custom error messages for better user experience
- Client-side validation with jQuery
- Server-side validation with ModelState

## 🚀 Deployment

### Development

```bash
dotnet run
```

### Production

```bash
# Build for production
dotnet build --configuration Release

# Publish
dotnet publish --configuration Release --output ./publish

# Run published app
dotnet ./publish/ProductManagement.dll
```

### Database Migration in Production

```bash
# Update production database
dotnet ef database update --environment Production
```

## 🔄 Common Commands

### Entity Framework Commands

```bash
# Add new migration
dotnet ef migrations add MigrationName

# Update database
dotnet ef database update

# Remove last migration
dotnet ef migrations remove

# Generate SQL script
dotnet ef migrations script

# Drop database
dotnet ef database drop
```

### Development Commands

```bash
# Restore packages
dotnet restore

# Build project
dotnet build

# Run tests (if any)
dotnet test

# Clean solution
dotnet clean
```

## 🎯 Interview-Ready Features

This application demonstrates:

1. **Clean Architecture**: Proper separation of concerns
2. **Entity Framework Core**: Code-first migrations and data access
3. **MVC Pattern**: Controllers, Models, and Views
4. **Dependency Injection**: Proper service registration
5. **Validation**: Both client and server-side validation
6. **Responsive Design**: Mobile-first Bootstrap approach
7. **Error Handling**: Proper exception handling and user feedback
8. **Database Seeding**: Initial data setup
9. **Professional UI**: Modern, accessible interface
10. **Best Practices**: Following ASP.NET Core conventions

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📝 License

This project is licensed under the MIT License.

## 🆘 Troubleshooting

### Common Issues

1. **Database Connection Error**
   - Ensure SQL Server LocalDB is installed
   - Check connection string in appsettings.json

2. **Migration Errors**
   - Delete Migrations folder and recreate
   - Ensure database is not locked by another process

3. **Package Restore Issues**
   - Clear NuGet cache: `dotnet nuget locals all --clear`
   - Restore packages: `dotnet restore`

4. **Build Errors**
   - Clean solution: `dotnet clean`
   - Rebuild: `dotnet build`

### Getting Help

- Check the [ASP.NET Core Documentation](https://docs.microsoft.com/en-us/aspnet/core/)
- Review [Entity Framework Core Documentation](https://docs.microsoft.com/en-us/ef/core/)
- Search for similar issues on Stack Overflow

---

**Happy Coding! 🚀**
