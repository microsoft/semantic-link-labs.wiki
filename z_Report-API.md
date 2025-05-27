
# 📊 Power BI Report API (Python)

Programmatically interact with Power BI reports using Python classes that represent reports, pages, visuals, filters, etc.

---

## [`Report`](#report-class) Class

### Properties
- `ObjectType` (get)  
  → `str`  
- `Name` (get)  
  → `str`  
- `Pages` (get)  
  → [`PageCollection`](#pagecollection-class)  
- `ReportFilters` (get)  
  → [`ReportFilterCollection`](#reportfiltercollection-class)

---

## [`Page`](#page-class) Class

### Properties
- `ObjectType` (get)  
  → `str`
- `FilePath` (get)  
  → `str`
- `Name` (get)  
  → `str`
- `DisplayName` (get, set)  
  → `str`
- `DisplayOption` (get)  
  → `str`
- `Height` (get, set)  
  → `int`
- `Width` (get, set)  
  → `int`
- `IsHidden` (get, set)  
  → `bool`
- `IsActive` (get)  
  → `bool`
- `FilterCount` (get)  
  → `int`
- `URL` (get)  
  → `str`
- `PageFilters` (get)  
  → [`PageFilterCollection`](#pagefiltercollection-class)
- `Visuals` (get)  
  → [`VisualCollection`](#visualcollection-class)

---

## [`Visual`](#visual-class) Class

### Properties
- `ObjectType` (get)  
  → `str`
- `FilePath` (get)  
  → `str`
- `Name` (get)  
  → `str`
- `X` (get, set)  
  → `int`
- `Y` (get, set)  
  → `int`
- `Z` (get)  
  → `float`
- `Height` (get, set)  
  → `int`
- `Width` (get, set)  
  → `int`
- `TabOrder` (get)  
  → `str`
- `Type` (get)  
  → `str`
- `DisplayType` (get)  
  → `str`
- `IsHidden` (get, set)  
  → `bool`
- `ShowItemsWithNoData` (get)  
  → `bool`
- `IsCustomVisual` (get)  
  → `bool`
- `DataLimit` (get)  
  → `str`
- `FilterCount` (get)  
  → `int`
- `SlicerType` (get)  
  → `str`
- `HowCreated` (get)  
  → `str`
- `HasSparkline` (get)  
  → `bool`
- `IsDataVisual` (get)  
  → `bool`
- `Title` (get, set)  
  → [`TitleObject`](#titleobject-class)
- `SubTitle` (get, set)  
  → [`TitleObject`](#titleobject-class)

---

## [`CustomVisual`](#customvisual-class) Class

### Properties
- `Name` (get)  
  → `str`
- `DisplayName` (get)  
  → `str`

---

## [`ReportFilter`](#reportfilter-class) Class

> *Filter applied at the report level.*

---

## [`PageFilter`](#pagefilter-class) Class

> *Filter applied to a specific page.*

---

## [`VisualFilter`](#visualfilter-class) Class

> *Filter applied to a specific visual.*

---

## [`TitleObject`](#titleobject-class) Class

### Properties
- `Text` (get, set)  
  → `str`  
  Example:  
  ```python
  visual.Title.Text = "Sales Overview"
  ```
- `Show` (get, set)  
  → `bool`  
  Example:  
  ```python
  visual.Title.Show = True
  ```

---

## Collection Classes

### [`PageCollection`](#pagecollection-class)

- A collection of `Page` objects.
- Access via:  
  ```python
  rpt.Pages["PageName"]
  ```

### [`VisualCollection`](#visualcollection-class)

- A collection of `Visual` objects.
- Access via:  
  ```python
  page.Visuals["VisualId"]
  ```

### [`ReportFilterCollection`](#reportfiltercollection-class)

- A collection of `ReportFilter` objects.

### [`PageFilterCollection`](#pagefiltercollection-class)

- A collection of `PageFilter` objects.
