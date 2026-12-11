CQRS: Separate Read and Write Responsibilities

1. Proposed Solution

Instead of forcing the same model to handle both operations, we can separate their responsibilities.

This pattern is called:

CQRS = Command Query Responsibility Segregation

Basic idea:

Command side handles write operations.

Query side handles read operations.

2. Basic Architecture

                  USER
                    |
               Application
                    |
             ----------------
             |              |
          COMMAND          QUERY
             |              |
        Write Model      Read Model
             |              |
          Write DB        Read DB

Command Side

Responsible for changing data.

Examples:

Create product.

Update product.

Delete product.

Place order.

Update payment status.

Query Side

Responsible for retrieving information.

Examples:

Search products.

View product details.

Check order history.

Read reviews.

3. Why Separate the Models?

Because reading and writing can have different requirements.

For example:

Write model:

Validate commands.

Maintain business rules.

Insert and update records.

Maintain correct transactional data.

Read model:

Retrieve data quickly.

Support search and filtering.

Return precomputed information.

Avoid unnecessary joins or repeated calculations.

We can design each model according to its responsibility.

Next problem: How do we keep the Write DB and Read DB synchronized?