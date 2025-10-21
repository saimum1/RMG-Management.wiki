# Packing List Management System -Specification design

## Introduction

RMG Management is a logistics system for delivery operations, packaging management, and gatepass processing. The system provides workflow automation from packaging creation to delivery tracking with PWA integration for QR code scanning.

**System features:**
- Delivery Challan generation
- Gate Pass generation
- Packing List Template
- Packing List Generation

---


*Packing List:*

Vision: 
Enable the RMG (Ready-Made Garments) shipping department to create, manage, and verify packing lists accurately and efficiently. The system ensures that carton details, SKU quantities, and buyer-wise shipment information are generated in a structured and traceable format.

Business Rules:
A Packing List contains multiple Carton Details (e.g., carton number, sizes, quantities, weights).
Once a Packing List is approved, it becomes read-only and cannot be modified.
Excel templates must follow the buyer’s standard format for export.

Problem:
Manual packing list preparation often leads to:
Repeated data entry and formatting errors.
Inconsistent carton numbering and quantity mismatches.
Difficulty in tracking approved versions.
Time wasted preparing buyer-specific Excel templates manually.

Solution:
Allowing users to input or import carton data directly from production outputs.
Automatically generating structured lists in Excel/PDF templates.
Ensuring validation for duplicate carton numbers and mismatched quantities.
Providing status-based workflow (Draft → Review → Approved).
Enabling digital approval and locking of finalized lists.

*Delivery Challan generation:*

Vision:
To automate the process of generating Delivery Challans from approved Packing Lists, ensuring smooth and accurate dispatch operations with minimal manual effort.

Business Rules:
A Delivery Challan can only be created from an Approved Packing List.
Each challan must include references to Truck/Vehicle information.
Multiple Packing Lists can be combined under one Delivery Challan if the destination is the same.
Each Delivery Challan must include unique serial numbers for traceability.
System should generate both printable and digital versions for record-keeping.

Problem:
Paper-based errors and delayed approval cycles.
Lack of integration between packing and dispatch workflows.

Solution:
Auto-fetching approved Packing List data (buyer, quantity, carton info).
Generating challans with information.
Linking challans with Gate Passes for seamless shipment tracking.
Supporting digital signatures and approval workflows.
Providing reports on dispatched vs pending challans.


*Gate Pass generation:*

Vision:
Digitize and control gate movement by generating Gate Passes linked to approved Delivery Challans, ensuring security and transparency in outbound logistics.

Business Rules:
A Gate Pass can only be generated from an Approved Delivery Challan.
Each gate pass must include Truck No, Driver Name, Contact, license.
Only security-authorized personnel can mark a gate pass as Issued or Exited.
Gate Pass numbers must be system-generated and unique.
Gate Pass status changes are logged with timestamps and user info.

Problem:
Manual entry errors and missing driver/truck details.
Unauthorized dispatches due to lack of gate-level validation.
No record of vehicle movements.

Solution:
Including vehicle, driver, and security verification details.
Allowing keeping records audit of gate entries/exits.
Generating printed and digital passes with QR code for verification.
Integrating with the Delivery Challan module to maintain end-to-end shipment traceability.


---

## System Architecture

### Three-Tier Architecture

<div align="center">

```
┌─────────────────────────────────────────────────────────────┐
│                     PRESENTATION LAYER                       │
│                      (Controllers)                           │
├──────────────┬──────────────┬──────────────┬────────────────┤
│  Gatepass    │  Delivery    │  Packaging   │    Truck       │
│  Controller  │   Challan    │    List      │  Controller    │
│              │  Controller  │  Controller  │                │
└──────┬───────┴──────┬───────┴──────┬───────┴────────┬───────┘
       │              │              │                │
       ▼              ▼              ▼                ▼
┌─────────────────────────────────────────────────────────────┐
│                     BUSINESS LOGIC LAYER                     │
│                         (Services)                           │
├──────────────┬──────────────┬──────────────┬────────────────┤
│  Gatepass    │  Delivery    │  Packaging   │    Truck       │
│   Service    │   Challan    │    List      │   Service      │
│              │   Service    │   Service    │                │
└──────┬───────┴──────┬───────┴──────┬───────┴────────┬───────┘
       │              │              │                │
       └──────────────┴──────────────┴────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                      DATA ACCESS LAYER                       │
│                     (Entity Framework)                       │
│                       AppDBContext                           │
└──────────────────────────┬──────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                        DATABASE                              │
│                  SQL Server / MySQL                          │
└─────────────────────────────────────────────────────────────┘
```

