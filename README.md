# Project 6 – Supplier Master Data (MM / RAP)

**Author:** Hugo Mayorga  
**Certification:** SAP Certified Associate – Back-End Developer (ABAP Cloud)  
**Environment:** SAP BTP ABAP Environment (Trial) | Eclipse ADT  

---

## Business Context
In a hotel, managing supplier information is critical for procurement efficiency. This project provides a complete supplier master with contact details, product category, active status, and a performance evaluation system scoring each supplier on price, quality, and delivery. This data feeds directly into the purchasing and quotation processes.

## Technical Stack
- SAP RAP (Restful ABAP Programming Model)
- Core Data Services (CDS) – Interface View + Projection View
- Fiori Elements (List Report)
- OData V4
- SAP BTP ABAP Environment
- SAP S/4HANA Cloud (compatible development stack)

## Artifacts Created
| Artifact | Name | Description |
|---|---|---|
| Database Table | `ZPROVEEDOR` | Supplier master data |
| CDS Interface View | `ZI_Proveedor` | Root view entity |
| CDS Projection View | `ZC_Proveedor` | Fiori UI annotations |
| Behavior Definition | `ZI_PROVEEDOR` | Managed behavior with validations |
| Behavior Definition | `ZC_PROVEEDOR` | Projection with create/update/delete |
| Behavior Implementation | `ZBP_I_PROVEEDOR` | Business logic handler |
| Service Definition | `ZUI_PROVEEDOR` | Exposes entity |
| Service Binding | `ZUI_PROVEEDOR_O4` | OData V4, published |

## Business Logic Implemented
- Supplier performance tracked with scores 1-5 for price, quality and delivery
- Active/inactive flag to control which suppliers are available for purchasing
- Category classification (Food, Beverages, Cleaning, Maintenance, Electronics)
- 10 suppliers registered across Uruguay and Argentina

## App Screenshot
![Maestro de Proveedores](proveedores-preview.png)

---

## Part of SAP ABAP Portfolio
Full portfolio: [github.com/HUGOOMP93/sap-abap-portfolio](https://github.com/HUGOOMP93/sap-abap-portfolio)
