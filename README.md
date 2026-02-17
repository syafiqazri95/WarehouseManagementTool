# WarehouseManagementTool
Flexible Inventory Management Platform
The Spare Part Management System is a comprehensive, CSV-based inventory management application designed with universal adaptability in mind. While initially built for industrial spare parts tracking, its architecture supports diverse applications:

Industry	Use Case
🏭 Manufacturing	Spare parts, consumables, tooling inventory
🏥 Healthcare	Medical supplies, equipment tracking
📚 Library / Education	Book inventory, lab equipment, stationery
🍽️ Food & Beverage	Ingredient stock, kitchen supplies
🏢 Office Management	Stationery, IT assets, facility supplies
🚗 Automotive	Parts inventory, service tools
🏗️ Construction	Materials, safety equipment, tools
Core Strengths
✅ Zero Database Dependency — Pure CSV storage, editable in Excel/Google Sheets
✅ Portable & Lightweight — No server, no installation, runs on any Windows machine with Python
✅ Audit Trail Built-in — Every change logged with timestamp, user, and before/after values
✅ Import/Export Ready — Seamless integration with barcode/QR scanners via CSV
✅ Configurable File Paths — Centralize data on network drives or local folders
✅ Visual Stock Alerts — Color-coded dashboard for LOW/NO STOCK warnings

Key Features
Dashboard: Real-time stock status monitoring with color-coded alerts
Part Registration: 18-field master data entry with validation
Issue Out/Replenish: Cascading dropdowns, duplicate merge, max stock warnings
Advanced Search: Multi-field AND filtering with live grid editing
Audit Logging: Per-cell change tracking with original/modified values
Settings Panel: Admin-controlled file path management with login protection

Architecture & Data Flow
sql
┌─────────────────────────────────────────────────────────────┐
│                     USER INTERFACE (Tkinter)                │
├─────────────────────────────────────────────────────────────┤
│  Dashboard  │  Register  │  Issue Out  │  Replenish  │  Search
└──────┬──────┴────────┬───┴──────┬──────┴──────┬──────┴──────┘
       │               │          │             │
       ▼               ▼          ▼             ▼
┌─────────────────────────────────────────────────────────────┐
│                  BUSINESS LOGIC LAYER                       │
│  - Validation Rules  - Stock Calculations  - Audit Diffing  │
└──────────────────────┬──────────────────────────────────────┘
                       ▼
┌─────────────────────────────────────────────────────────────┐
│                   DATA PERSISTENCE LAYER                    │
│  Part_Master.csv  │  Issue_Log.csv  │  Audit_Log.csv        │
│  config.json      │  debug_runtime.log.txt                  │
└─────────────────────────────────────────────────────────────┘
Module Breakdown
A. Dashboard Module
Purpose: Centralized stock monitoring
Logic:
Reads Part_Master.csv → compares Current_Stock vs Min_Stock
Filters only LOW/NO STOCK items
Color codes: 🔴 NO STOCK (0 units) / 🟠 LOW (below minimum)
Actions: Export filtered view to CSV for reporting
B. Part Registration Module
Purpose: Add new items to inventory
Features:
18 comprehensive fields (Part Number, Name, Category, Equipment, Cabinet/Bin location, Stock levels, Brand, Cost, Lead Time, Critical flag, etc.)
Auto-incrementing serial number (No field)
Dropdown validation for Category/Critical
Calendar picker for Last Issue Date
Numeric field validation (prevents negative/text values)
Auto-generated QR code identifier: PartNumber/PartName/Equipment
C. Issue Out Module
Purpose: Track parts issued to jobs/maintenance
Workflow:
Add Row: Select Machine → filters Part Names → filters Part Numbers → auto-fills Location, Bin, Brand, Current Stock
Import CSV: Scan QR codes into CSV Column E → auto-matches via QR field → aggregates duplicate scans
Validation: Qty > 0, Qty ≤ Current Stock
Execution: Decrements stock in Part_Master.csv, logs transaction to Issue_Log.csv
Editable Grid: Double-click cells to change Machine/Part/Qty (cascading dropdowns enforce valid combinations)
D. Replenish Module
Purpose: Restock inventory
Workflow: Identical to Issue Out, but adds to stock instead of subtracting
Max Stock Warning: Prompts user if replenishment exceeds Max Stock level (Yes/No confirmation)
Duplicate Merge: Adding same part twice sums quantities
E. Check Spare Part Module
Purpose: Search & edit master data
Features:
Multi-field search (Part Number, Name, Equipment, Cabinet, Bin, Stock levels, Brand)
AND logic (all filled fields must match)
Edit Mode: Double-click any cell → inline editing
Save: Writes back to CSV + generates per-cell audit log
Audit Diff: Compares original vs modified data, logs DateTime, User, Action, RowIndex, ColumnName, Original, Changed
F. Settings Module (Admin Only)
Access Control: Username Admin123 / Password Admin_456
Configurable Paths:
Part Master Database (default: Part_Master.csv)
Issue Log Database (default: Issue_Log.csv)
Audit Log Database (default: Audit_Log.csv)
Debug Log File (default: debug_runtime.log.txt)
Persistence: Saved to config.json (survives program restarts)

