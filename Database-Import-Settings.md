# Database Import Settings

DatabaseImportSettings represents the settings for Import feature.

|Name|Description|Default Value|
|----|-----------|-------------|
|Name|Name for import settings||
|**ConnectionString**|Connection string for SQL Server instance||
|**ImportCommandText**|SQL query to get objects (Tables, views, scalar functions, table functions and stored procedures) from database|Check down|
|**ImportTables**|Flag to import tables from database|True|
|**ImportViews**|Flag to import views from database|True|
|**ImportScalarFunctions**|Flag to import scalar functions from database|False|
|**ImportTableFunctions**|Flag to import table functions from database|False|
|**ImportStoredProcedures**|Flag to import stored procedures from database|False|
|**Exclusions**|Sets the exclusions for objects for Import feature||
|**ExclusionTypes**|Sets the exclusions for data types for Import feature||
|**ExtendedProperties**|Sets the extended properties for Import feature||

Query for *ImportCommandText*:

```sql
select
	[schemas].[name] as [schema_name],
	[objects].[name] as [object_name],
	[type_desc] as [object_type]
from
	[sys].[objects] objects
	inner join [sys].[schemas] schemas on [objects].[schema_id] = [schemas].[schema_id]
where
	[type] in ('FN', 'IF', 'TF', 'U', 'V', 'T', 'P')
order by
	[object_type],
	[schema_name],
	[object_name]
```