</div>

### PWA Integration Flow

<div align="center">

```
┌──────────────┐
│   PWA App    │
│ QR Scanner   │
└──────┬───────┘
       │ Scan QR Code
       ▼
┌──────────────────────┐
│ GatepassController   │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│  GatepassService     │
│  - Update Status     │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────────────┐
│ DeliveryChallanService       │
│ - Update OutDate/OutTime     │
└──────┬───────────────────────┘
       │
       ▼
┌──────────────────────┐
│     Database         │
│   Status Updated     │
└──────────────────────┘
```

</div>

### Component Relationships

<div align="center">

```
┌─────────────────┐         ┌──────────────────────┐
│  GatepassHeader │────────▶│ DeliveryChallan      │
│                 │  1:1    │                      │
└─────────────────┘         └──────────────────────┘
                                      │
                                      │ 1:N
                                      ▼
                            ┌──────────────────────┐
                            │  PackagingList       │
                            └──────────────────────┘
                                      │
                        ┌─────────────┴─────────────┐
                        │                           │
                        ▼                           ▼
              ┌──────────────────┐      ┌──────────────────┐
              │    Template      │      │ DeclarationSetting│
              └──────────────────┘      └──────────────────┘
```

</div>

---

## SOLID Principles Implementation

### 1. Single Responsibility Principle (SRP)

Each service handles one domain responsibility.

```csharp
public class GatepassService
{
    private readonly AppDBContext _context;
    private readonly ILogger<GatepassService> _logger;

    public async Task<GatepassHeaderDto> CreateGatepassAsync(GatepassHeaderDto dto)
    {
        var existingGatepass = await _context.GatepassHeaders
            .AnyAsync(h => h.GatePassNo == dto.GatePassNo && h.Id != dto.Id);
        
        if (existingGatepass)
            throw new InvalidOperationException("A gatepass with this Gate Pass No. already exists.");

        var header = new GatepassHeader
        {
            Id = dto.Id == Guid.Empty ? Guid.NewGuid() : dto.Id,
            GatePassNo = dto.GatePassNo,
            Date = dto.Date,
            CompanyName = dto.CompanyName,
            TruckNo = dto.TruckNo,
            DriverName = dto.DriverName
        };

        _context.GatepassHeaders.Add(header);
        await _context.SaveChangesAsync();
        return dto;
    }
}

public class DeliveryChallanServiceCreation
{
    private readonly AppDBContext _context;
    
    public async Task<DeliveryChallanHeaderCreationDto> CreateDeliveryChallanAsync(
        DeliveryChallanHeaderCreationDto dto)
    {
        var header = new DeliveryChallanHeaderCreation
        {
            Id = dto.Id == Guid.Empty ? Guid.NewGuid() : dto.Id,
            ChallanNo = dto.ChallanNo,
            ExistingTruckNo = dto.ExistingTruckNo,
            InDate = dto.InDate,
            DriverName = dto.DriverName
        };

        _context.DeliveryChallanHeaderCreation.Add(header);
        await _context.SaveChangesAsync();
        return dto;
    }
}
```

---

### 2. Open/Closed Principle (OCP)

System is extensible without modifying existing code.

```csharp
public interface IDocumentGenerator
{
    Task<byte[]> GenerateDocument(object data);
}

public class ExcelDocumentGenerator : IDocumentGenerator
{
    public async Task<byte[]> GenerateDocument(object data)
    {
        // Excel generation using EPPlus
    }
}

public class PdfDocumentGenerator : IDocumentGenerator
{
    public async Task<byte[]> GenerateDocument(object data)
    {
        // PDF generation
    }
}
```

**Application**: Template system allows new templates without code modification. Database providers switchable through configuration.

---

### 3. Liskov Substitution Principle (LSP)