System Requirements
Operating System: Windows 7/10/11 or Linux/MacOS (with tkinter support)
Python: Version 3.7 or higher
Dependencies:
bash
pip install tkcalendar
(All other libraries are Python built-ins)
Installation & First Run
Step 1: Download the Program
Save the Python script as SparePartManagement.py

Step 2: Run the Program
cmd
python SparePartManagement.py
Or double-click the .py file if Python is associated.

Step 3: Automatic File Creation
On first launch, the program automatically creates these files in the same folder:

File	Purpose	Auto-Created
Part_Master.csv	Master inventory database	✅
Issue_Log.csv	Transaction history (IN/OUT)	✅
Audit_Log.csv	Per-cell edit tracking	✅
config.json	File path settings	✅
debug_runtime.log.txt	Error/event logging	✅
⚠️ Important: If these files do NOT exist, the program creates them with preset headers matching the required structure. You can then populate Part_Master.csv manually in Excel or via the program's "New Part Register" function.

Required CSV Headers
Part_Master.csv (19 columns)
csv
No,Part_Number,Part_Name,Category,Equipment,Cabinet_No.,Bin_No.,Current_Stock,Min_Stock,Max_Stock,Status,Brand / Maker,Unit_Cost,Lead_Time_Days,Critical,Reorder_Qty,Last_Issue_Date,Remarks,QR
Issue_Log.csv (10 columns)
csv
Date,Part Number,Part Name,Equipment,Charge IN/OUT QTY,IN / OUT,Reference / Job No,Remarks,Status,User
Audit_Log.csv (9 columns)
csv
DateTime,User,Action,File,Rows,RowIndex,ColumnName,Original,Changed
📝 Note: The program ignores CSV files with different headers. Ensure your existing files match these structures, or let the program create new ones.

Changing File Locations (Admin Settings)
Scenario: Store data on a network drive (e.g., Z:\Inventory\ shared folder)
Click ⚙ Settings (top-right corner)
Enter credentials:
Username: Admin123
Password: Admin_456
For each file, click Browse and select new path:
yaml
Part Master Database: Z:\Inventory\Part_Master.csv
Issue Log Database:   Z:\Inventory\Issue_Log.csv
Audit Log Database:   Z:\Inventory\Audit_Log.csv
Debug Log File:       Z:\Inventory\debug_runtime.log.txt
Click Save Changes
✅ Effect: All future operations read/write from the new paths. Settings persist across program restarts (saved in config.json).

⚠️ Security Note: The login is single-tier (hardcoded credentials). For production use, consider encrypting the password or using Windows domain authentication.

