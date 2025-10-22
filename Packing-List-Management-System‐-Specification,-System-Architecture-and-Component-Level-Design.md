# Packing List Management System- Specification, System Architecture and Component Level Design

## Introduction

Packing List Management System is a logistics system for delivery operations, packaging management, and gatepass processing. The system provides workflow automation from packaging creation to delivery tracking with PWA integration for QR code scanning.

**System features:**
- Delivery Challan generation
- Gate Pass generation
- Packing List Template
- Packing List Generation



## **1. Packaging List Management**

### **Vision**
Empower the RMG department to generate and validate packaging documentation with precision, ensuring container specifications and client-specific export data are organized and auditable.

### **Problem Statement**
Manual documentation creates:
- Duplicate entries and formatting inconsistencies  
- Unreliable container numbering and quantity mismatches  
- Version control challenges and excessive time on custom Excel outputs  
- No automated validation for data accuracy  

### **Solution**
- Direct input or bulk import from manufacturing systems  
- Auto-generation of client-compliant Excel/PDF via **Template Service**  
- Built-in validation preventing duplicates and quantity errors  
- Workflow: **Draft → Review → Finalized**  
- Digital authorization with change history and document locking  

### **Business Rules**
- Each list contains multiple container records *(ID, sizes, quantities, weights, dimensions)*  
- Finalized lists are locked and cannot be modified  
- Templates must match client formatting standards  
- Container IDs must be unique system-wide  

### **Technical Components**
- **Controller:** `PackagingListController.cs`  
- **Service:** `PackagingListService.cs`  
- **Model:** `PackagingList.cs`  
- **DTO:** `PackagingListDto.cs`  

---

## **2. Delivery Challan Creation**

### **Vision**
Automate challan generation from validated packaging records, ensuring seamless dispatch with minimal manual intervention and enhanced shipment visibility.

### **Problem Statement**
Manual workflows cause:
- Paper-based errors and delayed approvals  
- Disconnected packaging and dispatch systems  
- Incomplete transportation details  
- Poor shipment visibility and weak audit trails  

### **Solution**
- Auto-populate from finalized packaging data *(client, quantities, containers)*  
- Smart compilation with transportation details from **Trucks Module**  
- Direct **Gate Pass integration** for lifecycle tracking  
- Electronic authorization with workflow management  
- Real-time dashboards and notifications  
- Configurable declarations via **Declaration Setting Module**  

### **Business Rules**
- Only generated from **Finalized Packaging Lists**  
- Transportation details (**Trucks Module**) mandatory  
- Multiple lists can consolidate if destination/client match  
- System-assigned unique reference numbers  
- Dual-format output (digital and printable)  

### **Technical Components**
- **Controller:** `DeliveryChallanControllerCreation.cs`  
- **Service:** `DeliveryChallanServiceCreation.cs`  
- **Model:** `DeliveryChallanHeaderCreation.cs`  
- **DTO:** `DeliveryChallanHeaderCreationDto.cs`  
- **Supporting Modules:** Trucks, Declaration Settings  

---

## **3. Gate Pass Management**

### **Vision**
Establish digital exit control through Gate Passes derived from authorized delivery documentation, ensuring security, transparency, and logistics traceability.

### **Problem Statement**
Traditional gate management faces:
- Data entry errors and missing vehicle/operator details  
- Unauthorized dispatches from weak validation  
- Fragmented traffic records  
- Poor vehicle dwell time monitoring  

### **Solution**
- Comprehensive vehicle/operator documentation via **Trucks Module**  
- Permanent audit logs with timestamps  
- Dual-format passes with **QR verification codes**  
- Full **Delivery Challan integration**  
- Live security monitoring interface  
- Proactive alerts and traffic analytics  

### **Business Rules**
- Only issued from **Authorized Delivery Challans**  
- Mandatory fields: Vehicle registration, operator identity, contact, license *(synced with Trucks Module)*  
- Status changes *(Issued / Departed)* restricted to security personnel  
- System-generated unique identifiers  
- All transitions logged with timestamps and operator info  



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
---
# **Component-Level Design**

