
# 📊 Power BI Report API (Python)

Programmatically interact with Power BI reports using Python classes that represent reports, pages, visuals, filters, etc.

---
## [`Border`](#border-class) Class

### Properties
- `Color` (get)  
  → [`Color`](#color-class)
- `RoundedCorners` (get, set)  
  → `int`
- `Show` (get, set)  
  → `bool`
- `Width` (get, set)  
  → `int`
---

## [`Color`](#color-class) Class

### Properties
- `HexColor` (get)  
  → `str`
- `ThemeColor` (get)  
  → `str`
- `ThemeColorPercent` (get)  
  → `int`
- `Transparency` (get)  
  → `int`

### Methods
- `remove`
- `set_hex_color`
- `set_theme_color`
---

## [`CustomVisual`](#customvisual-class) Class

### Properties
- `DisplayName` (get)  
  → `str`
- `Name` (get)  
  → `str`
- `IsPublic` (get)  
  → `bool`
- `ObjectType` (get)  
  → `str`
---

## [`Field`](#field-class) Class

### Properties
- `IsImplicitMeasure` (get)  
  → `bool`
- `Location` (get)  
  → `str`
- `ObjectName` (get)  
  → `str`
- `ObjectType` (get)  
  → `str`
- `TableName` (get)  
  → `str`
---

## [`Filter`](#filter-class) Class

### Properties
- `Field` (get)  
  → [`Field`](#field-class) 
- `FilePath` (get)  
  → `str`
- `HowCreated` (get)  
  → `str`
- `IsHidden` (get)  
  → `bool`
- `IsInvertedSelectionMode` (get)  
  → `bool`
- `IsLocked` (get)  
  → `bool`
- `IsUsed` (get)  
  → `bool`
- `Name` (get)  
  → `str`
- `ObjectType` (get)  
  → `str`
- `Ordinal` (get)  
  → `str`
- `Type` (get)  
  → `str`
---

## [`HeaderIcon`](#headericon-class) Class

### Properties
- `Background` (get)  
  → [`Color`](#color-class)
- `Border` (get)  
  → [`Color`](#color-class)
- `Icon` (get)  
  → [`Color`](#color-class)
- `Show` (get, set)  
  → `bool`
- `Transparency` (get, set)  
  → `int`
---

## [`Mobile`](#mobile-class) Class

### Properties
- `FilePath` (get)  
  → `str`
- `Height` (get, set)  
  → `int`
- `ObjectType` (get)  
  → `str`
- `TabOrder` (get, set)  
  → `int`
- `Width` (get, set)  
  → `int`
- `X` (get, set)  
  → `int`
- `Y` (get, set)  
  → `int`
- `Z` (get, set)  
  → `int`
---

## [`Page`](#page-class) Class

### Properties
- `CanvasBackground` (get)  
  → [`Color`](#color-class)
- `DisplayName` (get, set)  
  → `str`
- `DisplayOption` (get)  
  → `str`
- `FilePath` (get)  
  → `str`
- `FilterCount` (get)  
  → `int`
- `Filters` (get)  
  → [`PageFilterCollection`](#pagefiltercollection-class)
- `Height` (get, set)  
  → `int`
- `IsActive` (get)  
  → `bool`
- `IsHidden` (get, set)  
  → `bool`
- `Metadata` (get)  
  → `dict`
- `Name` (get)  
  → `str`
- `ObjectType` (get)  
  → `str`
- `URL` (get)  
  → `str`
- `Visuals` (get)  
  → [`VisualCollection`](#visualcollection-class)
- `Wallpaper` (get)  
  → [`Color`](#color-class)
- `Width` (get, set)  
  → `int`
---

## [`PageCollection`](#pagecollection-class) Class

- A collection of `Page` objects.
- Access via:  
  ```python
  rpt.Pages["PageName"]
  ```

## [`PageFilterCollection`](#pagefiltercollection-class) Class

### Properties
- `Count` (get)  
  → `int`

## [`Report`](#report-class) Class

### Properties
- `ObjectType` (get)  
  → `str`  
- `FilePath` (get)  
  → `str`  
- `ShowFilterPane` (get, set)  
  → `bool`  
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

## [`ReportFilterCollection`](#reportfiltercollection-class) Class

- A collection of `ReportFilter` objects.

## [`ReportLevelMeasure`](#reportlevelmeasure-class) Class

### Properties
- `DataCategory` (get)  
  → `str`
- `Description` (get)  
  → `str`
- `DisplayFolder` (get)  
  → `str`
- `Expression` (get)  
  → `str`
- `FormatString` (get)  
  → `str`
- `IsHidden` (get)  
  → `bool`
- `MeasureName` (get)  
  → `str`
- `ObjectType` (get)  
  → `str`
- `TableName` (get)  
  → `str`
---

## [`ReportLevelMeasureCollection`](#reportlevelmeasurecollection-class) Class

### Properties
- `Count` (get)  
  → `int`
---

## [`ReportSetting`](#reportsetting-class) Class

### Properties
- `HideVisualContainerHeader` (get, set)  
  → `bool`
---

## [`ReportSlowDataSourceSetting`](#reportslowdatasourcesetting-class) Class

### Properties
- `IsCrossHighlightingDisabled` (get, set)  
  → `bool`
---

## [`Shadow`](#shadow-class) Class

### Properties
- `Color` (get)  
  → [`Color`](#color-class)
- `Offset` (get, set)  
  → `str`
- `Show` (get, set)  
  → `bool`
---

## [`Title`](#title-class) Class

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
- `FontSize` (get, set)  
  → `int`  
  Example:  
  ```python
  visual.Title.FontSize = 18
  ```
- `FontColor` (get)  
  → [`Color`](#color-class) 
- `BackgroundColor` (get)  
  → [`Color`](#color-class) 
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

## [`Visual`](#visual-class) Class

### Properties
- `AltText` (get, set)  
  → `str`
- `Background` (get)  
  → [`Color`](#color-class)
- `Border` (get)  
  → [`Border`](#border-class)
- `DataLimit` (get)  
  → `str`
- `DisplayType` (get)  
  → `str`
- `FilePath` (get)  
  → `str`
- `FilterCount` (get)  
  → `int`
- `Filters` (get)  
  → [`VisualFilterCollection`](#visualfiltercollection-class)
- `HasSparkline` (get)  
  → `bool`
- `HeaderIcons` (get)  
  → [`HeaderIcon`](#headericon-class)
- `Height` (get, set)  
  → `float | int`
- `HowCreated` (get)  
  → `str`
- `IsCustomVisual` (get)  
  → `bool`
- `IsDataVisual` (get)  
  → `bool`
- `IsHidden` (get, set)  
  → `bool`
- `LockAspectRatio` (get, set)  
  → `bool`
- `MaintainLayerOrder` (get, set)  
  → `bool`
- `Metadata` (get)  
  → `str`
- `Mobile` (get)  
  → [`Mobile`](#mobile-class)
- `Name` (get)  
  → `str`
- `ObjectType` (get)  
  → `str`
- `ParentGroupName` (get)  
  → `str`
- `SemanticModelObjects` (get)  
  → [`Field`](#field-class)
- `Shadow` (get)  
  → [`Shadow`](#shadow-class)
- `ShowItemsWithNoData` (get, set)  
  → `bool`
- `SlicerType` (get)  
  → `str`
- `Sparkline` (get)  
  → [`Sparkline`](#sparkline-class)
- `SubTitle` (get)  
  → [`Title`](#title-class)
- `TabOrder` (get)  
  → `str`
- `Title` (get)  
  → [`Title`](#title-class)
- `Type` (get)  
  → `str`
- `Width` (get, set)  
  → `float | int`
- `X` (get, set)  
  → `float | int`
- `Y` (get, set)  
  → `float | int`
- `Z` (get)  
  → `float | int`

### Methods
- `reset_all_settings_to_default`
---

## [`VisualCollection`](#visualcollection-class) Class

- A collection of `Visual` objects.
- Access via:  
  ```python
  page.Visuals["VisualId"]
  ```