Operational Workflows
Workflow 1: Register New Spare Part
Click New Part Register
Fill in fields (❗ Required: Part Number, Part Name, Unit, Min/Max Stock)
Auto-populated fields:
No: Auto-increments from last entry
Last Issue Date: Click calendar icon → select date
QR: Auto-generated on save (PartNumber/PartName/Equipment)
Click Save Record → Data appends to Part_Master.csv
Workflow 2: Issue Out Parts (Manual Entry)
Click Issue Out
Select Machine dropdown → filters Part Name dropdown → filters Part Number dropdown
Auto-fills: Location, Bin, Brand, Current Stock
Enter Issue Quantity (validation: > 0, ≤ Current Stock)
Click Add Row → Part appears in grid
Fill Reference / Job No, Remarks, Status (optional)
Click ISSUE OUT → Stock decrements, transaction logged
Workflow 3: Issue Out Parts (Barcode/QR Scan)
Scan barcodes into CSV file (one per row, Column E)
csv
,,,,P001/Bearing/Machine A
,,,,P001/Bearing/Machine A
,,,,P045/Filter/Machine B
Click IMPORT CSV → Select file
Result: Duplicate scans merge (2x P001 = Qty 2), auto-fills grid
Review quantities → Click ISSUE OUT
Workflow 4: Replenish Stock
(Identical to Issue Out, but adds stock instead of subtracting)

Click Replenish Part
Select part via dropdowns or import CSV
Enter Replenish Quantity
If new stock > Max Stock → Warning prompt (Continue? Yes/No)
Click REPLENISH STOCK → Logs IN transaction
Workflow 5: Search & Edit Master Data
Click Check Spare Part
Enter search terms (Part Number, Name, Equipment, etc.)
Click Search (AND logic: all filled fields must match)
Click Edit → Enable edit mode
Double-click any cell → Modify value → Press Enter
Click Save → Writes to CSV + logs changes to Audit_Log.csv
Audit Log Example:

csv
DateTime,User,Action,File,Rows,RowIndex,ColumnName,Original,Changed
2024-01-15 10:30:22,JohnDoe,Edit Part_Master,Part_Master.csv,150,12,Current_Stock,25,30
Troubleshooting
Issue	Cause	Solution
"Invalid Username or Password"	Wrong admin credentials	Use Admin123 / Admin_456 (case-sensitive)
"CSV file not found"	File moved/deleted	Let program recreate, or check Settings → Browse to correct path
Dropdown shows no options	No matching data in Part_Master	Verify Equipment/Part Name fields are populated
"Issue Quantity exceeds stock"	Insufficient inventory	Check Dashboard → Replenish first
Edit button does nothing	Not in edit mode	Click Edit → Confirm prompt → Double-click cells
Calendar not showing	Missing tkcalendar package	Run pip install tkcalendar
Best Practices
✅ Backup Files Weekly: Copy CSV files to external drive/cloud
✅ Use QR Codes: Generate unique codes (e.g., Part Number + Equipment)
✅ Regular Audits: Review Audit_Log.csv monthly for unauthorized changes
✅ Network Storage: Store CSVs on shared drive for multi-user access (⚠️ lock conflicts possible)
✅ Test Before Rollout: Use dummy data to train staff

Keyboard Shortcuts
Context	Key	Action
Date Picker	Click field	Open calendar
Search	Enter	Execute search
Grid Editing	Double-click cell	Edit mode
Grid Editing	Enter	Confirm change
Grid Editing	Esc	Cancel edit
Login	Enter	Submit credentials
ADMIN CREDENTIALS REMINDER
yaml
⚙️ Settings Access:
   Username: Admin123
   Password: Admin_456
Change Location: Only accessible after successful admin login. Use this to centralize data on network drives or relocate files without modifying code.

SUPPORT & CUSTOMIZATION
For custom field additions, validation rules, or deployment as standalone .exe:

Convert to EXE: Use pyinstaller --onefile --windowed SparePartManagement.py
Add Fields: Modify PART_MASTER_HEADERS list + corresponding forms
Change Credentials: Search for Admin123/Admin_456 in code
Program Version: 2.0.0
Developer: Syafiq Azri
License: Internal Use / Freely Modifiable

