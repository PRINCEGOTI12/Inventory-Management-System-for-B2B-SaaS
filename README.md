# Inventory-Management-System-for-B2B-SaaS

### Part 1: Code Review & Debugging

#### Identify Issues & Explain Impact

* **Lack of Atomicity:** Using two `db.session.commit()` calls is dangerous. If the second commit fails, you're left with an orphaned product in the database, leading to **inconsistent data**.
* **Missing Input Validation:** The code blindly trusts `request.json`. This will cause the app to crash with a 500 error if any keys are missing or if the data types are wrong.
* **No SKU Uniqueness Check:** The code doesn't check if a SKU already exists. This violates the business rule and will either cause a database error or allow **corrupt duplicate data**.
* **Flawed Data Model:** Storing `warehouse_id` on the `Product` is a major logic error. It makes it impossible for a product to exist in **multiple warehouses**, which is a core requirement.
* **Missing Foreign Key Validation:** The code doesn't check if the `warehouse_id` is valid. A non-existent ID will cause a database error and a generic 500 response instead of a helpful 400 Bad Request.
* **Poor HTTP Semantics:** The endpoint returns 200 OK instead of the correct **201 Created** for a new resource. It also lacks specific error codes (like 400 for bad data or 409 for a duplicate SKU).
-----

#### Corrected Code

```python
from flask import request, jsonify
from app import app, db
from models import Product, Inventory, Warehouse
from decimal import Decimal, InvalidOperation
import sqlalchemy.exc

# A simple helper for validation
def validate_product_data(data):
    """Validates required fields and types for product creation."""
    required_fields = ['name', 'sku', 'price', 'warehouse_id', 'initial_quantity']
    errors = []

    for field in required_fields:
        if field not in data:
            errors.append(f"Missing required field: '{field}'")
    if errors:
        return None, errors

    try:
        price = Decimal(data['price'])
        if price < 0:
            errors.append("Price must be a non-negative number.")
    except (InvalidOperation, TypeError):
        errors.append("Price must be a valid decimal number.")
        
    try:
        quantity = int(data['initial_quantity'])
        if quantity < 0:
            errors.append("Initial quantity must be a non-negative integer.")
        data['initial_quantity'] = quantity 
    except (ValueError, TypeError):
        errors.append("Initial quantity must be a valid integer.")

    if errors:
        return None, errors
        
    data['price'] = price 
    return data, None


@app.route('/api/products', methods=['POST'])
def create_product():
    """
    Creates a new product and adds its initial inventory to a warehouse.
    This is an atomic transaction.
    """
    data = request.json
    if not data:
        return jsonify({"error": "No JSON payload provided."}), 400

    # 1. VALIDATION
    validated_data, errors = validate_product_data(data)
    if errors:
        return jsonify({"error": "Validation failed", "messages": errors}), 400

    # 2. CHECK FOREIGN KEYS & UNIQUENESS
    # Check if SKU already exists
    if Product.query.filter_by(sku=validated_data['sku']).first():
        return jsonify({"error": f"Product with SKU '{validated_data['sku']}' already exists."}), 409
        
    # Check if Warehouse exists
    warehouse = Warehouse.query.get(validated_data['warehouse_id'])
    if not warehouse:
        return jsonify({"error": f"Warehouse with id '{validated_data['warehouse_id']}' not found."}), 400

    # 3. ATOMIC TRANSACTION
    try:
        # Create new product (note: warehouse_id is NOT part of the Product model)
        new_product = Product(
            name=validated_data['name'],
            sku=validated_data['sku'],
            price=validated_data['price']
            # We would also link company_id here, e.g., company_id=g.user.company_id
        )
        db.session.add(new_product)
        
        # We must flush the session to get the new_product.id
        # without committing the transaction.
        db.session.flush() 

        # Create initial inventory record
        new_inventory = Inventory(
            product_id=new_product.id,
            warehouse_id=warehouse.id,
            quantity=validated_data['initial_quantity']
        )
        db.session.add(new_inventory)

        # Commit the single, atomic transaction
        db.session.commit()
        
        # Return 201 Created with the new product info
        return jsonify({
            "message": "Product created successfully",
            "product": new_product.to_dict() # Assumes a .to_dict() method
        }), 201

    except sqlalchemy.exc.SQLAlchemyError as e:
        # Rollback the entire transaction on any error
        db.session.rollback()
        return jsonify({"error": "Database error", "message": str(e)}), 500
    except Exception as e:
        db.session.rollback()
        return jsonify({"error": "An unexpected error occurred", "message": str(e)}), 500

```

