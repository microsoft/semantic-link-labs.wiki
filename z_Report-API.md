
# 📊 Power BI Report API (Python)

Programmatically interact with Power BI reports using Python classes that represent reports, pages, visuals, filters, etc.

---

## [`Report`](#report-class) Class

### Properties
- `ObjectType` (get)  
  → `str`  
- `FilePath` (get)  
  → `str`  
- `Name` (get)  
  → `str`  
- `Pages` (get)  
  → [`PageCollection`](#pagecollection-class)  
- `Filters` (get)  
  → [`ReportFilterCollection`](#reportfiltercollection-class)
- `CustomVisuals` (get)  
  → [`CustomVisualCollection`](#customvisualcollection-class)
- `ReportLevelMeasures` (get)  
  → [`ReportLevelMeasureCollection`](#reportlevelmeasurecollection-class)
- `Bookmarks` (get)  
  → [`BookmarkCollection`](#bookmarkcollection-class)
- `Settings` (get)  
  → [`ReportSetting`](#reportsetting-class)
- `SlowDataSourceSettings` (get)  
  → [`ReportSlowDataSourceSetting`](#reportslowdatasourcesetting-class)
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
- `Metadata` (get)  
  → `dict`
- `Filters` (get)  
  → [`PageFilterCollection`](#pagefiltercollection-class)
- `Visuals` (get)  
  → [`VisualCollection`](#visualcollection-class)
- `CanvasBackground` (get)  
  → [`Color`](#color-class)
- `Wallpaper` (get)  
  → [`Color`](#color-class)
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
  → `float | int`
- `Y` (get, set)  
  → `float | int`
- `Z` (get)  
  → `float | int`
- `Height` (get, set)  
  → `float | int`
- `Width` (get, set)  
  → `float | int`
- `TabOrder` (get)  
  → `str`
- `Type` (get)  
  → `str`
- `DisplayType` (get)  
  → `str`
- `ParentGroupName` (get)  
  → `str`
- `Metadata` (get)  
  → `str`
- `IsHidden` (get, set)  
  → `bool`
- `ShowItemsWithNoData` (get, set)  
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
- `LockAspectRatio` (get, set)  
  → `bool`
- `MaintainLayerOrder` (get, set)  
  → `bool`
- `AltText` (get, set)  
  → `str`
- `Title` (get)  
  → [`TitleObject`](#titleobject-class)
- `SubTitle` (get)  
  → [`TitleObject`](#titleobject-class)
- `Mobile` (get)  
  → [`Mobile`](#mobile-class)
- `Sparkline` (get)  
  → [`Sparkline`](#sparkline-class)
- `Filters` (get)  
  → [`VisualFilterCollection`](#visualfiltercollection-class)
- `Background` (get)  
  → [`Color`](#color-class)
- `Border` (get)  
  → [`BorderObject`](#borderobject-class)
- `Shadow` (get)  
  → [`ShadowObject`](#shadowobject-class)
- `HeaderIcons` (get)  
  → [`HeaderIconsObject`](#headericonsobject-class)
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
- `Font` (get, set)  
  → `str`  
  Example:  
  ```python
  visual.Title.Font = "Arial Black"
  ```
- `Font Size` (get, set)  
  → `int`  
  Example:  
  ```python
  visual.Title.FontSize = 18
  ```
- `Bold` (get, set)  
  → `bool`  
  Example:  
  ```python
  visual.Title.Bold = True
  ```
- `Italic` (get, set)  
  → `bool`  
  Example:  
  ```python
  visual.Title.Italic = True
  ```
- `Underline` (get, set)  
  → `bool`  
  Example:  
  ```python
  visual.Title.Underline = True
  ```
- `Alignment` (get, set)  
  → `str`  
  Example:  
  ```python
  visual.Title.Alignment = "Center"
  ```
- `TextWrap` (get, set)  
  → `bool`  
  Example:  
  ```python
  visual.Title.TextWrap = False
  ```
---


## [`Color`](#color-class) Class

- ...

## [`Mobile`](#mobile-class) Class

- ...

## [`PageCollection`](#pagecollection-class) Class

- A collection of `Page` objects.
- Access via:  
  ```python
  rpt.Pages["PageName"]
  ```

## [`VisualCollection`](#visualcollection-class) Class

- A collection of `Visual` objects.
- Access via:  
  ```python
  page.Visuals["VisualId"]
  ```

## [`ReportFilterCollection`](#reportfiltercollection-class) Class

- A collection of `ReportFilter` objects.

## [`PageFilterCollection`](#pagefiltercollection-class) Class

- A collection of `PageFilter` objects.