Database implementations are interchangeable.

```csharp
// Configuration in Program.cs
var useServer = bool.Parse(Environment.GetEnvironmentVariable("USE_MYSQL") ?? "false");
string connectionString = useServer
    ? Environment.GetEnvironmentVariable("SERVER_DB_CONNECTION") ?? ""
    : $"Server={Environment.GetEnvironmentVariable("LOCAL_DB_SERVER")};...";

builder.Services.AddDbContext<AppDBContext>(options =>
{
    if (useServer)
        options.UseMySql(connectionString, ServerVersion.AutoDetect(connectionString));
    else
        options.UseSqlServer(connectionString);
});
```

Services work with either database implementation through `AppDBContext` abstraction.


---

### 4. Dependency Inversion Principle (DIP)

Controllers depend on service abstractions.

```csharp
public class GatepassController : ControllerBase
{
    private readonly GatepassService _gatepassService;
    
    public GatepassController(GatepassService gatepassService)
    {
        _gatepassService = gatepassService;
    }
    
    [HttpPost]
    public async Task<IActionResult> Create([FromBody] GatepassHeaderDto dto)
    {
        var result = await _gatepassService.CreateGatepassAsync(dto);
        return Ok(result);
    }
}

// Dependency injection registration
builder.Services.AddScoped<GatepassService>();
builder.Services.AddScoped<DeliveryChallanServiceCreation>();
builder.Services.AddScoped<TruckService>();
```

---

## OOP Principles

### 1. Encapsulation

Data and methods bundled within classes with controlled access.

```csharp
public class GatepassHeader
{
    public Guid Id { get; set; }
    public string GatePassNo { get; set; }
    public DateTime Date { get; set; }
    public string CompanyName { get; set; }
    public string TruckNo { get; set; }
    public string DriverName { get; set; }
    public string DriverPhone { get; set; }
}

public class DeclarationSetting
{
    private string _questionsJson;
    
    public Guid Id { get; set; }
    public string CompanyName { get; set; }
    public DateTime CreatedAt { get; set; }
    
    public List<string> GetQuestions()
    {
        return JsonSerializer.Deserialize<List<string>>(_questionsJson) ?? new List<string>();
    }
    
    public void SetQuestions(List<string> questions)
    {
        _questionsJson = JsonSerializer.Serialize(questions);
    }
}
```

---

### 2. Abstraction

Complex implementation details hidden behind interfaces.

```csharp
public abstract class BaseService<T>
{
    protected readonly AppDBContext _context;
    protected readonly ILogger<T> _logger;
    
    protected BaseService(AppDBContext context, ILogger<T> logger)
    {
        _context = context;
        _logger = logger;
    }
    
    public abstract Task<List<T>> GetAllAsync();
    public abstract Task<T> GetByIdAsync(Guid id);
}
```

**Application**: TemplateService abstracts Excel generation complexity, exposing simple methods for template operations.

---

### 3. Inheritance

Common functionality shared through base classes.

```csharp
public class BaseDocument
{
    public Guid Id { get; set; }
    public string DocumentNo { get; set; }
    public DateTime DocumentDate { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime UpdatedAt { get; set; }
}

public class GatepassHeader : BaseDocument
{
    public string CompanyName { get; set; }
    public string TruckNo { get; set; }
}

public class DeliveryChallanHeaderCreation : BaseDocument
{
    public string ChallanNo { get; set; }
    public string ExistingTruckNo { get; set; }
}
```

---



## Design Patterns



**Application**: Services use `AppDBContext` directly as repository implementation through Entity Framework Core.

---

### 1. Service Layer Pattern

```csharp
public class TemplateService
{
    private readonly AppDBContext _context;
    private readonly ILogger<TemplateService> _logger;
    private readonly PackagingListService _packagingListService;

    public async Task<byte[]> GenerateExcelWithDataAsync(Guid templateId, Guid packingListId)
    {
        var template = await _context.Templates
            .Include(t => t.Mappings)
            .FirstOrDefaultAsync(t => t.Id == templateId);

        var packagingList = await _context.PackagingLists
            .FirstOrDefaultAsync(pl => pl.Id == packingListId);

        // Generate Excel with template and data
        using (var package = new ExcelPackage())
        {
            var worksheet = package.Workbook.Worksheets.Add("Data");
            // Populate worksheet
            return package.GetAsByteArray();
        }
    }
}
```

