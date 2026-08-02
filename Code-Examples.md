Here are some code examples which should help you get off to a quick start using this Python library. This library was designed to reduce the technical barrier to entry for complex tasks and give such power to any user - technical or not. As you can see, a great deal can be achieved through simply entering in a few parameters to the function of your choice. No real coding is necessary to gain value using this approach.

# Install Semantic Link Labs in your notebook
```python
%pip install semantic-link-labs
```

# Semantic Modeling
### [Model Best Practice Analyzer](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.html#sempy_labs.run_model_bpa)
```python
import sempy_labs as labs

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides

labs.run_model_bpa(dataset=dataset, workspace=workspace)
labs.run_model_bpa(dataset=dataset, workspace=workspace, extended=True) # Setting extended=True will fetch Vertipaq Analyzer statistics and use them to run advanced BPA rules against your model
labs.run_model_bpa(dataset=dataset, workspace=workspace, export=True) # Setting export=True will export the results to a delta table in the lakehouse attached to the notebook
labs.run_model_bpa(dataset=dataset, workspace=workspace, language="French") # Setting the 'language' parameter will dynamically translate the rules, categories and descriptions to the specified language.
```

### [Vertipaq Analyzer](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.html#sempy_labs.vertipaq_analyzer)
```python
import sempy_labs as labs

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides

x = labs.vertipaq_analyzer(dataset=dataset, workspace=workspace)
x = labs.vertipaq_analyzer(dataset=dataset, workspace=workspace, export='table') # Setting export='table' will export the results to delta tables in the lakehouse attached to the notebook
x = labs.vertipaq_analyzer(dataset=dataset, workspace=workspace, export='zip') # Setting export='zip' will export the results to a .zip file in the lakehouse attached to the notebook.

# Note that this function returns a dictionary of dataframes which is captured above as the parameter 'x'. You can view this as such:
for name, df in x.items():
    print(name)
    display(df)
```

### [Create a .vpax file](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.html#sempy_labs.create_vpax)
```python
import sempy_labs as labs

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides
lakehouse = None # Enter the name or ID of the lakehouse in which the .vpax file will be saved
lakehouse_workspace = None # Enter the name or ID of the workspace in which the lakehouse resides.

labs.create_vpax(
    dataset=dataset,
    workspace=workspace,
    read_stats_from_data=True,
    lakehouse=lakehouse,
    lakehouse_workspace=lakehouse_workspace,
    overwrite=True,
    direct_lake_stats_mode='Resident'
)
```

### [Lineage View](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.semantic_model.html#sempy_labs.semantic_model.lineage_view)
Use an interactive UI to identify downstream reports and analyze them for broken dependent elements (i.e. visuals, filters etc.). Rebind reports to a new semantic model.
```python
import sempy_labs.semantic_model

sempy_labs.semantic_model.lineage_view()
```

### [Migrate to Direct Lake](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.semantic_model.html#sempy_labs.semantic_model.migrate_to_direct_lake)
Use an interactive UI to migrate an import/DirectQuery semantic model to Direct Lake mode.
```python
import sempy_labs.semantic_model

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides

sempy_labs.semantic_model.migrate_to_direct_lake(dataset=dataset, workspace=workspace)
```

### [Perspective Editor](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.semantic_model.html#sempy_labs.semantic_model.perspective_editor)
Use an interactive UI to modify/delete or add a perspective to a semantic model.
```python
import sempy_labs.semantic_model

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides

sempy_labs.semantic_model.perspective_editor(dataset=dataset, workspace=workspace)
```

### [Find Unused Objects](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.semantic_model.html#sempy_labs.semantic_model.find_unused_objects)
Use an interactive UI to identify used and unused objects of a semantic model - either based on Workspace Monitoring or Downstream Reports.
```python
import sempy_labs.semantic_model

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides

# Example 1: Interactive UI
sempy_labs.semantic_model.find_unused_objects(dataset=dataset, workspace=workspace)

# Example 2: Show data in a pandas dataframe
sempy_labs.semantic_model.find_unused_objects(dataset=dataset, workspace=workspace, visualize=False)
```

### [Format DAX Expressions](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.tom.html#sempy_labs.tom.TOMWrapper.format_dax)
```python
from sempy_labs.tom import connect_semantic_model

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides

# Example 1: This will format all DAX expressions in the semantic model (measures, calculated tables, calculated columns, calculation items, row level security)
with connect_semantic_model(dataset=dataset, workspace=workspace, readonly=False) as tom:
    tom.format_dax()

# Example 2: This will format all the measures in the semantic model
with connect_semantic_model(dataset=dataset, workspace=workspace, readonly=False) as tom:
   for m in tom.all_measures():
        tom.format_dax(object=m)

# Example 3: This will format a single measure in the semantic model
with connect_semantic_model(dataset=dataset, workspace=workspace, readonly=False) as tom:
    m = tom.model.Tables['Sales'].Measures['Sales Amount']
    tom.format_dax(object=m)

# Example 4: This will format all calculated tables in the semantic model
with connect_semantic_model(dataset=dataset, workspace=workspace, readonly=False) as tom:
    for t in tom.all_calculated_tables():
        tom.format_dax(object=t)

# Example 5: This will format all calculated columns in the semantic model
with connect_semantic_model(dataset=dataset, workspace=workspace, readonly=False) as tom:
    for c in tom.all_calculated_columns():
        tom.format_dax(object=c)

# Example 6: This will format all calculation items in the semantic model
with connect_semantic_model(dataset=dataset, workspace=workspace, readonly=False) as tom:
    for ci in tom.all_calculation_items():
        tom.format_dax(object=ci)

# Example 7: This will format all row level security expressions in the semantic model
with connect_semantic_model(dataset=dataset, workspace=workspace, readonly=False) as tom:
    for tp in tom.all_rls():
        tom.format_dax(object=tp)
```

### [DAXLib.org Integration](https://semantic-link-labs.readthedocs.io/en/latest/sempy_labs.daxlib.html)
```python
from sempy_labs import daxlib

dataset = '' # Enter the name or ID of your semantic model)
workspace = None # Enter the name or ID of the workspace in which the semantic model resides
package_name = 'daxlib.formatstring' # Enter the package name

# Example 1 (extract the TMDL of a DAXLib package)
tmdl = daxlib.get_package_tmdl(package_name=package_name, version=None)

# Example 2 (extracts a list of the functions and their expressions)
daxlib.get_package_functions(package_name=package_name, version=None)

# Example 3 (adds a package to a semantic model)
daxlib.add_package_to_semantic_model(dataset=dataset, package_name=package_name, version=None, workspace=workspace)

# Example 4 (updates the package in the semantic model (None defaults to the latest version))
daxlib.update_package_in_semantic_model(dataset=dataset, package_name=package_name, version=None, workspace=workspace)

# Example 5 (removes a package from the semantic model)
daxlib.remove_package_from_semantic_model(dataset=dataset, package_name=package_name, workspace=workspace)
```

### [Translate a semantic model](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.html#sempy_labs.translate_semantic_model)
```python
import sempy_labs as labs

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides
languages = ['French', 'German', 'Chinese']

labs.translate_semantic_model(dataset=dataset, workspace=workspace, languages=languages)
```

### [Refresh a semantic model](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.html#sempy_labs.refresh_semantic_model)
```python
# Note that this function defaults to a refresh type of 'full'. You can change this using the 'refresh_type' parameter.
import sempy_labs as labs

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides

labs.refresh_semantic_model(dataset=dataset, workspace=workspace) # Refresh the entire semantic model
labs.refresh_semantic_model(dataset=dataset, workspace=workspace, tables = ['Sales', 'Geography']) # Refresh just specific tables
labs.refresh_semantic_model(dataset=dataset, workspace=workspace, tables = ['Geography', 'Calendar'], partitions = ["'Sales'[SalesFY2025]", "'Sales'[SalesFY2025]") # Refresh specific tables and specific partitions
df = labs.refresh_semantic_model(dataset=dataset, workspace=workspace, visualize=True) # See a visual representation of your refresh in real time.
```

