# WordPress Debug & Performance Lab

**WordPress Debug & Performance Lab** is a custom, interactive sandbox environment built for WordPress Playground. It allows developers, testers, and site admins to perform real-time PHP diagnostics, stress-test database performance, inspect active hooks/filters, and analyze server memory limits in an isolated WebAssembly environment.

### Key Features
- **PHP Warnings & Notices:** Scans the runtime environment and code directory for deprecated functions and hidden warnings.
- **DB Stress Test:** Executes real database operations (table creation, batch inserts, and queries) to measure queries per second (QPS).
- **Hooks & Filters Inspector:** Analyzes active callbacks and identifies heavy-hook execution.
- **Memory Limit Diagnostics:** Displays real-time PHP memory allocations, peak usages, and defined WordPress limits.
