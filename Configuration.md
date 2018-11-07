## Configuration

To set an **instance-level** configuration, you can pass a `PrettyBoxConfiguration` isntance while instantiating a `PrettyBoxFormatter`:
```
PrettyBoxFormatter pbFormatter = new PrettyBoxFormatter(
    new PrettyBoxConfiguration.Builder()
        .setCharsPerLine(32)
        .setWrapContent(false)
        .build()
);
```

Settings that were not specified by your config. object will use hardcoded default values. Alternatively, you can set/change a `PrettyBoxConfiguration` instance later using the `setConfiguration` method.

You can also use a **per-call** configuration by passing a `PrettyBoxConfiguration` instance with every call to `format` method. Instance-level configuration will be used for settings that were not provided in the per-call configration instance.

| Setting | Default | Meaning |
| --- | --- | --- |
| borderLeft | true | Draw left border of the box. |
| borderRight | true | Draw right border of the box.<br/>Note: many "monospaced" fonts are not fully monospaced so closed boxes might not look propely aligned. Setting this value to `false` removes the need for the right side of the box to be aligned, so it's a reasonable setting for viewing with problematic fonts. |
| borderTop | true | Draw top border of the box. |
| borderBottom | true | Draw bottom border of the box. |
| borderLineType | LINE | `LineType` that will be used to draw box borders. Alias for `lineLevels[0]`. See also `innerLineType` and `lineLevels`. |
| charsPerLine | 80 | Number of characters to show per line. If `wrapContent` is set to `true`, this represents only the maximum possible width of the box. If `wrapContent` is set to `false`, this represents the fixed width of the box. <br/>Note: both the horizontal padding and margin are included in the `charsPerLine` value. |
| footerMetadata | null | See `headerMetadata`. |
| headerMetadata | null | Specifies data that will be added to a header. Useful when using per-instance configuration. Multiple metadata instances can be specified using the `BoxMetadata` enum:<br/><ul><li>SHORT_CLASS_NAME</li><li>FULL_CLASS_NAME</li><li>CURRENT_TIME</li><li>TIMESTAMP_SECONDS</li><li>TIMESTAMP_MILLIS</li><li>IDENTITY_HASHCODE</li></ul> |
| innerLineType | DASH_TRIPLE | `LineType` that will be used to draw inner lines (i.e. separators). Alias for `lineLevels[1]`. See also `borderLineType` and `lineLevels`. |
| lineLevels | null | List of `LineType` instances that define different "levels" of lines that will be used to draw boxes. `borderLineType` setting is an alias for `lineLevels[0]`, while `innerLineType` is an alias for `lineLevels[1]`. See [inner lines & linesets](https://github.com/knezmilos13/prettyboxformatter/wiki/Format-method#inner-lines--linesets). |
| marginLeft | 0 | Number of spaces to the left of the box. Is part of the box width. |
| marginRight | 0 | Number of spaces to the right of the box. Is part of the box width. |
| marginTop | 0 | Number of newlines before the box is drawn. |
| marginBottom | 0 | Number of newlines after the box is drawn. |
| paddingLeft | 1 | Number of spaces between the text and the left side of the box. Is part of the box width. |
| paddingRight | 1 | Number of spaces between the text and the right side of the box. Is part of the box width. |
| paddingTop | 0 | Number of newlines betwen the text and the top side of the box. |
| paddingBottom | 0 | Number of newlines betwen the text and the bottom side of the box. |
| prefixEveryPrintWithNewline | false | Add a newline before every box. This helps with loggers that add tags and other stuff before every printout which splits the first line of the box (example: Logcat in Android). |
| wrapContent | true | If set to `true`, the box will take the minimum width needed to show all content without splitting lines, if possible. The box will not be wider than charsPerLine.<br/>If set to `false`, the box will have a fixed width of `charsPerLine` |

Borders, padding and margin can be set with shorthand values for `horizontalBorders`, `verticalBorders`, `borders`, `horizontalPadding`, `verticalPadding`, `padding`, `horizontalMargin`, `verticalMargin`, and `margin`.

When setting the instance-level configuration, if the resulting configuration is not valid, previous configuration (or default configuration, if none was set previously) will not be changed and a warning message will be output with all future printing calls. Similarly, when setting the per-call configuration, if the resulting configuration is not valid, the instance-level configuration will be used, and a warning message will be output with that single call.