-----

### Part 2: Database Design

#### Design Schema (Text Description & DDL)

**Tables:**

1.  **`companies`**: Stores the B2B customers (tenants).
2.  **`warehouses`**: Each warehouse belongs to one company.
3.  **`suppliers`**: Stores supplier information.
4.  **`product_types`**: Stores product categories and their shared rules (like low stock threshold).
5.  **`products`**: The master definition of a product. Linked to a company.
6.  **`inventory`**: The link table storing the *quantity* of a `product` at a specific `warehouse`.
7.  **`inventory_logs`**: An audit trail fulfilling the "track when inventory levels change" requirement.
8.  **`product_suppliers`**: A join table to allow a product to be supplied by *multiple* suppliers (a more flexible M2M design).
9.  **`bundle_components`**: A self-referential table to manage product bundles (Bill of Materials).
10. **`sales_logs`**: A simple table to track sales, which helps satisfy the "recent sales activity" rule in Part 3.

<!-- end list -->

```sql
-- Using PostgreSQL syntax

CREATE TABLE companies (
    id INT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
    name VARCHAR(255) NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE warehouses (
    id INT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
    company_id INT NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    name VARCHAR(255) NOT NULL,
    location_address TEXT
);

CREATE TABLE suppliers (
    id INT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
    name VARCHAR(255) NOT NULL,
    contact_email VARCHAR(255),
    contact_phone VARCHAR(50)
    -- Note: This is a global table. A company_id could be added if suppliers are tenant-specific.
);

CREATE TABLE product_types (
    id INT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
    name VARCHAR(100) NOT NULL UNIQUE,
    -- Added for Part 3 requirement
    low_stock_threshold INT NOT NULL DEFAULT 10
);

CREATE TABLE products (
    id INT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
    company_id INT NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    product_type_id INT REFERENCES product_types(id),
    name VARCHAR(255) NOT NULL,
    sku VARCHAR(100) NOT NULL,
    price DECIMAL(10, 2) NOT NULL DEFAULT 0.00,
    -- This product is a bundle (contains other products)
    is_bundle BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    
    -- A product's SKU must be unique *within* a company
    UNIQUE(company_id, sku)
);

CREATE TABLE inventory (
    id INT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
    product_id INT NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    warehouse_id INT NOT NULL REFERENCES warehouses(id) ON DELETE CASCADE,
    quantity INT NOT NULL CHECK (quantity >= 0) DEFAULT 0,
    
    -- A product can only have one inventory record per warehouse
    UNIQUE(product_id, warehouse_id)
);

CREATE TABLE inventory_logs (
    id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
    inventory_id INT NOT NULL REFERENCES inventory(id) ON DELETE RESTRICT,
    -- user_id INT REFERENCES users(id), -- Would also add a users table
    old_quantity INT NOT NULL,
    new_quantity INT NOT NULL,
    change_reason VARCHAR(50) NOT NULL, -- e.g., 'sale', 'restock', 'audit_adjustment'
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE product_suppliers (
    product_id INT NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    supplier_id INT NOT NULL REFERENCES suppliers(id) ON DELETE CASCADE,
    PRIMARY KEY (product_id, supplier_id)
);

CREATE TABLE bundle_components (
    -- The product ID of the bundle itself
    bundle_product_id INT NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    -- The product ID of a component within the bundle
    component_product_id INT NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    -- How many of this component are in the bundle
    quantity INT NOT NULL CHECK (quantity > 0),
    
    PRIMARY KEY (bundle_product_id, component_product_id)
);

CREATE TABLE sales_logs (
    id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
    product_id INT NOT NULL REFERENCES products(id),
    warehouse_id INT NOT NULL REFERENCES warehouses(id),
    quantity_sold INT NOT NULL,
    sold_at TIMESTAMPTZ DEFAULT NOW(),
    
    -- Helps satisfy "recent sales activity" for Part 3
    FOREIGN KEY (product_id, warehouse_id) REFERENCES inventory(product_id, warehouse_id)
);

-- Indexes for performance
CREATE INDEX ON warehouses (company_id);
CREATE INDEX ON products (company_id);
CREATE INDEX ON products (product_type_id);
CREATE INDEX ON inventory (product_id);
CREATE INDEX ON inventory (warehouse_id);
CREATE INDEX ON inventory_logs (inventory_id);
CREATE INDEX ON inventory_logs (created_at);
CREATE INDEX ON sales_logs (product_id, warehouse_id, sold_at);
```

