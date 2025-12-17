# Warehousing System (Simple)

A minimal PHP/MySQL warehousing CRUD with search.

## Features
- Items: add, edit, delete, list
- Keyword search: name, SKU, location
- Basic styling

## Requirements
- XAMPP (PHP 7.4+ recommended), MySQL

## Setup
1. Copy this folder to your XAMPP `htdocs` as `warehousing_system`.
2. Start Apache and MySQL from XAMPP Control Panel.
3. Create database and tables:
   - Open phpMyAdmin → Import `schema.sql`
   - Or run in MySQL console:
     ```sql
     SOURCE C:/xampp/htdocs/warehousing_system/schema.sql;
     ```
4. Configure DB credentials if needed in `config.php` (defaults: root, empty password).

## Usage
- Go to `http://localhost/warehousing_system/`
- Use search box to filter by name/SKU/location.
- Add items via "添加物品"; edit or delete from the table.

## Notes
- Uses PDO with prepared statements.
- `sku` is unique.
- No authentication (demo only). Add access control for production use.




