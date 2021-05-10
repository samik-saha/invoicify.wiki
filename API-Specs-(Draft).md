
Endpoint | HTTP Method |Description                      | Request Data        | Response
---------|-------------|---------------------------------|---------------------|-----------------------------
/company | POST        |Add a new Company                | {"name":"Apple" ...}| {"status": "Created", "status_code":201, "data":"Company created successfully"}
/company | GET         |Get list of all companies        | [{"name": "Apple", ...}, {...}]
/invoice | POST        |Create a new invoice             ||
/invoice | GET         |Get list of all invoices         ||
/invoice/1234/|POST    |Add line item to invoice 1234    ||
/invoice?company=ABC| GET | Get all invoices for company ABC||
