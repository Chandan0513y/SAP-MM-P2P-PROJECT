[README.md](https://github.com/user-attachments/files/31485621/README.md)
# SAP-MM-P2P-PROJECT
# SAP MM – Procurement & Inventory Management Project

## 📌 Project Overview
This project demonstrates a practical, hands-on implementation of the **Procure-to-Pay (P2P)** cycle using **SAP MM (Materials Management)**. It was executed on a live SAP training/practice server, covering the complete flow from Purchase Requisition to Invoice Verification, along with supporting master data, enterprise structure setup, and inventory management activities.

---

## 🎯 Objective
To gain practical, end-to-end exposure to SAP MM procurement processes and understand how purchasing, inventory, and finance integrate within a real business workflow.

---

## 🏗️ SAP MM Enterprise Structure
Configured and worked within the following organizational elements:
- **Company Code**
- **Plant**
- **Storage Location**
- **Purchasing Organization**
- **Purchasing Group**

---

## 🔄 End-to-End P2P Process Executed

| Step | Process | T-Code |
|------|---------|--------|
| 1 | Purchase Requisition (PR) Creation | ME51N |
| 2 | RFQ Creation | ME41 |
| 3 | Quotation Entry & Comparison | ME47 / ME49 |
| 4 | Purchase Order (PO) Creation | ME21N |
| 5 | Goods Receipt (GR) | MIGO |
| 6 | Invoice Verification | MIRO |

---

## 📂 Master Data Worked With
- **Material Master** – Created/maintained material records with relevant views (Basic Data, Purchasing, Accounting).
- **Vendor Master** – Set up vendor records for procurement transactions.

---

## 🔍 Sourcing & Procurement Activities
- **RFQ (Request for Quotation)** – Created and sent to vendors.
- **Quotation & Quotation Comparison** – Compared vendor quotations to select the best offer.
- **Source List** – Maintained approved sources of supply for materials.
- **Purchasing Info Record** – Linked vendor-material pricing and terms.
- **Source Determination** – Applied automatic source assignment during PR/PO processing.

---

## 📦 Inventory Management
- **Movement Types** – Used relevant movement types for goods receipt and issue postings.
- **Stock Types** – Worked with unrestricted, blocked, and quality inspection stock.
- **Goods Issue** – Posted stock consumption.
- **Transfer Posting** – Performed stock transfers between storage locations.

---

## 🔗 Process Integration
Understood how SAP MM integrates with other modules:
- **MM → FI**: Goods Receipt/Invoice Receipt (GR/IR) clearing account postings.
- **MM → Inventory Valuation**: Stock value updates upon goods movement.

---

## 🛠️ Key Learnings
- Practical understanding of how procurement documents flow sequentially and reference each other (PR → PO → GR → Invoice).
- How master data (Material & Vendor) drives accuracy in procurement transactions.
- Importance of Source Determination and Info Records in streamlining vendor selection.
- How Inventory Management transactions affect stock levels and accounting in real time.

---

## 📝 Note
This project was executed on a SAP training/practice server for learning purposes. Due to system restrictions, screenshots could not be captured; this repository focuses on detailed process documentation instead.

---

## 🧰 Tools & Skills
`SAP MM` `Procure-to-Pay (P2P)` `Material Master` `Vendor Master` `RFQ` `Purchase Order` `Goods Receipt` `Invoice Verification` `Inventory Management`
