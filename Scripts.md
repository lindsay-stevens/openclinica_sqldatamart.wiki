# Scripts

## openclinica_fdw

### dm_create_ft_catalog

#### Description
Create foreign tables for pg catalog tables for looking up other table defs.

Creates the following foreign tables in the openclinica_fdw schema.

- pg_attribute
- pg_class
- pg_namespace
- pg_indexes

These objects are used for looking up the definition of the OpenClinica objects
in the foreign database. These pg catalog table definitions rarely change, so it
is a reasonably reliable way to get the object definitions without needing to
specify the OpenClinica object definitions in a similarly verbose way.

#### Parameters
None

#### Returns
Void

# dm_create_ft_openclinica

#### Description
Create foreign tables for OpenClinica objects for retrieving data.

Creates a foreign table for each table or view in the specified OpenClinica 
schema.

For each object in pg_class, inspect pg_attribute to get the column names and 
column types and aggregate into a string. Combine this with the object name into
a *CREATE FOREIGN TABLE* statement.

#### Parameters
- foreign_openclinica_schema_name
  - description: name of foreign schema to use when creating foreign tables.
  - type: string
  - default: public

#### Returns
Void