### [Backup a semantic model](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.html#sempy_labs.backup_semantic_model)
```python
import sempy_labs as labs

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides
backup_name = '' # Enter the name or path of the backup file

# Optional
key_vault_uri= '' # Enter the Key Vault URI which contains the secret for the password for the backup
key_vault_password='' # Enter the secret name which contains the password for the backup
backup_password = notebookutils.credentials.getSecret(key_vault_uri,key_vault_password)

# Example 1: No password
labs.backup_semantic_model(
    dataset=dataset,
    file_path=f'{backup_name}.abf',
    allow_overwrite=True, # If True, overwrites backup files of the same name. If False, the file you are saving cannot have the same name as a file that already exists in the same location.
    apply_compression=True, # If True, compresses the backup file. Compressed backup files save disk space, but require slightly higher CPU utilization.
    workspace=workspace,
)

# Example 2: With password
labs.backup_semantic_model(
    dataset=dataset,
    file_path=f'{backup_name}.abf',
    password=backup_password,
    allow_overwrite=True, # If True, overwrites backup files of the same name. If False, the file you are saving cannot have the same name as a file that already exists in the same location.
    apply_compression=True, # If True, compresses the backup file. Compressed backup files save disk space, but require slightly higher CPU utilization.
    workspace=workspace,
)
```

### [Restore a semantic model](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.html#sempy_labs.restore_semantic_model)
```python
import sempy_labs as labs

dataset_name = '' # Enter the name of the semantic model to be restored
workspace = None # Enter the name or ID of the workspace in which the semantic model will be restored
backup_name = '' # Enter the name or path of the backup file

# Optional
key_vault_uri= '' # Enter the Key Vault URI which contains the secret for the password for the backup
key_vault_password='' # Enter the secret name which contains the password for the backup
backup_password = notebookutils.credentials.getSecret(key_vault_uri,key_vault_password)

# Example 1: No password
labs.restore_semantic_model(
    dataset=dataset_name,
    file_path=f"{backup_name}.abf",
    allow_overwrite=True, # If True, overwrites backup files of the same name. If False, the file you are saving cannot have the same name as a file that already exists in the same location.
    ignore_incompatibilities=True, # If True, ignores incompatibilities between Azure Analysis Services and Power BI Premium.
    workspace=workspace,
    force_restore=True, # If True, restores the semantic model with the existing semantic model unloaded and offline.
)

# Example 2: With password
labs.restore_semantic_model(
    dataset=dataset_name,
    file_path=f"{backup_name}.abf",
    password=backup_password,
    allow_overwrite=True, # If True, overwrites backup files of the same name. If False, the file you are saving cannot have the same name as a file that already exists in the same location.
    ignore_incompatibilities=True, # If True, ignores incompatibilities between Azure Analysis Services and Power BI Premium.
    workspace=workspace,
    force_restore=True, # If True, restores the semantic model with the existing semantic model unloaded and offline.
)
```

### [Deploy a semantic model to a different location](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.html#sempy_labs.deploy_semantic_model)
```python
import sempy_labs as labs

source_dataset = # Enter the name of the source semantic model
source_workspace = None # Enter the name or ID of the workspace in which the source semantic model resides
target_dataset = # Enter the name of the target semantic model
target_workspace = None # Enter the name or ID of the workspace in which the target semantic model will reside
refresh_target_dataset = False # If set to True, refreshes the deployed semantic model
overwrite = False # If set to True, overwrites the existing target semantic model if it already exists

# Example 1 (standard)
labs.deploy_semantic_model(source_dataset=source_dataset, source_workspace=source_workspace, target_dataset=target_dataset, target_workspace=target_workspace, refresh_target_dataset=refresh_target_dataset, overwrite=overwrite)

# Example 2 (advanced)
perspective = None # To deploy a 'partial' model akin to the [master model](https://www.elegantbi.com/post/mastermodel) technique, enter the name of a perspective in your model. Only the objects within the perspective will be deployed to the target destination (including object dependencies).

labs.deploy_semantic_model(source_dataset=source_dataset, source_workspace=source_workspace, target_dataset=target_dataset, target_workspace=target_workspace, refresh_target_dataset=refresh_target_dataset, overwrite=overwrite, perspective=perspective)
```

### [Get the size of a semantic model](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.html#sempy_labs.get_semantic_model_size)
```python
import sempy_labs as labs
import sempy.fabric as fabric

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides

# Example 1: For a single semantic model
model_size = labs.get_semantic_model_size(dataset=dataset, workspace=workspace)
print(model_size)

# Example 2: For all semantic models within a workspace
model_sizes = {}
dfD = fabric.list_datasets(workspace=workspace, mode="rest")

for _, r in dfD.iterrows():
   d_name = r["Dataset Name"]
   d_id = r["Dataset Id"]
   if not labs.is_default_semantic_model(dataset=d_id, workspace=workspace):
       model_size = labs.get_semantic_model_size(dataset=d_id, workspace=workspace)
       model_sizes[d_name] = model_size
   
print(model_sizes)
```


### [Auto-generate measure descriptions](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.tom.html#sempy_labs.tom.TOMWrapper.generate_measure_descriptions)
```python
from sempy_labs.tom import connect_semantic_model

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides
readonly = True # Set this to False to overwrite existing descriptions

with connect_semantic_model(dataset=dataset, workspace=workspace, readonly=readonly) as tom:
    x = tom.generate_measure_descriptions()

x
```

### [Show the columns used by a DAX query (or queries)](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.html#sempy_labs.get_dax_query_dependencies)
```python
import sempy_labs as labs

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides
dax_string = """ EVALUATE SUMMARIZECOLUMNS('Product'[Color], "Sales", [Sales Amount]) """
dax_string2 = """ EVALUATE SUMMARIZECOLUMNS('Date'[Fiscal Month], "Discounts", [Discount Amount]) """

# Example 1: single DAX query, do not show vertipaq stats
labs.get_dax_query_dependencies(dataset=dataset, workspace=workspace, dax_string=dax_string, show_vertipaq_stats=False)

# Example 2: single DAX query, show vertipaq stats
labs.get_dax_query_dependencies(dataset=dataset, workspace=workspace, dax_string=dax_string, show_vertipaq_stats=True)

# Example 3: multiple DAX queries, show vertipaq stats
labs.get_dax_query_dependencies(dataset=dataset, workspace=workspace, dax_string=[dax_string, dax_string2], show_vertipaq_stats=True)
```

### [List the synonyms in the linguistic metadata](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.html#sempy_labs.list_synonyms)
```python
import sempy_labs as labs

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides

labs.list_synonyms(dataset=dataset, workspace=workspace)
```

### [Identify if a semantic model is a default semantic model](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.html#sempy_labs.is_default_semantic_model)
```python
import sempy_labs as labs

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides

labs.is_default_semantic_model(dataset=dataset, workspace=workspace)
```

## [Tabular Object Model](https://learn.microsoft.com/analysis-services/tom/introduction-to-the-tabular-object-model-tom-in-analysis-services-amo?view=asallproducts-allversions) ([TOM](https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.tabular.model?view=analysisservices-dotnet))

### [Connecting to the Tabular Object Model (TOM)](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.tom.html#sempy_labs.tom.connect_semantic_model)
```python
from sempy_labs.tom import connect_semantic_model

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides

with connect_semantic_model(dataset=dataset, workspace=workspace, readonly=True) as tom:
    for t in tom.model.Tables:
        for c in t.Columns:
            print(f"'{t.Name}'[{c.Name}]") # Print the names of all tables/columns in the model
```

