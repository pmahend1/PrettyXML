# Change Log

## Stable

### 7.2.1: 27-Dec-2026

- Fixed non-ASCII characters being corrupted while formatting on Windows systems that don't use UTF-8 as the console encoding.
- Updated XmlFormatter engine to v3.1.4.
- Package updates.

### 7.2.0: 27-Sep-2026

- Fixed [Preserve New Lines](README.md#preserve-new-lines) dropping blank lines between elements since 6.9.0. Several blank lines in a row are kept as one.
- Fixed `>` in attribute values being written as `&gt;` since 6.9.0, which broke SAPUI5 bindings such as `{i18n>LabelText}` ([#131](https://github.com/pmahend1/PrettyXML/issues/131)).
- Fixed indentation in elements that mix text and markup, and comments, CDATA and processing instructions sometimes landing at the left margin.
- Fixed stray indent spaces on blank lines inside text.
- Fixed `xml:space="preserve"` content being reflowed.
- Fixed Minimize adding an XML declaration while [Add Xml Declaration If Missing](README.md#add-xml-declaration-if-missing) is off.
- Format Selection now matches Format Document for mixed text and markup, blank lines and comments.
- Updated XmlFormatter engine to v3.1.3.

### 7.1.0: 20-Sep-2026

- Format Selection now indents the way the editor does - one tab per level in a tab-indented document, spaces otherwise - instead of always writing spaces. The width of a space indent is still [Indent Space Length](README.md#settings), so a selection matches what Format Document would have produced; continuation lines of a wrapped attribute list are aligned with spaces after the indent, because a column inside a tag cannot be written in tabs.
- Format Selection now indents the whole selection from the indentation of its first line, so a selection taken from deep inside a document keeps the depth it sits at. Previously the starting depth was guessed from the selected text and a selection that began at a tag was formatted flush against the left margin.
- Format Selection now applies settings it used to ignore: [Attributes In Newline Threshold](README.md#attributes-in-newline-threshold), Position First Attribute On Same Line, Position All Attributes On First Line together with its [exception list](README.md#wild-carded-exceptions-for-position-all-attributes-on-first-line), [Add Empty Line Between Elements](README.md#add-empty-line-between-elements), [Preserve Comment Line Placement](README.md#preserve-comment-placement), Allow Single Quote In Attribute Value, and Add Space Before End Of XML Declaration.
- Adding an XML declaration, rewriting an empty element as self-closing, and escaping whitespace unicodes in attribute values are deliberately not applied to a selection - each of those settings now says so in its own description.
- Format Selection now keeps an element with no content, or with a single line of text or CDATA in it, on one line with its tags, and leaves that text as written.
- Format Selection now keeps the content of an element carrying `xml:space="preserve"` exactly as written, when that element is inside the selection.
- Fixed Format Selection reading a `>` character inside an attribute value as the end of the tag, which mis-parsed everything after it. `<a b="x>y"/>` now formats correctly.
- Fixed Format Selection indenting every line after a self-closing tag written with spaces before its closing bracket, such as `<a /  >`, one level too deep.
- Fixed Format Selection closing the innermost element on any end tag, so `</b>` in a selection now closes the `b` it names, and an end tag naming nothing the selection opened is left where it is instead of shifting the lines after it.
- Fixed Format Selection deleting a non-breaking space, or any other non-XML whitespace character, that stood alone between two elements or ended a selection that began in the middle of a tag.
- Fixed Format Selection trimming and escaping inside a tag the selection cut through; those characters are now left exactly as they are.
- Fixed Format Selection breaking an element that mixes text and markup onto one line per token. `<p>some <b>bold</b> text</p>` now stays on one line, and elsewhere the markup that a run of text joins together stays together, so re-formatting an already formatted selection no longer reflows it.
- Fixed Format Selection emitting text that spans several lines as a single long line still carrying its original indentation. Each line is now re-indented to the depth its element sits at.

### 7.0.0: 6-Sep-2026

- Formatting time now grows in line with document size instead of ballooning on large files - a 9 MB document formats around 10 times faster than before.
- Added [Escape Invisible Non-ASCII Characters](README.md#escape-invisible-non-ascii-characters) setting, which writes characters that draw nothing, such as non-breaking and zero-width spaces, as `&#x...;` references.
- Fixed formatting an already formatted document changing it again.
- Fixed `allowSingleQuoteInAttributeValue` leaving an apostrophe unescaped inside a double quoted attribute value.
- Fixed [Preserve Comment Placement](README.md#preserve-comment-placement) having no effect unless [Preserve New Lines](README.md#preserve-new-lines) was also enabled.
- Updated XmlFormatter engine to v3.0.0.

### 6.9.1: 28-Aug-2026

- Fixed non-ASCII characters (umlauts, accents, CJK, emoji) being escaped to numeric character references such as `&#xFC;` while formatting ([#216](https://github.com/pmahend1/PrettyXML/issues/216)).
- Numeric character references in the source now resolve to the characters they denote — `&#160;` becomes a literal non-breaking space. 6.9.0 re-escaped these on output as `&#xA0;`; it also re-escaped every other non-ASCII character, which is the cause of [#216](https://github.com/pmahend1/PrettyXML/issues/216). Whitespace unicodes in attribute values (`&#9;`, `&#10;`, `&#xD;`) still stay escaped under `allowWhiteSpaceUnicodesInAttributeValues`, since XML attribute-value normalization would otherwise destroy them ([#211](https://github.com/pmahend1/PrettyXML/issues/211)).
- Updated XmlFormatter engine to v2.3.1.

### 6.9.0: 19-Aug-2026

- Fixed Unicode multi-byte surrogate pair character corruption (#208,#211).
- Fixed inline element whitespace retention for elements like `<xsl:text> </xsl:text>` (#209).
- Updated XmlFormatter engine to v2.3.0.

### 6.8.0: 4-Apr-2026

- Package updates.

### 6.7.0: 24-Jan-2026

- Added [Preserve Comment Line Placement](README.md#preserve-comment-placement) setting.
- Package updates.

### 6.6.0: 25-Dec-2025

- Added [Preserve New Lines](README.md#preserve-new-lines) setting.

### 6.5.0: 25-Dec-2025

- Changed dotnet dependency from Dotnet 8 to Dotnet 10.
- Package updates.

### 6.4.1: 06-Oct-2025

- Fixed a bug where [format on save was triggered even though PrettyXML was not set as default formatter for a language ID.](https://github.com/pmahend1/PrettyXML/issues/196)

### 6.4.0: 03-Oct-2025

- Added support for `xsl` and `xslt` file types.
- Package updates.

### 6.3.1: 24-Sep-2025

- Fixed an issue where XML declaration setting was not being applied.
- Code cleanup.

### 6.3.0: 22-Sep-2025

- Added setting to add XML declaration if missing.
- Package updates.

### 6.2.0: 18-Jul-2025

- Package updates.

### 6.1.0: 21-May-2025

- Fixed processing instruction not formatting correctly.
- Package updates.
- Added sponsor link.

### 6.0.0: 10-Apr-2025

- Added format selection feature - **Beta**.
  ![Format Selection](./images/FormatSelection.png)
- Package updates.

### 5.3.0: 20-Feb-2025

- Added feature [Add empty line between elements if elements count is greater than 2](https://github.com/pmahend1/PrettyXML/issues/172)
- Package updates to latest.

### 5.2.0: 26-Dec-2024

- Added feature [Allow the user to specify which elements have attributes on separate lines](https://github.com/pmahend1/PrettyXML/issues/162)
- Package updates to latest.

### 5.1.0: 29-Nov-2024

- Fixes [Formatting doesn't seem to work when using with .xaml files.](https://github.com/pmahend1/PrettyXML/issues/167)
- Yarn upgrades to latest.
  
### 5.0.3: 01-Sep-2024

- Yarn upgrades.
- Fixes [Regular Expression Denial of Service (ReDoS) in micromatch](https://nvd.nist.gov/vuln/detail/CVE-2024-4067)

### 5.0.1/5.0.2: 18-Jun-2024

- Yarn upgrades.
- Fixes [braces vulnerability](https://github.com/advisories/GHSA-grv7-fg5c-xmjg)

### 5.0.0: 11-May-2024

- Updated Dotnet dependency to version 8.

### 4.5.1: 16-Apr-2024

- Yarn upgrades.
- Fixed shield.io badges for open-vsx.

### 4.5.0: 5-Apr-2024

- Yarn upgrades.
- Added funding info on repository.

### 4.4.1: 25-Feb-2024

- **Attributes In Newline Threshold** setting information added.

### 4.4.0: 25-Feb-2024

- **Attributes In Newline Threshold** setting added.

### 4.3.0: 23-Feb-2024

- Fixed some CDATA and text formatting.
- Yarn upgrades.

### 4.2.0: 04-Feb-2024

- Added setting `addSpaceBeforeEndOfXmlDeclaration`

### 4.1.3: 03-Feb-2024

- Fix for [#141: Some comments are lost after format](https://github.com/pmahend1/PrettyXML/issues/141).

### 4.1.2: 03-Feb-2024

- Fixes [#139: "Position All Attributes On First Line" not work](https://github.com/pmahend1/PrettyXML/issues/139)

### 4.1.1: 01-Feb-2024

- Fixes [#137: Apple Plist/MobileConfig files create error after first format](https://github.com/pmahend1/PrettyXML/issues/137).
- Yarn upgrades.

### 4.1.0: 31-Jan-2024

- Added [`AXAML`](https://docs.avaloniaui.net/docs/basics/user-interface/introduction-to-xaml) support for Avalonia.

### 4.0.0: 31-Jan-2024

- Removed Newtonsoft.Json dependency.
- Yarn upgrades.
- Fixed an issue where errors where not shown to users.

### 3.8.0: 21-Dec-2023

- Yarn upgrades
- Added option to unescape `>` character in attribute values.

### 3.7.0: 10-Nov-2023

- Yarn upgrades.
- Review prompt won't show for the very first time.

### 3.6.0: 20-Sep-2023

- Yarn upgrades.

### 3.5.0: 30-Jul-2023

- Yarn upgrades.
- Updated ReadMe to reflect latest settings.

### 3.4.0: 11-Jul-2023

- Added setting to preserve whitespaces in comments.
- Yarn upgrades.

### 3.3.0: 18-May-2023

- Implemented optional logger.
- Yarn upgrades.

### 3.2.0: 18-Apr-2023

- Yarn upgrades.

### 3.1.0: 15-Mar-2023

- Yarn upgrades.

### 3.0.1: 19-Dec-2022

- Updated Settings screenshot.
- Fixed shields.io badges.
- YARN upgrades.
- pullrequest.yml checks if changelog and package.json have changed.  

### 3.0.0: 19-Oct-2022

- Added Setting [**Position All Attributes On First Line**](https://github.com/pmahend1/PrettyXML/issues/104).
- Removed [deprecated `set-output`](https://github.blog/changelog/2022-10-11-github-actions-deprecating-save-state-and-set-output-commands/) from GitHub actions.  

### 2.4.0: 16-Oct-2022

- Added ESBuild.
- Yarn upgrades.

### 2.3.0: 20-Sep-2022

- Yarn upgrades.

### 2.2.0: 07-Aug-2022

- Yarn upgrades.

### 2.1.0: 13-Jul-2022

- Yarn upgrades.

### 2.0.1: 20-Jun-2022

- Updated ReadMe badges.
- Yarn upgrades.

### 2.0.0 : 17-Jun-2022

- Dependency updated to .Net 6
- Position First Attribute On Same Line setting added. Default is `True`.  
    `False` keeps all attributes on new lines.
- Some notification service clean up.

### 1.6.1: 18-Apr-2022

- Added `Don't show again` for review extension prompt since some people got annoyed being asked once in 15-30 days.

### 1.6.0: 18-Apr-2022

- Removed Electron-Edge-JS dependency.
- Added missing SVG support.

### 1.5.3: 04-Apr-2022

- Module did not self-register error work-around added for electron-edge-js.

### 1.5.2: 01-Apr-2022

- Fixed bug with Electron-Edge-JS module.

### 1.5.1: 27-Mar-2022

- Fixed bug in release notes URL.

### 1.5.0: 27-Mar-2022

- Yarn security upgrades.

### 1.4.0: 29-Jan-2022

- Yarn security upgrades.

### 1.3.4: 27-Dec-2021

- Fix for infinite formatting progress on errored XML file. [#88](https://github.com/pmahend1/PrettyXML/issues/88)

### 1.3.3: 23-Dec-2021

- Missing release notes not displaying bugfix.

### 1.3.2: 23-Dec-2021

- Missing release notes text added.

### 1.3.1: 22-Dec-2021

- Fixed a bug where release notes information pop up isn't displaying.

### 1.3.0: 19-Dec-2021

- Added review prompt
- Fixed issue with what's new dialog logic.
- Yarn upgrades.

### 1.2.1: 6-Dec-2021

- Yarn upgrades.

### 1.2.0: 3-Oct-2021

- New logo added.

### 1.1.2 : 3-Oct-2021

- Fixed a bug where progress bar was not dismissing if there was a formatting error.

### 1.1.0 : 18-Sep-2021

- Linux support added
- Command line mode added internally as back-up in case electron-edge-js binary issue for NodeJs version.

### 1.0.2 : 12-Sep-2021

- Fixed _on save_ which was running after the document save.

### 1.0.1 : 10-Sep-2021

- Fixed a bug where _on save_ was triggering formatting command for non-xml documents .

### 1.0.0 : 9-Sep-2021

- Document formatting provider added.🆕

## Preview

### 0.11.0 : 8-Aug-2021

- Electron 13.1.7 specific build.

### 0.10.0 : 31-Jul-2021

- Added setting `prettyxml.settings.allowWhiteSpaceUnicodesInAttributeValues`
- Updated **Readme.md**.

### 0.9.0 : 30-Jul-2021

- Added settings :
  - `prettyxml.settings.allowSingleQuoteInAttributeValue`
  - `prettyxml.settings.addSpaceBeforeSelfClosingTag`
  - `prettyxml.settings.wrapCommentTextWithSpaces`
- Updated **Readme.md**.

### 0.8.1

- Fix for [#66:The edge module has not been pre-compiled for node.js version v14.16.0](https://github.com/pmahend1/PrettyXML/issues/66)

### 0.7.3

- Yarn security updates

### 0.7.2

- Fixed XML value escape issue [#61: "&amp" in attributes are reformatted as "&"](https://github.com/pmahend1/PrettyXML/issues/61)

### 0.7.1

- Electron-edge-js updated for NodeJs 12.18.3/Electron 11.2.1
- Fixes [Issue#55: The edge module has not been pre-compiled for node.js version v12.18.3](https://github.com/pmahend1/PrettyXML/issues/55)

### 0.6.0

- New Feature **Format On Save** added.

### 0.5.4

- Yarn upgrade.
- Updated banner color and theme.

### 0.5.3

Typo fix in CI.

### 0.5.2

Updated ReadMe with VSCodium and OpenVsx.

### 0.5.1

Small fix to CI.

### 0.5.0

Publish extension to [Open VSX](https://open-vsx.org/extension/PrateekMahendrakar/prettyxml) for [VSCodium](https://vscodium.com/) as well.

### 0.4.4

Added reference to [PrettyXML.VSMac](https://github.com/pmahend1/PrettyXML.VSMac) in ReadMe.

### 0.4.3

Fixes [Issue 39](https://github.com/pmahend1/PrettyXML/issues/39)

### 0.4.2

Added CIs for PR version check and extension deployment.

### 0.3.0

Added **PrettyXML: Minimize** command.

### 0.2.2

- Updated packages
- Fixes [Issue#20:Issue in formatting tag with no attributes and no childs but has separate end tag](https://github.com/pmahend1/PrettyXML/issues/20)

### 0.2.1

Updated default for `prettyxml.settings.useSelfClosingTag` to `true`.

### 0.2.0

Added Settings

- Indent Space Length.
- Use Single Quotes.
- Use Self Closing Tags.

### 0.1.8

Fixed Mac native node bindings not found issue.

### 0.1.5

Notification progress bar while formatting.

### 0.1.2

Reverted 0.1.0 & 0.1.1 changes

### 0.1.0 - 0.1.1 - Discontinued

~~Webpacked extension.
Discontinued due to electron-edge-js native binaries linking issue~~

### 0.0.10

Changed keybinding to **Cmd+K L** for Mac and **Control+K L** for other platforms.

**Fixes:**

- [This extension stop native ctrl+p in vscode #7](https://github.com/pmahend1/PrettyXML/issues/7)

### 0.0.8 & 0.0.9

Fixes [Issue 4- Rewrite &amp; to & (Which break legal xml format)](https://github.com/pmahend1/PrettyXML/issues/4)

### 0.0.7

Initial release 0.0.7