-----

### Key Questions for the Product Team

* **SKU Uniqueness:** Is a SKU unique across the *entire platform* or just *within* a single company?
* **Supplier Relationship:** Can a product have *multiple* suppliers, or just one?
* **Bundle Logic:** Are bundles "virtual" (selling components) or "pre-assembled" (with their own stock)?
* **"Recent Sales" Window:** What is the exact time frame for "recent sales" (e.g., 7, 30, 90 days)?
* **Inventory Log Reasons:** What specific reasons for stock changes (e.g., 'sale', 'restock', 'damaged') do we need to track?

### Design Decisions Explained

* **`inventory` Table:** This is a join table linking **Products** and **Warehouses** (a many-to-many relationship) and holding the `quantity` for each specific pair.
* **`inventory_logs` Table:** A separate, append-only table provides a full, immutable audit trail. This keeps the main `inventory` table small and fast for updates.
* **`bundle_components` Table:** This self-referential table creates a classic "Bill of Materials," allowing a bundle product to be defined by its component products.
* **Indexes:** Added to all foreign keys and columns used in `WHERE` clauses to ensure fast query performance.
* **`sales_logs` Table:** A dedicated table was created to easily and quickly find "recent sales," which is a specific requirement for the low-stock alert feature.
-----

### Part 3: API Implementation (Low-Stock Alerts)

#### Assumptions

* **Database:** I'm using the schema I designed in Part 2.
* **"Recent Sales":** Assumed to be **any sales in the last 30 days**.
* **"Days Until Stockout":** Calculated as `(Total Sales in Last 30 Days) / 30`.
* **Supplier Info:** Assumed one default supplier per product; the supplier object will be `null` if none is set.
* **Authentication:** Assumed the user is already authenticated and authorized for the `company_id`.
  
#### Implementation (Python/Flask + SQLAlchemy)