---


## Class Diagram

```mermaid
classDiagram
    class GatepassHeader {
        +Guid Id
        +string GatePassNo
        +DateTime Date
        +string CompanyName
        +string TruckNo
        +string DriverName
        +string DriverPhone
    }
    
    class DeliveryChallanHeaderCreation {
        +Guid Id
        +string ChallanNo
        +string ExistingTruckNo
        +DateTime InDate
        +string DriverName
        +DateTime OutDate
        +decimal RentedAmount
    }
    
    class PackagingList {
        +Guid Id
        +string PackageNo
        +DateTime PackageDate
        +Guid TemplateId
        +Guid DeclarationSettingId
        +string PackingDetailsJson
        +List~PackingDetail~ GetPackingDetails()
    }
    
    class Truck {
        +Guid Id
        +string TruckNumber
        +string DriverName
        +string DriverPhone
        +string TruckLicense
        +DateTime CreatedAt
    }
    
    class Template {
        +Guid Id
        +string Name
        +byte[] FileContent
        +List~TemplateMapping~ Mappings
    }
    
    class DeclarationSetting {
        +Guid Id
        +string CompanyName
        +string QuestionsJson
        +List~string~ GetQuestions()
        +SetQuestions(questions)
    }
    
    class GatepassService {
        -AppDBContext context
        +CreateGatepassAsync(dto)
        +GetGatepassByIdAsync(id)
        +DeleteGatepassAsync(id)
        +SyncGatepassAsync(ids)
    }
    
    class DeliveryChallanService {
        -AppDBContext context
        +CreateDeliveryChallanAsync(dto)
        +GetDeliveryChallansAsync()
        +DeleteDeliveryChallanAsync(id)
    }
    
    GatepassHeader "1" --> "1" DeliveryChallanHeaderCreation
    GatepassHeader "1" --> "1" Truck
    DeliveryChallanHeaderCreation "1" --> "*" PackagingList
    PackagingList "1" --> "1" Template
    PackagingList "1" --> "1" DeclarationSetting
    GatepassService --> GatepassHeader
    DeliveryChallanService --> DeliveryChallanHeaderCreation
    GatepassService --> DeliveryChallanService
```

---

## System Sequence Flow

```mermaid
sequenceDiagram
    actor User
    participant PWA
    participant GC as Gatepass API
    participant DC as Delivery Challan API
    participant DB as Database
    
    User->>DC: Create Delivery Challan
    DC->>DB: Save Challan
    DB-->>DC: Challan ID: 201
    
    User->>GC: Create Gate Pass (Challan 201)
    GC->>DB: Save Gate Pass with QR
    DB-->>GC: Gate Pass ID: 301
    
    User->>PWA: Scan QR Code (301)
    PWA->>GC: Update Status "In Transit"
    GC->>DC: Update Challan Status
    DC->>DB: Update OutDate/OutTime
    DB-->>DC: Updated
    DC-->>GC: Confirmed
    GC-->>PWA: Success
    
    User->>PWA: Scan at Destination
    PWA->>GC: Update Status "Delivered"
    GC->>DC: Mark Delivered
    DC->>DB: Final Update
```

### Workflow Steps

1. **Challan Creation**: User creates delivery challan with truck and packaging details
2. **Gate Pass**: Gate pass generated with QR code linked to challan
3. **QR Scan**: PWA scans QR at checkpoint, updates gate pass status
4. **Cascade Update**: Gate pass update triggers delivery challan status change
5. **Completion**: Final scan marks delivery complete

---

## Technical Stack

- **.NET 8.0 Web API**: Backend framework
- **Entity Framework Core 9.0**: ORM with SQL Server/MySQL support
- **EPPlus 8.2.1**: Excel operations
- **ClosedXML 0.95.1**: Excel generation
- **QRCoder 1.6.0**: QR code generation
- **Swashbuckle 6.6.2**: API documentation