### Set and read Vertipaq annotations
```python
from sempy_labs.tom import connect_semantic_model

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides

# Option 1: Note that this will make XMLA Read/Write changes to the model (saving annotations)
with connect_semantic_model(dataset=dataset, workspace=workspace, readonly=False) as tom:
    tom.set_vertipaq_annotations()

with connect_semantic_model(dataset=dataset, workspace=workspace, readonly=True) as tom:
    for t in tom.model.Tables:
        print(f"{t.Name} : {tom.total_size(object=t)}") # Shows the total size (in bytes) of each table in your semantic model

# Option 2: Note that this will **NOT** make XMLA Read/Write changes to the model (saving annotations)
with connect_semantic_model(dataset=dataset, workspace=workspace, readonly=True) as tom:
    tom.set_vertipaq_annotations()
    for t in tom.model.Tables:
        print(f"{t.Name} : {tom.total_size(object=t)}") # Shows the total size (in bytes) of each table in your semantic model
```

### [Show incremental refresh policy](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.tom.html#sempy_labs.tom.TOMWrapper.show_incremental_refresh_policy)
```python
from sempy_labs.tom import connect_semantic_model

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides
table_name = '' # Enter the name of the table with an incremental refresh policy

with connect_semantic_model(dataset=dataset, workspace=workspace, readonly=True) as tom:
    tom.show_incremental_refresh_policy(table_name=table_name)
```

### [Set translations](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.tom.html#sempy_labs.tom.TOMWrapper.set_translation)
```python
from sempy_labs.tom import connect_semantic_model

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides

with connect_semantic_model(dataset=dataset, workspace=workspace, readonly=False) as tom:

    # Example 1: For a table
    t = tom.model.Tables['Sales']
    tom.set_translation(object=t, language='fr-FR', property="Name", value='Ventes')
    #tom.set_translation(object=t, language='fr-FR', property="Description", value='C'est le tableau des ventes')
   
    # Example 2: For a measure
    m = tom.model.Tables['Sales'].Measures['Sales Amount']
    tom.set_translation(object=m, language='fr-FR', property="Name", value='Montant des ventes')
    #tom.set_translation(object=m, language='fr-FR', property="Description", value='La somme des ventes')
    #tom.set_translation(object=m, language='fr-FR', property="Display Folder", value='...')

    # Example 3: For a column
    c = tom.model.Tables['Sales'].Columns['SalesAmount']
    tom.set_translation(object=c, language='fr-FR', property="Name", value='Montant des ventes')
    #tom.set_translation(object=c, language='fr-FR', property="Description", value='...')
    #tom.set_translation(object=c, language='fr-FR', property="Display Folder", value='...')
```

### [Create a Field Parameter](https://learn.microsoft.com/power-bi/create-reports/power-bi-field-parameters)
```python
from sempy_labs.tom import connect_semantic_model

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides
table_name = '' # Enter the name of the Field Parameter to be created

# Example 1
with connect_semantic_model(dataset=dataset, readonly=False, workspace=workspace) as tom:
    tom.add_field_parameter(table_name=table_name, objects=["'Product'[Color]", "[Sales Amount]", "'Geography'[Country]")

# Example 2 (with simulated hierarchies)
with connect_semantic_model(dataset=dataset, readonly=False, workspace=workspace) as tom:
    tom.add_field_parameter(table_name=table_name, objects=["'Product'[Category]", "'Product'[SubCategory]", "'Geography'[Continent]", "'Geography'[Country]", hierarchy_names=["Product Hierarchy", "Product Hierarchy", "Geography Hierarchy", "Geography Hierarchy"])
```

### Set the IsAvailableInMdx property
```python
from sempy_labs.tom import connect_semantic_model

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides

with connect_semantic_model(dataset=dataset, workspace=workspace, readonly=False) as tom:
    
    # Example 1: For a specific column
    tom.model.Tables['TableName'].Columns['ColumnName'].IsAvailableInMDX = False

    # Example 2: For all relevant columns (according to the [Model BPA rule](https://github.com/microsoft/semantic-link-labs/blob/b1626d1dc0d041f3b19d1a1c9b38c0039f718382/src/sempy_labs/_model_bpa_rules.py#L110))
    if not tom.is_direct_lake():
        for c in tom.all_columns():
            if c.IsAvailableInMDX and (c.IsHidden or c.Parent.IsHidden) and c.SortByColumn is None and not any(tom.used_in_sort_by(column=c)) and not any(tom.used_in_hierarchies(column=c)):
                c.IsAvailableInMDX = False
```

### Set an expression (a.k.a. parameter)
```python
from sempy_labs.tom import connect_semantic_model

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides
parameter_name = '' # Enter the parameter name
m_expression = '' # Enter the m expression here

with connect_semantic_model(dataset=dataset, workspace=workspace, readonly=False) as tom:
    tom.model.Expressions[parameter_name].Expression = m_expression
```

### [Set roles, members and row level security (RLS)](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.tom.html#sempy_labs.tom.TOMWrapper.set_rls)
```python
from sempy_labs.tom import connect_semantic_model

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides
role_name = '' # Enter the name of the role to add to the model

with connect_semantic_model(dataset=dataset, workspace=workspace, readonly=False) as tom:

    # Add a role
    tom.add_role(role_name=role_name, model_permission='Reader')

    # Add members to a role (users)
    tom.add_role_member(role_name=role_name, member=['abc@mail.com', 'def@mail.com', 'ghi@mail.com'], role_member_type='User')

    # Add members to a role (groups)
    tom.add_role_member(role_name=role_name, member=['mygroup@mail.com'], role_member_type='Group')

    # Add row level security to a role
    tom.set_rls(role_name=role_name, table_name='Product', filter_expression="'Product'[Class]='M'")
    tom.set_rls(role_name=role_name, table_name='Geography', filter_expression="'Geography'[Country]='United States'")
```

### [Set object level security (OLS)](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.tom.html#sempy_labs.tom.TOMWrapper.set_ols)
```python
from sempy_labs.tom import connect_semantic_model

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides
role_name = '' # Enter the name of the role to add to the model
table_name = '' # Enter the name of the table to secure
column_name = '' # Enter the name of the column to secure. If set to None, will secure the table
permission = "None" # Enter the permission level ("Default", "None", "Read")

with connect_semantic_model(dataset=dataset, workspace=workspace, readonly=False) as tom:

    # Example 1: Set OLS on a table
    tom.set_ols(role_name=role_name, table_name=table_name, column_name=None, permission=permission)
 
    # Example 2: Set OLS on a column
    tom.set_ols(role_name=role_name, table_name=table_name, column_name=column_name, permission=permission)
```

### [Set a synonym](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.tom.html#sempy_labs.tom.TOMWrapper.set_synonym)
```python
from sempy_labs.tom import connect_semantic_model

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides
culture = 'en-US' # Enter the name of the culture
synonym_name = '' # Enter the name of the synonym

with connect_semantic_model(dataset=dataset, workspace=workspace, readonly=False) as tom:
    # Example 1: Table
    tom.set_synonym(culture=culture, synonym_name=synonym_name, object=tom.model.Tables['Sales'])

    # Example 2: Measure
    tom.set_synonym(culture=culture, synonym_name=synonym_name, object=tom.model.Tables['Sales'].Measures['Sales Amount'])

    # Example 3: Column
    tom.set_synonym(culture=culture, synonym_name=synonym_name, object=tom.model.Tables['Geography'].Columns['Country'])
```

