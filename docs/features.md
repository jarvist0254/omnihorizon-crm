# Technical Specifications & Data Privacy — OmniHorizon AI CRM by JE Horizon

## Architectural Principles

1. **Local-First Execution:** All business logic, calculation engines, and file operations execute directly on the local machine.
2. **Zero Telemetry:** The application does not include third-party tracking pixels, behavioural analytics, or background telemetry beacons.
3. **Storage Isolation:** Application data is stored in the user's isolated local app directory using secure local storage (SQLite with atomic write transactions, Windows DPAPI encryption).
4. **Resilient Offline Operation:** Full functionality remains accessible without an active internet connection.

## Key Feature Matrix

### Unified customer CRM, stock inventory, quote generator, and invoicing.

Operates entirely within local process memory and writes directly to local storage.
### Live stock verification during quotation creation to prevent overselling.

Operates entirely within local process memory and writes directly to local storage.
### Seamless quote-to-invoice conversion with payment tracking.

Operates entirely within local process memory and writes directly to local storage.
### On-device AI assistance for customer communications and operational summaries.

Operates entirely within local process memory and writes directly to local storage.
### Local database architecture keeping commercial data confidential.

Operates entirely within local process memory and writes directly to local storage.


## Security & Integrity

- **Database Engine:** Embedded SQLite with Write-Ahead Logging (WAL) and foreign-key constraints.
- **Data Boundaries:** Zero customer data is uploaded to remote servers during regular usage.
