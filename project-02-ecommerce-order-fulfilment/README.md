# Project 2: E-Commerce Order Fulfilment Process Analysis

## Overview
End-to-end business process analysis of an e-commerce order fulfilment workflow across five operational stages:
1. Order Placement & Verification
2. Inventory Allocation & Warehouse Routing
3. Picking & Packing
4. Dispatch & Carrier Handoff
5. Delivery, Exceptions & Returns (RTO / Customer Return)

> **Note on Data & Assumptions:** All operational timings, volumes, delay windows, and expected impact figures referenced in this analysis are **illustrative assumptions** created for process modeling and portfolio demonstration—not live or actual company data.

## AS-IS Workflow & Bottlenecks
* **4-Lane Swimlane Map:** Modeled in Draw.io across `Customer`, `Order & Inventory`, `Warehouse Team`, and `Courier / Logistics Partner`.
* **Key Delay Window:** Delays occur primarily between **picking completion and delivery**.
* **Root Causes Identified:**
  * **Lack of Order / Sequencing:** Missing order prioritization and structured activity handoffs from picking through dispatch and delivery.
  * **Unclear UI & Technical / Pincode Issues:** Confusing UI and technical/pincode validation gaps leading to address/pincode errors, wrong deliveries, and returns/RTO.

## TO-BE Recommendations
1. **Standardize Post-Picking to Delivery Flow:** Define the proper sequence and process for each activity from picking to delivery so handoffs and prioritization are consistent.
2. **User Guides & Tutorials:** Provide clear user guides and walkthrough tutorials to support user education and make the process practical and effective.

## Key Performance Indicators (KPIs)
* **Post-Pick to Delivery Lead Time** *(Target direction: Decrease — illustrative assumption)*
* **On-Time Carrier Handoff Rate (%)** *(Target direction: Increase — illustrative assumption)*
* **Wrong Delivery & Return / RTO Rate (%)** *(Target direction: Decrease — illustrative assumption)*
* **SOP & User Guide Adoption Rate (%)** *(Target direction: Increase — illustrative assumption)*

## Deliverables
* AS-IS Swimlane Diagram (Draw.io / exported image)
* KPI & RCA Tracker (`Project_02_Order_Fulfilment_KPI_Tracker` in Google Sheets)
