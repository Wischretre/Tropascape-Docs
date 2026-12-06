# Tropascape Café ERP: Documentation

Official documentation for the **Tropascape Café ERP**, a Windows desktop application for managing café inventory, requisitions, purchasing, deliveries and operations.

This is a project of the Cebu Technological University, Main Campus, College of Technology, prepared for PC318 – Database Management Systems.

---

## Documents

| No. | Document | Folder | Contents |
|---|---|---|---|
| 01 | Software Requirements Specification (SRS) | `01-Software-Requirements/` | Scope, roles, functional and non-functional requirements, database requirements, business rules, acceptance criteria |
| 02 | Entity–Relationship Diagrams (ERD) | `02-ERD-Diagrams/` | Diagrams by functional area, a data dictionary for all 52 tables, and a relationship summary |
| 03 | Wireframes | `03-Wireframes/` | Layouts of the main screens, dialog list, and role visibility |
| 04 | User Manual | `04-User-Manuals/` | Installation, sign-in, and step-by-step procedures for each module |
| 05 | Target User Personas | `05-Target-User-Personas/` | One persona for each of the 11 seeded roles |

Each folder contains the HTML source for its document. Print the HTML to PDF with Microsoft Edge when a final copy is needed.

---

## Project Team

| Name | Account | Role | Modules |
|---|---|---|---|
| Carl Andrey Sabares | `Wischretre` | Project Manager | Authentication and login, Inventory, Delivery, Database and architecture, Installer |
| Jim Brylle Inoc | `jmbryl` | Team member | Dashboard (KPIs and notifications), Requisition (requests, history and approvals) |
| Kyla Mae Mangubat | `kailamee` | Team member | Purchasing (orders, suppliers and amendments), Settings (accounts, roles and scheduled jobs) |

---

## System Overview

The system is organized in four layers:

| Project | Responsibility |
|---|---|
| `Tropascape.Domain` | Models, enumerations and permission codes |
| `Tropascape.Data` | Repositories, the database bootstrapper, and the schema and seed script |
| `Tropascape.Services` | Business rules and permission checks |
| `Tropascape.WinForms` | Sign-in form, main window, module views and dialogs |

The solution also contains an `installer` folder with the release build script, the Inno Setup script, and a SQL Server LocalDB prerequisite.

**Modules:** Dashboard, Requisition, Inventory, Purchasing, Delivery, and Settings. Each module is shown to users only when their role has the matching permissions.

**Database:** `TropascapeDb` on Microsoft SQL Server (Express or LocalDB). It is created and seeded automatically at first start.

---

## Getting Started

### Requirements

- Windows with the .NET desktop runtime used by the solution.
- Microsoft SQL Server Express or SQL Server LocalDB. The application tries `.\SQLEXPRESS` first, then `(localdb)\MSSQLLocalDB`.
- Optional: an SMTP account for order emails.

### Running from Source

1. Open `TROPASCAPE.slnx` in Visual Studio.
2. Copy `Tropascape.WinForms/appsettings.example.json` to `appsettings.json` and adjust the values for your machine.
3. Set `Tropascape.WinForms` as the startup project and run it.
4. On first start, the application creates `TropascapeDb` and applies the schema.

### First Sign-In

The first CEO account is set up by the database bootstrapper. Change its password immediately after the first sign-in (Settings, then My Profile). See SRS requirement NFR-SEC-02 for the known default-password risk.

### Building a Release

Use `installer/build-release.ps1` to build the release package. The Inno Setup script `installer/TropascapeSetup.iss` produces the installer. The SQL Server LocalDB installer is in `installer/prereqs/`.

---

## Configuration

| File | Purpose |
|---|---|
| `Tropascape.WinForms/appsettings.example.json` | Template for local settings. Copy it to `appsettings.json`. |
| `Tropascape.WinForms/appsettings.json` | Local settings for this machine. Do not commit personal values. |
| `Tropascape.Data/Database/SchemaAndSeed.sql` | Full schema and seed data. |

Email (SMTP) settings are entered in Settings. The SMTP password is read from an environment variable named in the code, not stored in the database.

---

## Repository Notes

- Source files are in English only.
- Folders `bin`, `obj`, `.vs`, `.git`, `publish` and `dist` are build or tool output and are excluded from documentation.
- The reference formatting templates are kept in `docs-reference/`. They were used for layout and section structure only. The content of this documentation comes from the codebase.

---

## Document Status

| Document | Source | PDF |
|---|---|---|
| 01 SRS | Complete. Appendix B lists items pending verification. | Convert from HTML |
| 02 ERD | Complete. Diagrams need a visual check after conversion. | Convert from HTML |
| 03 Wireframes | Complete. Some caption checks are listed in Section 6. | Convert from HTML |
| 04 User Manual | Complete. Appendix lists steps to test against the running application. | Convert from HTML |
| 05 Personas | Complete. Needs and frustrations are assumptions to validate with staff. | Convert from HTML |

Open items that affect more than one document are recorded in the SRS, Appendix B:

- Default CEO password (NFR-SEC-02).
- Whether the Staff role should be able to submit requisitions.
- Which permission governs report export.
- Receipt photo retention period.

---

## Contact

For questions about the documentation, contact the Project Manager, Carl Andrey Sabares (`Wischretre`).
