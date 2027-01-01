# R7 Office (Р7-Офис) Tables API: what differs from ONLYOFFICE

R7 Office Tables shares the `Asc.plugin` runtime and the Office JS `Api` object model (sheets, ranges, paragraphs, drawings, charts) with ONLYOFFICE Document Editor. The class names and most method signatures match, so ONLYOFFICE documentation and the `@onlyoffice/doceditor-plugin-types` types are a starting point. The behaviour is not identical: R7 has its own build versions, missing members, extra members and different save and calculation semantics.

The R7 docs are at [API Tables](https://support.r7-office.ru/using-api-document-builder/api-tables/) (Russian; the URL path is `using-api-document-builder`, not the editor product name). Each class page is nested under it (`api-api-tablic/`, `apiworksheet/`, `apirange-api-tablic/`, ...). **Feature-detect every member inside the command** with `typeof obj.Member === "function"` and provide a fallback; do not assume a member exists because ONLYOFFICE has it.

The observations below come from live calls in R7 Office Tables, run in November–December 2026 (test dates are in the notes). The notes do not record a build number for every run: `Api.GetVersion()` returned `"2025.4.1"` on 30.12.2026, and the freeze-panes/pivot note is labelled build **2026.3.1** (checked 24.11.2026). Do not assume every fact was checked on one build; re-verify on your target build. Items marked **not in R7** were checked and are absent.

## Identification

- `Api.GetVersion()` returns the editor build as a string: `"2025.4.1"` in the tested run (30.12.2026). It is not an ONLYOFFICE version number, so `minVersion` and version checks written against ONLYOFFICE numbers do not apply. (There is no separate GetVersion page under API Tables; the class index lives at [API Tables](https://support.r7-office.ru/using-api-document-builder/api-tables/#api-api-tablic).)
- Public `Api` methods tested during the November–December 2026 runs: `GetActiveSheet`, `GetSheet(name)` (returns `null` for a missing name), `GetSheets`, `GetSelection`, `GetRange(s)`, `GetRangeByNumber` (0-based, `(1,2)` gives `C2`), `GetFullName` (the file name, e.g. `Книга1.xlsx`), `SetThemeColors`/`GetThemesColors` (22 colours), `GetLocale`/`SetLocale`, `GetReferenceStyle`/`SetReferenceStyle`, `Format`, `AddDefName(sName, sRef)` (workbook-level name), `Create*` factories (paragraph, run, text properties, colours, fills, strokes, bullets, numbering), `RecalculateAllFormulas`, `Save`, `isDocumentModified`, `pluginMethod_GetMacros`, plus the `asc_*` members below.

## Locale, reference style and formatting

- `Api.GetLocale()` returns an LCID: `25` for `ru-RU`. `Api.SetLocale(1033)` switches the document locale; `GetLocale()` then returns `1033`.
- `Api.SetReferenceStyle("xlR1C1")` / `Api.SetReferenceStyle("xlA1")` change the workbook reference style in both directions; `Api.GetReferenceStyle()` returns `"xlA1"` or `"xlR1C1"`. Not in the R7 docs at test time; present in the build (**getreferencestyle** / **setreferencestyle** under `api-api-tablic/`).
- `Api.Format("12.5", "0.00")` returns `"12.50"`. **Quirk:** `Api.Format("2026-11-24", "dd.mm.yyyy")` returned `"24/11/2026"` - dots in a date pattern came back as slashes. Do not rely on the separators of a formatted date; format dates yourself if the separator matters.

## Calculation settings and recalculation

R7 exposes calculation settings only through internal `asc_*` methods; the modes are plain numbers. **Inside `callCommand`, `Asc` is `{ scope }` only** - `Asc.c_oAscCalcMode`, `Asc.c_oAscCalculateType` and the other `Asc.c_oAsc*` constants are `undefined` there. Pass the numbers directly.

- `Api.asc_GetCalcSettings()` returns an `Asc.asc_CCalcSettings` object with fields `nCalcMode`, `bIterativeCalc`, `nMaxIterations`, `nMaxChange` and methods `asc_getCalcMode`, `asc_setCalcMode`, `asc_getIterativeCalc`, `asc_setIterativeCalc`, `asc_getMaxIterations`, `asc_setMaxIterations`, `asc_getMaxChange`, `asc_setMaxChange`, `asc_initSettings`, `asc_isEqual`. Defaults observed: mode `0`, iterative off, 100 iterations, change `0.001`. Call these on the returned object, not on `Asc`.
- `nCalcMode` values: `0` `auto`, `1` `autoNoTable`, `2` `manual`. Changing the object does not touch the workbook until `Api.asc_UpdateCalcSettings(settings)` is called; read the mode back with `Api.asc_GetCalcSettings().asc_getCalcMode()` to confirm. `asc_UpdateCalcSettings` respects the co-editing lock and `canEdit()`, so a locked or read-only document may silently ignore it.
- In `manual` mode a changed source cell does not recalculate dependent formulas (same command or the next). Switching back to `auto` starts a recalculation; the new value was visible in the next command.
- `Api.RecalculateAllFormulas()` is **synchronous**: in `manual` mode a dependent formula showed its new value in the same command. Use it when a formula result is needed immediately.
- `Api.asc_calculate(type)` is **asynchronous** and returns `undefined`. Type: `1` `WorkbookOnlyChanged`, `2` `ActiveSheet`, `3` `Workbook`, `4` `All`. It queues work: after `asc_calculate(2)` in `manual` mode the formula still had its old value in the same command and the new value in the next command. With no argument it recalculated nothing.

```js
// read the mode, switch to manual, recalc synchronously, then back to auto
var s = Api.asc_GetCalcSettings();
var previous = s.asc_getCalcMode();
s.asc_setCalcMode(2);                       // 0 auto, 1 autoNoTable, 2 manual
Api.asc_UpdateCalcSettings(s);
if (Api.asc_GetCalcSettings().asc_getCalcMode() !== 2) return "settings not applied";
Api.GetActiveSheet().GetRange("A1").SetValue(2);
Api.RecalculateAllFormulas();               // synchronous: formulas updated now
var value = Api.GetActiveSheet().GetRange("B1").GetValue();
s = Api.asc_GetCalcSettings();
s.asc_setCalcMode(previous);
Api.asc_UpdateCalcSettings(s);
return value;
```

## Saving and modification state

- `Api.Save()` saves to the open file: a call in the test document saved `Книга1.xlsx` (24.11.2026) — this is the only save call that was exercised. `Api.asc_Save()` was **not** called: the test confirmed only that `typeof Api.asc_Save === "function"` (30.12.2026), and the call itself was deliberately skipped because the harness rule (`live-library`, 6.2) forbids calling save from a plugin (a direct `asc_Save()` call is said to block the document, but that behaviour was not observed in testing). **Do not call `Api.Save()` or `Api.asc_Save()` from a plugin**: saving belongs to the R7 autosave extension (`AutoSaveSec` timer) or to the user's own save command.
- The save sequence (call `Api.asc_Save()` only after `Api.asc_isDocumentCanSave()` returns true) appears in the retained notes only as **example/guidance text, not documentation-backed or tested**: there is no documentation source, no presence check result for `asc_isDocumentCanSave`, and the sequence itself was never exercised, so neither the presence of `asc_isDocumentCanSave` nor the sequence is verified. Feature-detect at runtime if ever considered.
- `Api.isDocumentModified()` and `Api.asc_isDocumentModified()` both return a boolean (`true` when there are unsaved changes). `isDocumentModified` may be absent in other builds - check `typeof`.

```js
// report state only; never save
// canSave: this example contains a runtime typeof guard; it is not a recorded feature-detection result — the presence of asc_isDocumentCanSave is unverified
var modified = typeof Api.isDocumentModified === "function" ? Api.isDocumentModified() : false;
var canSave = typeof Api.asc_isDocumentCanSave === "function" ? Api.asc_isDocumentCanSave() : false;
return { modified: modified, canSave: canSave };
```

## Not implemented in R7

Checked by live calls on 24.11.2026; the note is labelled build 2026.3.1:

- **Freeze panes:** `ws.GetFreezePanes()` is `undefined`; there is no `ApiFreezePanes` object.
- **Pivot tables:** `ws.CreatePivotTable` is `undefined`; there are no global `ApiPivotTable`, `ApiPivotField`, `ApiPivotItem` or `ApiPivotLayout` constructors.

The note records build **2026.3.1** in its title and status 24.11.2026. Re-check on other builds; they may be added later.

In a plugin, check for them and tell the user to use the editor UI (or skip the step); do not call into the ONLYOFFICE-only classes.

## Macros

`Api.pluginMethod_GetMacros()` is not in the R7 docs but exists in the build. It returns a **JSON string**:

```json
{"macrosArray":[{"name":"Макрос 1","value":"..."}]}
```

Parse it with `JSON.parse` and read `macrosArray` (each item has `name` and `value`). The `Api` in a macro and in `callCommand` is the same API.

## Verified public methods in R7 Tables

These were called in the test document (November–December 2026, test bridge; build not recorded for every run) and behaved as described. Class names are shared with ONLYOFFICE; the R7 docs pages give argument lists.

- **Sheet (`ApiWorksheet`):** `GetName`, `SetName`, `GetIndex`, `GetVisible`/`SetVisible`, `SetActive`, `Move(index)`, `Delete` (returns `undefined`), `GetActiveCell`, `GetSelection`, `GetUsedRange`, `GetCells`, `GetRows` (whole sheet), `GetRange`, `GetRangeByNumber`, `GetDefName(name)` (returns an object even when the name is missing), `FormatAsTable(range)`, `SetHyperlink(range, address, subAddress, screenTip, text)` - the first argument is a range **string**; ONLYOFFICE documents the same string argument for `SetHyperlink`, so this is not an R7 difference, `SetDisplayGridlines`, `SetDisplayHeadings`, `GetPrintGridlines`/`SetPrintGridlines`, `GetPrintHeadings`/`SetPrintHeadings`, margins `Get/Set` (`Top`, `Bottom`, `Left`, `Right`), `GetPageOrientation` (`xlPortrait`), `AddChart`, `AddImage` (URL loaded from the internet), `AddShape`, `AddWordArt`, `AddOleObject`, `GetAllCharts`, `GetAllShapes`, `GetAllImages`, `GetAllOleObjects`, `GetAllDrawings` (all drawings: shapes, charts, images, OLE), `GetComments`.
- **Range (`ApiRange`):** `GetValue`, `GetValue2`, `GetText`, `GetAddress(rowAbs, colAbs, refStyle, external, sheetName)`, `GetNumberFormat`/`SetNumberFormat`, `GetFillColor` (`R*65536 + G*256 + B`, or the string `"No Fill"`), `GetWrapText`/`SetWrap`, `GetRowHeight`/`SetRowHeight`, `GetColumnWidth`/`SetColumnWidth`, `GetOrientation`/`SetOrientation`, `SetAlignHorizontal`, `SetAlignVertical`, `SetBorders("Top", "Thick", color)` (also `Bottom`; `Thin`), `SetStrikeout`, `GetRow`, `GetCol`, `GetCount`, `GetRows`, `GetCols` (range-level works), `GetCells`, `GetWorksheet`, `GetComment`, `AddComment(text)`, `Find(text)` (returns a range or `null`), `Replace(old, new)`, `Clear`, `Delete("Up"|"Left")`, `Insert("Down"|"Right")`, `Copy(targetRange)`, `Merge(bAcross)`, `UnMerge`, `AutoFit(bIsRows, bIsCols)`, `Select`, `End("xlDown"|"xlRight")`, `ForEach(callback)` (callback receives a cell); `GetCharacters`, `GetClassType`.
- **Characters, comments, names:** `ApiCharacters` `GetText`, `SetText`, `Insert`, `Delete`, `GetFont`, `GetCaption`, `GetCount`, `GetParent`; `ApiComment` `GetText`, `Delete`, `GetClassType`; `ApiName` `GetName`, `SetName`.
- **Colours and fills:** `Api.CreateRGBColor`, `CreateColorFromRGB`, `CreateColorByName`, `CreatePresetColor`, `CreateSchemeColor`, `CreateNoFill` (the way to remove a fill: `SetFillColor(null)` fails), `CreatePatternFill`, `CreateBlipFill`, `CreateLinearGradientFill`, `CreateRadialGradientFill`, `CreateGradientStop`, `CreateStroke`, `ApiFill.ToJSON`. For `CreateSolidFill` in Tables use `CreateRGBColor` (not `CreateColorFromRGB`).
- **Paragraphs and text:** `ApiParagraph` `AddText`, `AddElement`, `AddLineBreak`, `AddTabStop`, `Delete`, `GetText` (not in the R7 docs, present in the build), `GetElement`, `GetElementsCount`, `GetLastRunWithText`, `GetNext`, `GetPrevious`, `GetParaPr`, `GetTextPr`, `GetJc`, `GetIndLeft`/`SetIndLeft`, `GetIndRight`/`SetIndRight`, `GetIndFirstLine`/`SetIndFirstLine`, `GetSpacingAfter`/`SetSpacingAfter`, `GetSpacingLineRule`/`GetSpacingLineValue`, `SetSpacingBefore`, `SetSpacing`, `SetSpacingLine`, `SetBold`, `SetItalic`, `SetUnderline`, `SetColor`, `SetFontFamily`, `SetFontSize`, `SetCaps`, `SetSmallCaps`, `SetStrikeout`, `SetDoubleStrikeout`, `Push`, `RemoveElement`, `RemoveAllElements`, `Last`; `ApiParaPr` (`Get/Set` `Jc`, `IndLeft`, `IndRight`, `IndFirstLine`, `SpacingAfter`, `GetSpacingLineRule`/`GetSpacingLineValue`, `SetSpacingBefore`, `SetSpacingLine`, `SetBullet`, `SetTabs`); `ApiRun` and `ApiTextPr` (`SetBold`, `SetItalic`, `SetUnderline`, `SetColor`, `SetFontFamily`, `SetFontSize`, `SetStrikeout`, `SetDoubleStrikeout`, `SetCaps`, `SetSmallCaps`, `SetVertAlign`, `SetLanguage`, `SetFill`, `SetOutLine`, `SetTextFill`, `SetPosition`, `SetSpacing`, `SetStyle`, `SetHighlight` on run); `ApiDocumentContent` (`Push`, `GetElement`, `GetElementsCount`, `RemoveElement`, `GetAllParagraphs`); `Api.CreateNumbering`, `CreateBullet`, `CreateParagraph`, `CreateRun`, `CreateTextPr`.
  - **R7 difference:** `ApiTextPr` has setters only - no getters (`GetBold`, `GetItalic`, `GetFontSize` are not functions). `ApiRange.GetStrikeout` is absent. `GetText` of a paragraph can include text from neighbouring runs.
- **Fonts:** `ApiFont` `GetName`, `GetSize`, `GetColor`, `GetUnderline`, `GetParent`, `SetName`, `SetSize`, `SetBold`, `SetItalic`, `SetColor`, `SetUnderline`, `SetStrikethrough`, `SetSubscript`, `SetSuperscript`.
- **Drawings, charts, shapes, images, OLE:** `ApiDrawing`/`ApiImage`/`ApiShape`/`ApiOleObject` position and size (`GetWidth`, `GetHeight`, `SetPosition`, `SetSize`, `GetLockValue`), `ApiShape` `GetContent` (same object as `GetDocContent` at runtime), `SetVerticalTextAlign`; `ApiChart` axis, title, legend, series, gridline, data-label and marker setters (note the R7 spelling `Lables`, e.g. `SetHorAxisLablesFontSize`, and `SetAxieNumFormat`); `ApiAreas.GetCount` (1 for an ordinary range) and `GetParent` (a range object).
- **Serialisation:** `ApiParagraph.ToJSON()` returns a JSON string with `pPr`/`rPr`; `ApiFill.ToJSON()` returns JSON (tested on `NoFill`). No other tested class has `ToJSON` at runtime.

## Internal and undocumented R7 APIs

These are **not public API**. They are listed so you recognise them, not as something a shipped plugin should call. Use public methods first. If an internal is the only way, feature-detect it and wrap it in `try/catch`.

- **`ws.worksheet`** - the internal sheet model behind `ApiWorksheet`: `getCell3(row, col)` (0-based, returns an internal range with `getValue`, `setValue`, `getFormula`, `getFill`, `getFont`, `setFill`, `setFont`), `getCell2(addressString)`, `getCell(modelRange)` (needs an object with `getRow0`/`getCol0`), `getColData(col)`, `getCFRuleById(id)` (returns `{val, index}` or `null`), `setCFRule`, `changeCFRule`, `deleteCFRule`, `aConditionalFormattingRules`, `hiddenManager` (`getHiddenRowsCount`, `getHiddenColsCount`). A plugin should use `ApiWorksheet`/`ApiRange` instead.
- **Conditional formatting:** there is no public Builder API for conditional formatting. Existing rules are reached through `ws.worksheet.aConditionalFormattingRules` or `ws.worksheet.getCFRuleById(id)`; rule elements may be `new AscCommonExcel.CFormulaCF()` (`asc_getText`, `asc_setText`, `getFormulaStr`, `getFormula`, `clone`). **Do not create an empty `AscCommonExcel.CConditionalFormattingRule` and pass it to `setCFRule` - the document hung in testing.** Clone an existing valid rule, assign a new `id` explicitly, and do not serialise or walk a rule recursively (cycles hang). Conditional-format formulas may be localised (Russian function names, `;` separator).
- **Model colours, fills, fonts:** `AscCommonExcel.createRgbColor(r, g, b)` (with `getR`, `getG`, `getB`, `getHash`, `clone`), `new AscCommonExcel.Fill()` (`fromColor`, `clone`), `new AscCommonExcel.PatternFill()`, `new AscCommonExcel.Font()` (`setName`, `clone`), reached via `range.range.getFill()`, `range.range.getFont()`, `range.range.getFormula()`, `range.range.clone()`; `getIndexNumber()` returned `undefined` in testing. Use `Api.CreateRGBColor`, `ApiRange.SetFillColor`, `ApiRange.SetFontName` and `ApiFont` instead.
- **`getHash()` is version-dependent.** `createRgbColor(10,20,30).getHash()` returned the number `660510`, a fill hash looked like `"18;660510;660510|"`, an empty font hash contained `null`. Do not compare or persist these strings across builds; compare RGB components or public values.
- **Recursive walks hang.** `JSON.stringify` on a rule, a column-data object or an internal cell can loop through cyclic references. Read fields you need; never traverse aimlessly.
- `Api.asc_*` members (`asc_GetCalcSettings`, `asc_UpdateCalcSettings`, `asc_calculate`, `asc_isDocumentModified`) are implemented by the R7 interface itself and are not in the public docs; these were called and worked from commands in the tested builds (30.12.2026). **Tested vs confirmed only:** `asc_isDocumentCanSave` is not tested at all — retained notes contain no `typeof` check result and no documentation source; it appears only as example/guidance text (`tmp/Tested/Api.asc_Save.md` line 28-29, `tmp/Tested/Api.asc_isDocumentModified.md` line 35), so neither its existence nor its callability is verified. Feature-detect it with `typeof` and re-verify before relying on it. `asc_Save` is in the same category, and stronger: only its existence (`typeof Api.asc_Save === "function"`) was confirmed, it was deliberately not called (harness rule `live-library` 6.2), so it is not verified callable — never call it from a plugin. Presence and signatures of `asc_*` members can change between builds.

## Checklist for a plugin that runs in R7

1. Feature-detect each method inside the command (`typeof`); fall back or report the step skipped.
2. Do not reference `Asc.c_oAsc*` constants inside `callCommand`; use numbers or pass values through `Asc.scope`.
3. Never call `Api.Save()` / `Api.asc_Save()` to persist from a plugin; rely on autosave/user save and report state with the `isDocumentModified` checks. `Api.Save()` was exercised once in the test bridge and saved the file; `Api.asc_Save()` was not called (harness rule `live-library` 6.2: a direct call blocks the document — per harness, not observed in our tests), so treat both as off-limits for plugins.
4. Use `Api.RecalculateAllFormulas()` when a formula result is needed in the same command; `asc_calculate` updates later.
5. Use public `Api` methods for colours, fills, fonts and conditional formatting where they exist; treat `worksheet`, `AscCommonExcel` and hash strings as unsupported internals.
6. Check `ws.GetFreezePanes`/pivot methods before use and degrade gracefully when they are missing.