```python
from flask import jsonify
from app import app, db
from models import Company, Product, Warehouse, Inventory, ProductType, Supplier, SalesLog
from datetime import datetime, timedelta
from sqlalchemy import text, func, and_

def calculate_days_until_stockout(current_stock, avg_daily_sales):
    """Helper function to safely calculate stock-out days."""
    if not avg_daily_sales or avg_daily_sales <= 0:
        return None  # No sales, so stockout is "infinite" or N/A
    
    # Use floor division or round to return a clean integer day count
    return round(current_stock / avg_daily_sales)

@app.route('/api/companies/<int:company_id>/alerts/low-stock', methods=['GET'])
# @auth_required(company_id=company_id) # Assumed auth
def get_low_stock_alerts(company_id):
    """
    Returns low-stock alerts for a company, calculated based on 
    product-type thresholds and recent sales activity (last 30 days).
    """
    
    # 1. Check if company exists
    company = Company.query.get(company_id)
    if not company:
        return jsonify({"error": "Company not found"}), 404

    # 2. Define time window for "recent sales"
    RECENT_DAYS = 30
    cutoff_date = datetime.utcnow() - timedelta(days=RECENT_DAYS)

    # 3. This is a complex report. A single, powerful SQL query is the
    query = text(f"""
        WITH recent_sales_summary AS (
            SELECT
                product_id,
                warehouse_id,
                SUM(quantity_sold) AS total_sold_recent,
                -- Calculate average daily sales over the window
                SUM(quantity_sold) / {float(RECENT_DAYS)} AS avg_daily_sales
            FROM sales_logs
            WHERE sold_at >= :cutoff_date
            -- Ensure sales belong to this company's warehouses
            AND warehouse_id IN (SELECT id FROM warehouses WHERE company_id = :company_id)
            GROUP BY product_id, warehouse_id
            -- Filter out items with no sales
            HAVING SUM(quantity_sold) > 0
        )
        
        -- Main query to select low-stock items THAT HAVE recent sales
        SELECT
            p.id AS product_id,
            p.name AS product_name,
            p.sku,
            w.id AS warehouse_id,
            w.name AS warehouse_name,
            i.quantity AS current_stock,
            pt.low_stock_threshold AS threshold,
            sales.avg_daily_sales,
            s.id AS supplier_id,
            s.name AS supplier_name,
            s.contact_email AS supplier_email
        FROM inventory i
        JOIN products p ON i.product_id = p.id
        JOIN warehouses w ON i.warehouse_id = w.id
        JOIN product_types pt ON p.product_type_id = pt.id
        -- INNER JOIN enforces "recent sales activity" rule.
        -- We only get items that are in the recent_sales_summary.
        JOIN recent_sales_summary sales 
            ON i.product_id = sales.product_id AND i.warehouse_id = sales.warehouse_id
        -- LEFT JOIN for supplier, as it may be null
        LEFT JOIN suppliers s ON p.default_supplier_id = s.id
        WHERE
            w.company_id = :company_id
            -- The core low-stock logic
            AND i.quantity <= pt.low_stock_threshold
        ORDER BY
            product_name, warehouse_name;
    """)

    try:
        # Execute the query
        results = db.session.execute(query, {
            "company_id": company_id,
            "cutoff_date": cutoff_date
        }).fetchall()
        
        alerts = []
        for row in results:
            # Map the row proxy to a dict
            row_dict = dict(row._mapping)
            
            # Calculate days_until_stockout in application code
            days_out = calculate_days_until_stockout(
                row_dict['current_stock'],
                row_dict['avg_daily_sales']
            )

            # Format supplier as a nested object
            supplier_info = None
            if row_dict['supplier_id']:
                supplier_info = {
                    "id": row_dict['supplier_id'],
                    "name": row_dict['supplier_name'],
                    "contact_email": row_dict['supplier_email']
                }

            alerts.append({
                "product_id": row_dict['product_id'],
                "product_name": row_dict['product_name'],
                "sku": row_dict['sku'],
                "warehouse_id": row_dict['warehouse_id'],
                "warehouse_name": row_dict['warehouse_name'],
                "current_stock": row_dict['current_stock'],
                "threshold": row_dict['threshold'],
                "days_until_stockout": days_out,
                "supplier": supplier_info
            })

        return jsonify({
            "alerts": alerts,
            "total_alerts": len(alerts)
        }), 200

    except Exception as e:
        return jsonify({"error": "An error occurred while generating alerts", "message": str(e)}), 500

```

### Approach

My approach uses a single, efficient SQL query with a Common Table Expression (CTE):

1.  **CTE:** The `recent_sales_summary` CTE first identifies all (product, warehouse) pairs with sales in the last 30 days and calculates their average daily sales.
2.  **Main Query:** The main query joins `inventory`, `products`, `warehouses`, and `product_types`.
3.  **Filtering:** It then performs an **`INNER JOIN`** against the CTE. This single join elegantly filters the results to items that are *both* low-stock *and* have recent sales activity.
4.  **Final Steps:** A `LEFT JOIN` safely handles `null` supplier information, and the `days_until_stockout` calculation is done in Python to avoid any division-by-zero errors in the database.

### Edge Cases Handled

* **No Alerts:** If no products meet all criteria, the API correctly returns an empty `alerts` array.
* **Company Not Found:** Returns a 404 error if the `company_id` is invalid.
* **No Recent Sales:** The `INNER JOIN` ensures items low on stock but without recent sales are (correctly) excluded from the alerts.
* **Division by Zero:** The Python helper function returns `None` for `days_until_stockout` if there are no sales, preventing a crash.
* **`NULL` Supplier:** The `LEFT JOIN` ensures a `null` supplier in the database results in a `null` JSON object, not an error.
* **Performance:** This is a reporting query that could be slow on large datasets. For production, I would recommend caching its results or running it as a background job.
