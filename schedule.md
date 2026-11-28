# Schedule and budget
Dates are relative to lecturer-assigned start. One student works sequentially; same-day dependencies must finish before successor starts.
| Task | Start day | Due day | Hours | Dependency |
|---|---:|---:|---:|---|
| T01 | 1 | 1 | 4 | None |
| T02 | 1 | 2 | 4 | None |
| T03 | 2 | 2 | 4 | T01 |
| T04 | 3 | 4 | 4 | T03 |
| T05 | 3 | 4 | 4 | T02 |
| T06 | 3 | 4 | 4 | T03 |
| T07 | 5 | 5 | 4 | T05 |
| T08 | 6 | 6 | 4 | T05 |
| T09 | 7 | 7 | 4 | T07, T08 |
| T10 | 6 | 8 | 3 | Day 6 client request |
| T11 | 9 | 9 | 3 | T09, T10 |
| T12 | 10 | 10 | 3 | T11 |

Total: 45 hours; 2,250,000 UZS. T05 delays both interfaces; T09 delays verification; T11 delays final report.
```mermaid
flowchart LR
 T01-->T03-->T04
 T02-->T05-->T07-->T09-->T11-->T12
 T05-->T08-->T09
 T10-->T11
 T03-->T06
```