### [Create/update a user-defined function](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.tom.html#sempy_labs.tom.TOMWrapper.set_user_defined_function)
```python
import sempy_labs as labs
from sempy_labs.tom import connect_semantic_model

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides
name = 'AddTax' # Name of the user-defined function
expression = "(amount : NUMERIC) => amount * 1.1" # Expression logic of the user-defined function

with connect_semantic_model(dataset=dataset, readonly=False, workspace=workspace) as tom:
    tom.set_user_defined_function(name=name, expression=expression)

# List user-defined functions
df = labs.list_user_defined_functions(dataset=dataset, workspace=workspace)
display(df)
```

## Direct Lake
### [Update the connection of a Direct Lake semantic model](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.directlake.html#sempy_labs.directlake.update_direct_lake_model_connection)
```python
from sempy_labs import directlake

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides
source = 'MyLakehouse' # The name or ID of the lakehouse/warehouse
source_type = "Lakehouse" # Can either be 'Lakehouse' or 'Warehouse'
source_workspace = 'MyLakehouseWorkspace' # Enter the name or ID of the workspace in which the lakehouse/warehouse exists
use_sql_endpoint = False

# Example 1: Update entire model
directlake.update_direct_lake_model_connection(dataset=dataset, workspace=workspace, source=source, source_type=source_type, source_workspace=source_workspace, use_sql_endpoint=use_sql_endpoint)

# Example 2: Update specific tables
tables = ['Sales', 'Geography'] # Enter the tables to be remapped to the specified source lakehouse/warehouse
directlake.update_direct_lake_model_connection(dataset=dataset, workspace=workspace, source=source, source_type=source_type, source_workspace=source_workspace, tables=tables, use_sql_endpoint=use_sql_endpoint)
```

### [Update a table/partition to point to a different lakehouse table](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.directlake.html#sempy_labs.directlake.update_direct_lake_partition_entity)
```python
from sempy_labs import directlake

dataset = '' # Enter the name or ID of your semantic model
table_name = '' # The name of the table in the semantic model
entity_name = '' # The name of the delta table in the lakehouse
workspace = None # Enter the name or ID of the workspace in which the semantic model resides
schema = None # The schema of the table in the semantic model (optional)

directlake.update_direct_lake_partition_entity(dataset=dataset, table_name=table_name, entity_name=entity_name, schema=schema, workspace=workspace)
```

```python
from sempy_labs import directlake

dataset = '' # Enter the name or ID of your semantic model
table_name = ['Sales', 'Geography'] # A list of table names in the semantic model
entity_name = ['Fact_Sales', 'Dim_Geography'] # A list of delta table names the source (i.e lakehouse/warehouse)
workspace = None # Enter the name or ID of the workspace in which the semantic model resides
schema = None # The schema of the table in the semantic model (optional)

directlake.update_direct_lake_partition_entity(dataset=dataset, table_name=table_name, entity_name=entity_name, schema=schema, workspace=workspace)
```

### [Convert a Direct Lake model to import mode](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.migration.html#sempy_labs.migration.migrate_direct_lake_to_import)
```python
from sempy_labs import migration

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides

migration.migrate_direct_lake_to_import(dataset=dataset, workspace=workspace)
```

### [Convert a table in Direct Lake mode to import mode](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.tom.html#sempy_labs.tom.TOMWrapper.convert_direct_lake_to_import)
```python
from sempy_labs.tom import connect_semantic_model

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides
table_name = 'Sales' # Enter the name of the table to convert from Direct Lake mode to import
entity_name = 'FACT_Sales' # Enter the name of the source table (from the Fabric lakehouse)
schema = None # Enter the name of the schema used for the source table (if using a schema-enabled lakehouse)
source = 'MyLakehouse' # Enter the name or ID of the source (lakehouse)
source_type = 'Lakehouse'
source_workspace = 'Workspace1' # Enter the name or ID of the workspace in which the source exists

with connect_semantic_model(dataset=dataset, workspace=workspace, readonly=False) as tom:
   tom.convert_direct_lake_to_import(table_name=table_name, entity_name=entity_name, schema=schema, source=source, source_type=source_type, source_workspace=source_workspace)
```

### [Warm cache the cache of a Direct Lake semantic model](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.directlake.html#sempy_labs.directlake.warm_direct_lake_cache_isresident)
```python
from sempy_labs import directlake

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides

# Method 1: Reframes the semantic model and puts the same columns back into memory which resided in memory before the reframe
directlake.warm_direct_lake_cache_isresident(dataset=dataset, workspace=workspace)

# Method 2: Puts the columns listed in the perspective into memory in the semantic model
perspective = '' # Enter the name of the perspective in the semantic model which contains the columns you would like to add into memory
add_dependencies = True

directlake.warm_direct_lake_cache_perspective(dataset=dataset, workspace=workspace, perspective=perspective, add_dependencies=add_dependencies)
```

### [Set autosync](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.directlake.html#sempy_labs.directlake.set_autosync)
```python
from sempy_labs import directlake

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides
enable = True # Set to True if you want to enable autosync. Set to False if you want to disable autosync

directlake.set_autosync(dataset=dataset, workspace=workspace, enable=enable)
```

# Admin

### [Scan workspaces using the Scanner API](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.admin.html#sempy_labs.admin.scan_workspaces)
```python
from sempy_labs import admin

data_source_details = False
dataset_schema = False
dataset_expressions = False
lineage = False
artifact_users = False

# Example 1 (current workspace)
x = admin.scan_workspaces(workspace=None, data_source_details=data_source_details, dataset_schema=dataset_schema, dataset_expressions=dataset_expressions, lineage=lineage, artifact_users=artifact_users) # Scans the current workspace
x

# Example 2 (one specified workspace)
df = admin.scan_workspaces(workspace="Workspace1", data_source_details=data_source_details, dataset_schema=dataset_schema, dataset_expressions=dataset_expressions, lineage=lineage, artifact_users=artifact_users) # Scans workspace "Workspace1"
display(df)

# Example 3 (list of workspaces)
df = admin.scan_workspaces(workspace=["Workspace1", "Workspace2"], data_source_details=data_source_details, dataset_schema=dataset_schema, dataset_expressions=dataset_expressions, lineage=lineage, artifact_users=artifact_users) # Scans workspace "Workspace1" and "Workspace2"
display(df)
```

### [Show activity events](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.admin.html#sempy_labs.admin.list_activity_events)
```python
from sempy_labs import admin

start_time = "2025-02-15T07:55:00"
end_time = "2025-02-15T08:55:00"
activity_filter = "viewreport"
admin.list_activity_events(start_time=start_time, end_time=end_time, activity_filter=activity_filter)
```

### [Show tenant settings](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.admin.html#sempy_labs.admin.list_tenant_settings)
```python
from sempy_labs import admin

df = admin.list_tenant_settings()
display(df)
```

### [Check if Fabric item recovery is enabled](https://learn.microsoft.com/fabric/admin/item-recovery)
```python
import sempy_labs.admin

df = sempy_labs.admin.list_tenant_settings()
bool(df[df['Title'] == 'Fabric item recovery']['Enabled'].iloc[0])
```

### [Show connections](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.html#sempy_labs.list_connections)
```python
import sempy_labs as labs

df = labs.list_connections()
display(df)
```

# Lakehouses
### [Show tables within a lakehouse](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.lakehouse.html#sempy_labs.lakehouse.get_lakehouse_tables)
```python
import sempy_labs as labs
import sempy_labs.lakehouse as lake

lakehouse = None # Enter the name or ID of the lakehouse
workspace = None # Enter the name or ID of the workspace in which the lakehouse exists

# Example 1
df = lake.get_lakehouse_tables(lakehouse=lakehouse, workspace=workspace)

# Example 2
df = lake.get_lakehouse_tables(lakehouse=lakehouse, workspace=workspace, extended=True) # Setting extended=True will show additional stats about tables as well as whether they are at risk of falling back to DirectQuery if used in Direct Lake mode

display(df)
```