Gatepass,Template ,DeclarationSettings,PakcingList these components are defined  how much functional part of the application (component) is structured, interacts with others, and manages its data and behavior by following the OOP and SOLID Principles.
It defines the code modularity and maintainability.  

Four components will follow the same skeleton and structures(OOAD) of  classes and  code snippet. Which are illustrated below.



## Class Diagram

code snippet below.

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

## SOLID Principles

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
public interface DeclarationSettingService
{
    Task<byte[]> DeclarationSettingService(object data);
}

public class GatepassService 
{
    public async Task<byte[]> GatepassService(object data)
    {
        // Excel generation using EPPlus
    }
}


```

**Application**: Template system allows new templates without code modification. Database providers switchable through configuration.

---

### 3. Interface segregation principle

Database implementations are interchangeable.

```csharp

{
    public interface IQRScanner
    {
        Task<bool> SyncGatepass(List<Guid> ids);
    }
}

```




---

### 4. Dependency Inversion Principle (DIP)

Controllers depend on service abstractions.

```csharp


    // Services/IGatepssScanner.cs
    public class IGatepssScanner
    {
        private readonly AppDBContext _context;
        private readonly ILogger<IGatepssScanner> _logger;
        private readonly DbHelper _db;


        public IGatepssScanner(AppDBContext context, ILogger<IGatepssScanner> logger)
        {
            _context = context;
            _logger = logger;
            var useMySql = bool.Parse(Environment.GetEnvironmentVariable("USE_SERVER_SQL") ?? "false");
            var connString = useMySql
                ? Environment.GetEnvironmentVariable("SERVER_DB_CONNECTION") ?? ""
                : $"Server={Environment.GetEnvironmentVariable("LOCAL_DB_SERVER")};Database={Environment.GetEnvironmentVariable("LOCAL_DB_NAME")};User Id={Environment.GetEnvironmentVariable("LOCAL_DB_USER")};Password={Environment.GetEnvironmentVariable("LOCAL_DB_PASSWORD")};TrustServerCertificate=True;";

            _db = new DbHelper(connString, useMySql);

        }


        // Services/SyncGatepass.cs
    public async Task<bool> SyncGatepass(List<Guid> ids)
        {
            if (ids == null || ids.Count == 0)
                return false;

            var currentDate = DateTime.Now.ToString("yyyy-MM-dd");
            var currentTime = DateTime.Now.ToString("HH:mm");

            // Build parameter placeholders: @id0, @id1, ...
            var inParams = string.Join(", ", ids.Select((_, i) => $"@id{i}"));

            // Build the query
            var sql = $@"
            UPDATE DeliveryChallanHeaderCreation
            SET OutDate = @OutDate,
                OutTime = @OutTime
            WHERE Id IN ({inParams})";

            // Build parameters array
            var parameters = ids.Select((id, i) => ($"@id{i}", (object)id)).ToList();
            parameters.Add(("@OutDate", currentDate));
            parameters.Add(("@OutTime", currentTime));

            try
            {
                int rows = await _db.ExecuteAsync(sql, parameters.ToArray());
                return rows > 0;
            }
            catch (Exception ex)
            {
                // Log error
                Console.WriteLine($"Error syncing gatepasses: {ex}");
                return false;
            }
        }

       
    }

```




### 5. Liskov Substitution Principle

Database implementations are interchangeable.

```csharp

 public GatepassService(
            AppDBContext context, 
            ILogger<GatepassService> logger, 
            IConfiguration configuration,
            IQRScanner qrScanner)
        {
            _context = context;
            _logger = logger;
            _qrScanner = qrScanner;
            
            var useMySql = bool.Parse(Environment.GetEnvironmentVariable("USE_SERVER_SQL") ?? "false");
            var connString = useMySql
                ? Environment.GetEnvironmentVariable("SERVER_DB_CONNECTION") ?? ""
                : $"Server={Environment.GetEnvironmentVariable("LOCAL_DB_SERVER")};Database={Environment.GetEnvironmentVariable("LOCAL_DB_NAME")};User Id={Environment.GetEnvironmentVariable("LOCAL_DB_USER")};Password={Environment.GetEnvironmentVariable("LOCAL_DB_PASSWORD")};TrustServerCertificate=True;";

            _db = new DbHelper(connString, useMySql);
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


