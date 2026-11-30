\# Fresh First – Backend API Testing Log



Date: 30 November 2026

Module: Backend API Testing

Technology: Python Flask, MySQL/MariaDB, Postman



\## 1. Verification API

\- Tested GET /api/verifications – Passed.

\- Tested POST /api/verifications – Passed.

\- Verified verification history entry.

\- Tested verification reports.



\## 2. Priority API

\- Tested GET /api/priority – Passed.

\- Tested priority filtering using ?priority=LOW – Passed.

\- Verified priority sorting.



\## 3. Actions API

\- Tested GET /api/actions – Passed.

\- Tested POST /api/actions – Passed.

\- Updated action status from PENDING to IN\_PROGRESS.

\- Updated action status from IN\_PROGRESS to DONE.

\- Verified action completion in reports.



\## 4. Dashboard API

\- Tested GET /api/dashboard – Passed.

\- Verified product and expiry counts.



\## 5. Users API

\- Tested GET /api/users using ADMIN login – Passed.

\- STAFF login attempt unsuccessful due to invalid credentials.

\- STAFF role access verification is pending.



\## 6. Settings API

\- Tested GET /api/settings – Passed.



\## 7. Reports API

\- Tested stock report – Passed.

\- Tested verification report – Passed.

\- Tested actions report – Passed.



\## 8. History API

\- Tested GET /api/history – Passed.

\- Verified product verification and action history records.



\## Pending Work

\- Confirm STAFF test credentials with the database team.

\- Complete STAFF and MANAGER role-based access testing.

\- Complete remaining backend validation checks.

\- Perform final backend review and frontend integration testing.



\## Summary

Most of the tested backend API endpoints are functioning

successfully. Role-based access verification and remaining

checks are pending.

