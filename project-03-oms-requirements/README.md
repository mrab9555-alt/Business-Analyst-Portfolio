# Project 3: Online Order Management System (OMS) — Business Requirements & Product Analysis

## Overview
End-to-end Business Requirements and Product Analysis for an E-Commerce **Online Order Management System (OMS)** covering order intake, real-time inventory reservation, order status tracking, self-serve cancellations, and post-delivery returns.

> **Note:** Operational SLAs, return windows (e.g., 7-day return window), and target load times (`< 2 sec`) are modeled as **illustrative assumptions** for portfolio purposes.

## Core Artifacts
* **Requirements & RTM Workbook (`Project_03_OMS_Requirements_and_RTM`):**
  * `Stakeholder_Register` — Key roles, interests, and responsibilities.
  * `BRD_Scope_and_Rules` — Business objectives (`BO-01`), scope (`SC-01`), and rules (`BR-01` to `BR-03`).
  * `Requirements_and_User_Stories` — Functional (`FR-01`–`FR-04`), Non-Functional (`NFR-01`–`NFR-02`), and User Stories (`US-01`–`US-04`) with Given/When/Then acceptance criteria.
  * `RTM_and_UAT_Cases` — Traceability matrix linking requirements and stories to UAT test cases (`UAT-01`–`UAT-06`).
* **Order Lifecycle Process Flow:**
  * `Project_03_OMS_Order_Lifecycle_Flow.png` — Visual workflow covering happy path, out-of-stock handling (`BR-01`), pre-dispatch cancellations (`BR-02`), and return window checks (`BR-03`).
  * `Project_03_OMS_Order_Lifecycle_Flow.drawio` — Editable source diagram.

## Key Business Rules
* **BR-01 (Inventory Reservation):** Confirm an order only when available stock >= ordered quantity; otherwise trigger an out-of-stock/backorder alert.
* **BR-02 (Self-Serve Cancellation):** Allow cancellation only before `Packed / Dispatched` status, automatically releasing reserved stock and triggering a refund.
* **BR-03 (Return Eligibility):** Allow return initiation only within the policy window post-delivery *(illustrative assumption: 7 days)*.

## Implementation Roadmap (Illustrative)
* **Phase 1 (Core OMS):** Order intake, validation, and real-time inventory reservation (`FR-01`, `FR-02`).
* **Phase 2 (Self-Serve Controls):** Pre-dispatch cancellation flow with auto stock release and refunds (`FR-03`).
* **Phase 3 (Post-Delivery & Audit):** Return initiation workflow, audit logging, and SLA monitoring (`FR-04`, `NFR-01`, `NFR-02`).