### [Show columns within all tables within a lakehouse](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.lakehouse.html#sempy_labs.lakehouse.get_lakehouse_columns)
```python
import sempy_labs.lakehouse as lake

lakehouse = None # Enter the name or ID of the lakehouse
workspace = None # Enter the name or ID of the workspace in which the lakehouse exists

df = lake.get_lakehouse_columns(lakehouse=lakehouse, workspace=workspace)
df
```

### [Show shortcuts](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.html#sempy_labs.list_shortcuts)
```python
import sempy_labs.lakehouse as lake

lakehouse = None # Enter the name or ID of the lakehouse
workspace = None # Enter the name or ID of the workspace in which the lakehouse exists

df = lake.list_shortcuts(lakehouse=lakehouse, workspace=workspace)
df
```

### [Create a OneLake shortcut](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.lakehouse.html#sempy_labs.lakehouse.create_shortcut_onelake)
```python
import sempy_labs.lakehouse as lake

table_name = 'MyTable' # Enter the name of the table on which the shortcut will be based
source_lakehouse = 'MyLakehouse1' # Enter the name of the lakehouse in which the table exists
source_workspace = 'MyLakehouse1Workspace' # Enter the name of the workspace in which the source lakehouse exists
destination_lakehouse = 'MyLakehouse2' # Enter the name of the lakehouse in which the shortcut will be created
destination_workspace = 'MyLakehouse2Workspace' # Enter the name of the workspace in which the destination lakehouse exists
shortcut_name = None # Enter the name of the shortcut which will be created. By default it is named after the table_name

lake.create_shortcut_onelake(table_name=table_name, source_lakehouse=source_lakehouse, source_workspace=source_workspace, destination_lakehouse=destination_lakehouse, destination_workspace=destination_workspace, shortcut_name=shortcut_name)
```

### [Recover a lakehouse object](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.lakehouse.html#sempy_labs.lakehouse.recover_lakehouse_object)
```python
import sempy_labs.lakehouse as lake

lakehouse = None # Enter the name or ID of the lakehouse
workspace = None # Enter the name or ID of the workspace in which the lakehouse exists

# Example 1: Recover a delta table
lake.recover_lakehouse_object(file_path='Tables/FactSales', lakehouse=lakehouse, workspace=workspace)

# Example 2: Recover a delta table (with schema)
lake.recover_lakehouse_object(file_path='Tables/sales/FactSales', lakehouse=lakehouse, workspace=workspace)

# Example 3: Recover a file
lake.recover_lakehouse_object(file_path='Files/Themes/ReportTheme.json', lakehouse=lakehouse, workspace=workspace)

# Example 4: Recover a folder
lake.recover_lakehouse_object(file_path='Files/Themes', lakehouse=lakehouse, workspace=workspace)
```

### [Optimize lakehouse table(s)](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.lakehouse.html#sempy_labs.lakehouse.optimize_lakehouse_tables)
```python
import sempy_labs.lakehouse as lake

lakehouse = None # Enter the name or ID of the lakehouse
workspace = None # Enter the name or ID of the workspace in which the lakehouse exists

# Example 1: Optimize a single table
lake.optimize_lakehouse_tables(tables='MyTable', lakehouse=lakehouse, workspace=workspace)

# Example 2: Optimize several tables
lake.optimize_lakehouse_tables(tables=['MyTable', 'MySecondTable'], lakehouse=lakehouse, workspace=workspace)

# Example 3: Optimize all delta tables within the lakehouse
lake.optimize_lakehouse_tables(tables=None, lakehouse=lakehouse, workspace=workspace)
```

### [Vacuum lakehouse table(s)](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.lakehouse.html#sempy_labs.lakehouse.vacuum_lakehouse_tables)
```python
import sempy_labs.lakehouse as lake

lakehouse = None # Enter the name or ID of the lakehouse
workspace = None # Enter the name or ID of the workspace in which the lakehouse exists
retain_n_hours = None # The number of hours to retain historical versions of Delta table files

# Example 1: Vacuum a single table
lake.vacuum_lakehouse_tables(tables='MyTable', lakehouse=lakehouse, workspace=workspace)

# Example 2: Vacuum several tables
lake.vacuum_lakehouse_tables(tables=['MyTable', 'MySecondTable'], lakehouse=lakehouse, workspace=workspace)

# Example 3: Vacuum all delta tables within the lakehouse
lake.vacuum_lakehouse_tables(tables=None, lakehouse=lakehouse, workspace=workspace)
```

# Reports
### [Rebind a report to a different semantic model](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.report.html#sempy_labs.report.report_rebind)
```python
import sempy_labs.report as rep

report = '' # Name or ID of the report
dataset = '' # Name or ID of the semantic model to bind to the report
report_workspace = None # Name or ID of the workspace in which the report resides
dataset_workspace = None # Name or ID of the workspace in which the semantic model resides

rep.report_rebind(report=report, dataset=dataset, report_workspace=report_workspace, dataset_workspace=dataset_workspace)
```

