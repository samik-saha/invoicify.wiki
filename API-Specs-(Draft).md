
Endpoint | HTTP Method |Description                      | Request Data        | Response
---------|-------------|---------------------------------|---------------------|-----------------------------
/company | POST        |Add a new Company                | `{"name":"Apple" ...}`| `{"status": "Created", "status_code":201, "data":"Company created successfully"}`
/company | GET         |Get list of all companies        | `[{"name": "Apple", ...}, {...}]`
/invoices | POST        |Create a new invoice             | `{"company": "Apple"}`|
/invoices | GET         |Get list of all invoices         ||`[{"invoice_number":1234, "company":"Apple", "creation_date":"05/09/2021","modified_date":"05/10/2021", "total":100.34, "payment_status":"Unpaid", "line_items":[{"description":"digital art 12", quantity:2, fee: 10.00, total_fee: 20.00},{...}]]}`
/invoices/1234/|POST    |Add line item to invoice 1234    ||
/invoices/1234/|DELETE  |Delete invoice 1234    | |`{"status": "OK", "status_code":200, "data":"Invoice deleted successfully."}`
/invoices/1234/|POST    |Update invoice 1234    | `{"company": "Microsoft", "payment_status":"Paid"}`|`{"status": "OK", "status_code":200, "data":"Invoice updated successfully."}`
/invoices?company=ABC| GET | Get all invoices for company ABC||
