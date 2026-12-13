# Project 2: E-Commerce Order Fulfilment Process Analysis

## Overview
End-to-end business process analysis of an e-commerce order fulfilment workflow across five operational stages:
1. Order Placement & Verification
2. Inventory Allocation & Warehouse Routing
3. Picking & Packing
4. Dispatch & Carrier Handoff
5. Delivery, Exceptions & Returns (RTO / Customer Return)

> **Note on Data & Assumptions:** All operational timings, volumes, delay windows, and expected impact figures referenced in this analysis are **illustrative assumptions** created for process modeling and portfolio demonstration—not live or actual company data.

## AS-IS Workflow & Bottleneck RCA Matrix
Modeled as a 4-lane swimlane diagram in Draw.io (`Customer`, `Order & Inventory`, `Warehouse Team`, `Courier / Logistics Partner`). Delays occur primarily between **picking completion and delivery**.

| Process Stage | Delay Symptoms | Root Cause | TO-BE Recommendations | Expected Impact (Illustrative Assumptions) |
| :--- | :--- | :--- | :--- | :--- |
| **Post Picking & Packing** | Delays after picking; orders waiting in queue | Lack of order prioritization & activity sequencing | Standardize post-picking to delivery order + FIFO/SLA queue | Faster post-pick turnaround |
| **Dispatch & Carrier Handoff** | Daily courier cutoff misses; packed orders sitting idle | Lack of order / uncoordinated handoff sequence | Step-by-step dispatch SOP + cutoff alerts + user guide | Higher on-time carrier handoff |
| **Checkout Verification & Delivery** | Wrong delivery, address/pincode issues & returns/RTO | Unclear UI + technical / pincode validation issues | Clearer UI & pincode/technical validation + user tutorials | Lower wrong delivery & return/RTO rate |

## Key Performance Indicators (KPI Framework)

| KPI Name | Formula / Definition | Target Direction | Baseline & Target (Illustrative Assumption) |
| :--- | :--- | :--- | :--- |
| **Post-Pick to Delivery Lead Time** | `Avg(Delivery Timestamp - Pick Completion Timestamp)` | Decrease | Illustrative assumption only |
| **On-Time Carrier Handoff Rate (%)** | `(Orders Handed Over Before Cutoff / Total Packed Orders) * 100` | Increase | Illustrative assumption only |
| **Wrong Delivery & Return / RTO Rate (%)** | `(Wrong Delivery + RTO/Return Orders / Total Dispatched Orders) * 100` | Decrease | Illustrative assumption only |
| **SOP & User Guide Adoption Rate (%)** | `(Onboarded Users/Staff / Total Target Users/Staff) * 100` | Increase | Illustrative assumption only |
## Deliverables in This Folder
* [AS-IS_Order_Fulfilment_Process.png](AS-IS_Order_Fulfilment_Process.drawio(1).png) — 4-lane AS-IS swimlane process map (Draw.io)
* [Project_02_Order_Fulfilment_KPI_Tracker.xlsx](./Project_02_Order_Fulfilment_KPI_Tracker.xlsx) — Downloadable Excel workbook containing `Bottleneck_RCA_Matrix` and `KPI_Framework` tabs *(all operational/impact figures are illustrative assumptions)*[cite: 7]