### [Report Best Practice Analyzer](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.report.html#sempy_labs.report.run_report_bpa)
> [!NOTE]
> This function requires the report to be in the [PBIR](https://powerbi.microsoft.com/blog/power-bi-enhanced-report-format-pbir-in-power-bi-desktop-developer-mode-preview/) format.

```python
import sempy_labs.report as rep

report = '' # Name or ID of the report
workspace = None # Name or ID of the workspace in which the report resides

rep.run_report_bpa(report=report, workspace=workspace)
rep.run_report_bpa(report=report, workspace=workspace, export=True) # Exports the results to a delta table in the lakehouse attached to the notebook
```

### View report metadata
> [!NOTE]
> These functions require the report to be in the [PBIR](https://powerbi.microsoft.com/blog/power-bi-enhanced-report-format-pbir-in-power-bi-desktop-developer-mode-preview/) format.

```python
from sempy_labs.report import connect_report

report = '' # Name or ID of the report
workspace = None # Name or ID of the workspace in which the report resides

with connect_report(report=report, workspace=workspace) as rpt:

    df = rpt.list_pages()
    #df = rpt.list_visuals()
    #df = rpt.list_custom_visuals()
    #df = rpt.list_report_filters()
    #df = rpt.list_page_filters()
    #df = rpt.list_visual_filters()
    #df = rpt.list_visual_objects()
    #df = rpt.list_bookmarks()
    #df = rpt.list_report_level_measures()
    #df = rpt.list_semantic_model_objects()
    #df = rpt.list_visual_calculations()
df
```

### [Upgrade a report to PBIR format](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.report.html#sempy_labs.report.upgrade_to_pbir)
```python
import sempy_labs.report

# Example 1: Upgrade a single report
df = sempy_labs.report.upgrade_to_pbir(report='Report1', workspace=None)
display(df)

# Example 2: Upgrade multiple reports
df = sempy_labs.report.upgrade_to_pbir(report=['Report1', 'Report2'], workspace=None)
display(df)

# Example 3: Upgrade all eligible reports in a workspace
df = sempy_labs.report.upgrade_to_pbir(report=None, workspace=None)
display(df)

# Example 4: Upgrade all eligible reports in multiple workspaces
df = sempy_labs.report.upgrade_to_pbir(report=None, workspace=['WorkspaceA', 'WorkspaceB'])
display(df)

# Check report formats:
df = sempy_labs.report.list_reports(workspace=None)
display(df)
```

### [Get the theme from a report](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.report.html#sempy_labs.report.ReportWrapper.get_theme)
> [!NOTE]
> This function requires the report to be in the [PBIR](https://powerbi.microsoft.com/blog/power-bi-enhanced-report-format-pbir-in-power-bi-desktop-developer-mode-preview/) format.
```python
from sempy_labs.report import connect_report

report = '' # Name or ID of the report
workspace = None # Name or ID of the workspace in which the report resides
theme_type = None # Set this to 'customTheme' to get the custom theme. None defaults to the base theme

with connect_report(report=report, workspace=workspace) as rpt:
    theme = rpt.get_theme(theme_type=theme_type)
theme
```

### [Set the theme of a report](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.report.html#sempy_labs.report.ReportWrapper.set_theme)
> [!NOTE]
> This function requires the report to be in the [PBIR](https://powerbi.microsoft.com/blog/power-bi-enhanced-report-format-pbir-in-power-bi-desktop-developer-mode-preview/) format.
```python
from sempy_labs.report import connect_report
from sempy_labs import theme

report = '' # Name or ID of the report
workspace = None # Name or ID of the workspace in which the report resides

# Example 1: Theme file path from the default lakehouse
theme_file_path = "/lakehouse/default/Files/CY23SU09.json"
with connect_report(report=report, workspace=workspace,readonly=False) as rpt:
    rpt.set_theme(theme_file_path=theme_file_path)

# Example 2: Theme file path from GitHub
theme_file_path = "https://github.com/PowerBiDevCamp/FabricUserApiDemo/blob/main/FabricUserApiDemo/DefinitionTemplates/Shared/Reports/StaticResources/SharedResources/BaseThemes/CY23SU08.json"
with connect_report(report=report, workspace=workspace,readonly=False) as rpt:
    rpt.set_theme(theme_file_path=theme_file_path)

# Example 3: Use an org theme
theme_json = theme.get_org_theme_json(theme='MyTheme')
with connect_report(report=report, workspace=workspace, readonly=False) as rpt:
    rpt.set_theme(theme_json=theme_json)
```

### [Set a new order for the pages/tabs of a report](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.report.html#sempy_labs.report.ReportWrapper.set_page_order)
```python
from sempy_labs.report import connect_report

report = '' # Name or ID of the report
workspace = None # Name or ID of the workspace in which the report resides

with connect_report(report=report, workspace=workspace, readonly=False) as rpt:
    rpt.set_page_order(order=['Page 2', 'Page 1', 'Page 3'])
```

### [Move report to a different location](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.report.html)
```python
import sempy_labs.report as rep
import sempy.fabric as fabric

source_report = '' # Name of the source report
target_report = '' # Name of the target report
source_workspace = None # Name of the workspace in which the source report resides 
target_workspace = None # Name of the workspace in which the target report will reside
dataset = # Name of the semantic model the target report will use
dataset_workspace = None # Name of the workspace in which the semantic model resides

report_json = rep.get_report_json(report=source_report, workspace=source_workspace)

dfR = fabric.list_reports(workspace=target_workspace)
dfR_filt = dfR[dfR['Name'] == target_report]

if dfR_filt.empty:
    # Create the report if it doesn't exist
    rep.create_report_from_reportjson(report=target_report, dataset=dataset, report_json=report_json, workspace=target_workspace)    
    rep.report_rebind(report=target_report, dataset=dataset, report_workspace=target_workspace, dataset_workspace=dataset_workspace)
else:
    # Update the report definition if the report already exists
    rep.update_report_from_reportjson(report=target_report, report_json=report_json, workspace=target_workspace)
```

### [Find broken visuals in a Power BI report](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.report.html#sempy_labs.report.ReportWrapper.list_semantic_model_objects)
> [!NOTE]
> This function requires the report to be in the [PBIR](https://powerbi.microsoft.com/blog/power-bi-enhanced-report-format-pbir-in-power-bi-desktop-developer-mode-preview/) format.
```python
import sempy_labs as labs
from sempy_labs.report import ReportWrapper

# Example 1: Show for a single report
report = '' # The name or ID of the report
workspace = None # The name or ID of the workspace in which the report exists

rpt = ReportWrapper(report=report, workspace=workspace)
df = rpt.list_semantic_model_objects(extended=True)
df[df['Valid Semantic Model Object'] == False]

# Example 2: Show for all downstream reports of a given semantic model (within the same workspace as the semantic model)
dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides

df = labs.list_report_semantic_model_objects(dataset=dataset, workspace=workspace, extended=True)
df[df['Valid Semantic Model Object'] == False]
```

### [Show the frequency of semantic model object used within reports](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.html#sempy_labs.list_semantic_model_object_report_usage)
> [!NOTE]
> This function requires the reports to be in the [PBIR](https://powerbi.microsoft.com/blog/power-bi-enhanced-report-format-pbir-in-power-bi-desktop-developer-mode-preview/) format.
```python
import sempy_labs as labs
from sempy_labs.report import ReportWrapper

dataset = '' # Enter the name or ID of your semantic model
workspace = None # Enter the name or ID of the workspace in which the semantic model resides

# Note: This currently only checks the reports which feed from the above semantic model and reside in the same workspace as the semantic model
df = labs.list_semantic_model_object_report_usage(dataset=dataset, workspace=workspace, include_dependencies=True, extended=True)
df
```

### [Save a report as a .pbip file](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.report.html#sempy_labs.report.save_report_as_pbip)
```python
import sempy_labs.report as rep

report = '' # Name or ID of the report
workspace = None # Name or ID of the workspace in which the report resides
thick_report = True # If set to True, saves the report and underlying semantic model. If set to False, saves just the report.
live_connect = True # If set to True, saves a .pbip live-connected to the workspace in the Power BI / Fabric service. If set to False, saves a .pbip with a local model, independent from the Power BI / Fabric service.
lakehouse = None # Enter the name or ID of the lakehouse where you want to save the .pbip file
lakehouse_workspace = None # Enter the name or ID of the workspace in which the lakehouse exists

rep.save_report_as_pbip(report=report, workspace=workspace, thick_report=thick_report, live_connect=live_connect, lakehouse=lakehouse, lakehouse_workspace=lakehouse_workspace)
```

### [Remove unnecessary custom visuals](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.report.html#sempy_labs.report.ReportWrapper.remove_unnecessary_custom_visuals)
> [!NOTE]
> This function requires the report to be in the [PBIR](https://powerbi.microsoft.com/blog/power-bi-enhanced-report-format-pbir-in-power-bi-desktop-developer-mode-preview/) format.

```python
from sempy_labs.report import connect_report

report = '' # Name or ID of the report
workspace = None # Name or ID of the workspace in which the report resides

with connect_report(report=report, workspace=workspace, readonly=False, show_diffs=True) as rpt:

    rpt.remove_unnecessary_custom_visuals()
```

### [Migrate report-level measures to the semantic model](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.report.html#sempy_labs.report.ReportWrapper.migrate_report_level_measures)
> [!NOTE]
> This function requires the report to be in the [PBIR](https://powerbi.microsoft.com/blog/power-bi-enhanced-report-format-pbir-in-power-bi-desktop-developer-mode-preview/) format.

```python
from sempy_labs.report import connect_report

report = '' # Name or ID of the report
workspace = None # Name or ID of the workspace in which the report resides

with connect_report(report=report, workspace=workspace, readonly=False, show_diffs=True) as rpt:

    # Example 1: migrate all report-level measures
    rpt.migrate_report_level_measures()

    # Example 2: migrate a single report-level measure
    rpt.migrate_report_level_measures(measures='Sales')

    # Example 3: migrate several report-level measures
    rpt.migrate_report_level_measures(measures=['Sales', 'Profit'])
```

### [Set the active page](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.report.html#sempy_labs.report.ReportWrapper.set_active_page)
> [!NOTE]
> This function requires the report to be in the [PBIR](https://powerbi.microsoft.com/blog/power-bi-enhanced-report-format-pbir-in-power-bi-desktop-developer-mode-preview/) format.

```python
from sempy_labs.report import connect_report

report = '' # Name or ID of the report
workspace = None # Name or ID of the workspace in which the report resides

with connect_report(report=report, workspace=workspace, readonly=False, show_diffs=True) as rpt:

    rpt.set_active_page(page_name='MainPage')
```

### [Set page visibility](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.report.html#sempy_labs.report.ReportWrapper.set_page_visibility)
> [!NOTE]
> This function requires the report to be in the [PBIR](https://powerbi.microsoft.com/blog/power-bi-enhanced-report-format-pbir-in-power-bi-desktop-developer-mode-preview/) format.

```python
from sempy_labs.report import connect_report

report = '' # Name or ID of the report
workspace = None # Name or ID of the workspace in which the report resides

with connect_report(report=report, workspace=workspace, readonly=False, show_diffs=True) as rpt:

    rpt.set_page_visibility(page_name='TooltipPage', hidden=True)
```

### [Get files/json within the report](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.report.html#sempy_labs.report.ReportWrapper.get)
```python
from sempy_labs.report import connect_report

report = '' # Name or ID of the report
workspace = None # Name or ID of the workspace in which the report resides

# Example 1: Get the definition of a file
with connect_report(report=report, workspace=workspace, readonly=True, show_diffs=True) as rpt:
   file = rpt.get(file_path='definition/report.json')
file

# Example 2: Use the json_path parameter to extract a specific element from the definition file
with connect_report(report=report, workspace=workspace, readonly=True, show_diffs=True) as rpt:
   active_page = rpt.get(file_path='definition/pages/pages.json', json_path="$.activePageName")
active_page
```

### [Add a file to a report definition](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.report.html#sempy_labs.report.ReportWrapper.add)
The example below shows one way to add a new page to a report (based on an existing definition file).
```python
from sempy_labs.report import connect_report

report = '' # Name or ID of the report
workspace = None # Name or ID of the workspace in which the report resides
file = 'definition/pages/a4ifjsPek/page.json' # Enter the file path for the new file
payload = {} # Enter the definition of the file

with connect_report(report=report, workspace=workspace, readonly=False, show_diffs=True) as rpt:
   rpt.add(file_path='definition/pages/a4ifjsPek/page.json', payload=payload)
```

### [Remove a file from a report definition](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.report.html#sempy_labs.report.ReportWrapper.remove)

```python
from sempy_labs.report import connect_report

report = '' # Name or ID of the report
workspace = None # Name or ID of the workspace in which the report resides
file = 'definition/pages/a4ifjsPek/page.json' # Enter the file path for the new file

# Example 1: The example below shows one method for removing a page from a report.
with connect_report(report=report, workspace=workspace, readonly=False, show_diffs=True) as rpt:
   rpt.remove(file_path='definition/pages/a4ifjsPek/page.json')

# Example 2: The example below shows how to remove all page filters from a given page using the json_path parameter
with connect_report(report=report, workspace=workspace, readonly=False, show_diffs=True) as rpt:
   rpt.remove(file_path='definition/pages/a4ifjsPek/page.json', json_path="$.filterConfig.filters")
```

# Monitoring
### [Query workspace monitoring](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.html#sempy_labs.query_workspace_monitoring)
> [!NOTE]
> This function requires workspace monitoring to be [enabled](https://learn.microsoft.com/fabric/fundamentals/enable-workspace-monitoring).
```python
import sempy_labs as labs

workspace = None # Name or ID of the workspace
kql_query = """ SemanticModelLogs 
| where OperationName == "QueryEnd" 
| extend ctx = parse_json(dynamic_to_json(ApplicationContext))
| extend DatasetId = tostring(ctx.DatasetId)
| extend ReportId = tostring(ctx.Sources[0].ReportId)
| extend VisualId = tostring(ctx.Sources[0].VisualId)
| project WorkspaceName, ItemName, DurationMs, CpuTimeMs, Status, EventText, ApplicationContext, DatasetId, ReportId, VisualId """
sql_query = """ SELECT TOP 10 WorkspaceName, ItemName, DurationMs, CpuTimeMs, Status, EventText, ApplicationContext FROM SemanticModelLogs WHERE OperationName = 'QueryEnd' """

# Example 1: Using KQL
labs.query_workspace_monitoring(query=kql_query, workspace=workspace, language="kql")

# Example 1: Using SQL
labs.query_workspace_monitoring(query=sql_query, workspace=workspace, language="sql")
```

### Slowest DAX queries executed
```python
import sempy_labs as labs

dataset = '' # Name of the semantic model
workspace = None # Name or ID of the workspace
topn = 20 # This will find the top X slowest queries

kql_query = f""" SemanticModelLogs 
| where OperationName == "QueryEnd" and (EventText startswith "EVALUATE" or EventText startswith "DEFINE")
| where ItemName == "{dataset}"
| where Timestamp >= ago(1d) # 1d represents 1 day. 1h represents 1 hour. See [here](https://learn.microsoft.com/kusto/query/scalar-data-types/timespan?
| extend ctx = parse_json(dynamic_to_json(ApplicationContext))
| extend DatasetId = tostring(ctx.DatasetId)
| extend ReportId = tostring(ctx.Sources[0].ReportId)
| project ItemName, DatasetId, ReportId, Timestamp, DurationMs, CpuTimeMs, EventText, ExecutingUser
| top {topn} by DurationMs desc
 """

df = labs.query_workspace_monitoring(query=kql_query, workspace=workspace, language="kql")
display(df)
```

### Unique DAX queries executed
```python
import sempy_labs as labs

workspace = None # Name or ID of the workspace
kql_query = """ SemanticModelLogs 
| where OperationName == "QueryEnd" and (EventText startswith "EVALUATE" or EventText startswith "DEFINE")
| where Timestamp >= ago(1d) # 1d represents 1 day. 1h represents 1 hour. See [here](https://learn.microsoft.com/kusto/query/scalar-data-types/timespan?view=microsoft-fabric) for more timestamp literal examples.
| extend ctx = parse_json(dynamic_to_json(ApplicationContext))
| extend DatasetId = tostring(ctx.DatasetId)
| distinct EventText, DatasetId
"""

df = labs.query_workspace_monitoring(query=kql_query, workspace=workspace, language="kql")
display(df)
 """
```

# Dataflows
### [List dataflows](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.html#sempy_labs.list_dataflows)
```python
import sempy_labs as labs

workspace = None

df = labs.list_dataflows(workspace=workspace)
display(df)
```

### [Get dataflow definition](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.html#sempy_labs.get_dataflow_definition)
```python
import sempy_labs as labs

dataflow = '' # Enter the name or ID of the dataflow
workspace = None # Enter the name or ID of the workspace

x = labs.get_dataflow_definition(dataflow=dataflow, workspace=workspace, decode=True)
x
```

### [Upgrade a dataflow to Gen2 CI/CD](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.html#sempy_labs.upgrade_dataflow)
```python
import sempy_labs as labs

dataflow = '' # The name or ID of the dataflow to upgrade
workspace = None # The name or ID of the workspace in which the dataflow resides
new_dataflow_name = '' # The name of the new dataflow to be created
new_dataflow_workspace = None # The workspace name or ID in which the dataflow will be created

labs.upgrade_dataflow(dataflow=dataflow, workspace=workspace, new_dataflow_name=new_dataflow_name, new_dataflow_workspace=new_dataflow_workspace)
```

# Capacities
### [Suspend a Fabric capacity](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.html#sempy_labs.suspend_fabric_capacity)
```python
import sempy_labs as labs

key_vault_uri = '' # Enter your key vault URI
key_vault_tenant_id = '' # Enter the key vault key to the secret storing your Tenant ID
key_vault_client_id = '' # Enter the key vault key to the secret storing your Client ID (Application ID)
key_vault_client_secret = '' # Enter the key vault key to the secret storing your Client Secret

capacity_name = '' # Enter the name of the Fabric capacity
azure_subscription_id = '' # Enter the Azure Subscription ID
resource_group = '' # Enter the resource group name

with labs.service_principal_authentication(
    key_vault_uri=key_vault_uri, 
    key_vault_tenant_id=key_vault_tenant_id,
    key_vault_client_id=key_vault_client_id,
    key_vault_client_secret=key_vault_client_secret):

    labs.suspend_fabric_capacity(capacity_name=capacity_name, azure_subscription_id=azure_subscription_id, resource_group=resource_group)
```

### [Resume a Fabric capacity](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.html#sempy_labs.resume_fabric_capacity)
```python
import sempy_labs as labs

key_vault_uri = '' # Enter your key vault URI
key_vault_tenant_id = '' # Enter the key vault key to the secret storing your Tenant ID
key_vault_client_id = '' # Enter the key vault key to the secret storing your Client ID (Application ID)
key_vault_client_secret = '' # Enter the key vault key to the secret storing your Client Secret

capacity_name = '' # Enter the name of the Fabric capacity
azure_subscription_id = '' # Enter the Azure Subscription ID
resource_group = '' # Enter the resource group name

with labs.service_principal_authentication(
    key_vault_uri=key_vault_uri, 
    key_vault_tenant_id=key_vault_tenant_id,
    key_vault_client_id=key_vault_client_id,
    key_vault_client_secret=key_vault_client_secret):

    labs.resume_fabric_capacity(capacity_name=capacity_name, azure_subscription_id=azure_subscription_id, resource_group=resource_group)
```

# Themes
### [List organizational themes](https://semantic-link-labs.readthedocs.io/en/latest/sempy_labs.theme.html#sempy_labs.theme.list_org_themes)
```python
from sempy_labs import theme

df = theme.list_org_themes()
display(df)
```

### [Get an organization theme's JSON](https://semantic-link-labs.readthedocs.io/en/latest/sempy_labs.theme.html#sempy_labs.theme.get_org_theme_json)
```python
from sempy_labs import theme

theme_json = theme.get_org_theme_json(theme='MyTheme')
theme_json
```

# Variable Libraries
### [List variable libraries](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.variable_library.html#sempy_labs.variable_library.list_variable_libraries)
```python
from sempy_labs import variable_library

workspace = None # Enter the workspace name or ID

df = variable_library.list_variable_libraries(workspace=workspace)
display(df)
```

### [List variables in a variable library](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.variable_library.html#sempy_labs.variable_library.list_variables)
```python
from sempy_labs import variable_library

variable_library = '' # Enter the name or ID of the variable library
workspace = None # Enter the workspace name or ID

df = variable_library.list_variables(variable_library=variable_library, workspace=workspace)
display(df)
```

### [Get the value of a variable from a variable library](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.variable_library.html#sempy_labs.variable_library.get_variable_value)
```python
from sempy_labs import variable_library

variable_name = 'Variable1' # Enter the name of the variable
variable_library = '' # Enter the name or ID of the variable library
workspace = None # Enter the workspace name or ID

x = variable_library.get_variable_value(variable_name=variable_name, variable_library=variable_library, workspace=workspace)
x
```

### [Get multiple values from a variable library](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.variable_library.html#sempy_labs.variable_library.get_variable_values)
```python
from sempy_labs import variable_library

variable_names = ['Variable1', 'Variable2'] # Enter the name of the variable
variable_library = '' # Enter the name or ID of the variable library
workspace = None # Enter the workspace name or ID
value_set = None

x = variable_library.get_variable_values(variable_names=variable_names, variable_library=variable_library, workspace=workspace, value_set=value_set)
x
```


# Misc
### [Save a dataframe as a delta table](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.html#sempy_labs.save_as_delta_table)
```python
import sempy_labs as labs

lakehouse = None # Enter the name or ID of the lakehouse
workspace = None # Enter the name or ID of the workspace in which the lakehouse exists

df = labs.list_connections() # This is simply an example. This function works regardless of whether the dataframe submitted is a pandas or spark dataframe
labs.save_as_delta_table(dataframe=df, delta_table_name='list_connections', write_mode='overwrite', lakehouse=lakehouse, workspace=workspace) # Overwrite existing delta table
labs.save_as_delta_table(dataframe=df, delta_table_name='list_connections', write_mode='append', lakehouse=lakehouse, workspace=workspace) # Append to existing delta table
labs.save_as_delta_table(dataframe=df, delta_table_name='list_connections', write_mode='append', lakehouse=lakehouse, workspace=workspace, merge_schema=True) # Merges the schema between the existing delta table and the new data being added to account for differences in columns
```

### [Send an email](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.graph.html#sempy_labs.graph.send_mail)
```python
import sempy_labs as labs
from sempy_labs import graph

key_vault_uri = '' # Enter your key vault URI
key_vault_tenant_id = '' # Enter the key vault key to the secret storing your Tenant ID
key_vault_client_id = '' # Enter the key vault key to the secret storing your Client ID (Application ID)
key_vault_client_secret = '' # Enter the key vault key to the secret storing your Client Secret

user = '' # Enter your email address (the sender's email address)
subject = '' # Enter the subject of the email
content_type = "Text"
to_recipients = [] # Enter the email address(es) of the 'to' recipients
cc_recipients = None # Enter the email address(es) of the 'cc' recipients'
content = '' # Enter the body of the email

with labs.service_principal_authentication(
    key_vault_uri=key_vault_uri, 
    key_vault_tenant_id=key_vault_tenant_id,
    key_vault_client_id=key_vault_client_id,
    key_vault_client_secret=key_vault_client_secret):

    # Example 1
    graph.send_mail(user=user, subject=subject, content_type=content_type, to_recipients=to_recipients, cc_recipients=cc_recipients, content=content)

    # Example 2: With attachment(s)
    attachments = ["abfss://550e8400-e29b-41d4-a716-446655440000@onelake.dfs.fabric.microsoft.com/8a6a0e0b-59ae-4df5-8751-f0bb0ff64f38/Files/ReportTheme.json"]
    graph.send_mail(user=user, subject=subject, content_type=content_type, to_recipients=to_recipients, cc_recipients=cc_recipients, content=content, attachments=attachments)
```

### [Refresh SQL Endpoint Metadata](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.html#sempy_labs.refresh_sql_endpoint_metadata)
```python
import sempy_labs as labs

item = 'MyLake' # Enter the name or ID of the Fabric item
type = 'Lakehouse' # Enter the item type
workspace = None # Enter the name or ID of the workspace

x = labs.refresh_sql_endpoint_metadata(item=item, type=type, workspace=workspace)
display(x)
```

### [Copy an item to a new location](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.html#sempy_labs.copy_item)
```python
import sempy_labs as labs

item = 'MyReport'
type = 'Report'
target_name = 'MyCopiedReport'
source_workspace = 'Workspace1' # Enter the name or ID of the workspace in which the item exists
target_workspace = 'Workspace2' # Enter the name or ID of the workspace to which you want the item to be copied
overwrite = False

labs.copy_item(item=item, type=type, target_name=target_name, source_workspace=source_workspace, target_workspace=target_workspace, overwrite=overwrite)
```

### [Search notebooks](https://semantic-link-labs.readthedocs.io/en/stable/sempy_labs.html#sempy_labs.search_notebooks)
```python
import sempy_labs as labs

search_string = '' # Enter the string to search

# Example 1: Search a single notebook
labs.search_notebooks(search_string=search_string, notebook='MyNotebook', workspace='Workspace1')

# Example 2: Search all notebooks in a single workspace
labs.search_notebooks(search_string=search_string, notebook=None, workspace='Workspace1')

# Example 3: Search all notebooks in a list of workspaces
labs.search_notebooks(search_string=search_string, notebook=None, workspace=['Workspace1', 'Workspace2'])
```