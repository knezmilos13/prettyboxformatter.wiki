## Configuration

You can pass a `PrettyBoxConfiguration` instance while instantiating a `PrettyBoxFormatter`:
```
PrettyBoxFormatter pbFormatter = new PrettyBoxFormatter(
    new PrettyBoxConfiguration.Builder()
        .setCharsPerLine(32)
        .setWrapContent(false)
        .build()
);
```

Settings that were not specified will use default values. Alternatively, you can set/change a 
`PrettyBoxConfiguration` instance later using `setConfiguration` method.

You can also pass a `PrettyBoxConfiguration` instance with every call to `format` method. The 
settings provided in this way will be used only for that one call. Global configuration will be used
for settings that were not provided in the instance passed with a call to `format`.

| Setting | Meaning |
| --- |--- |
| prefixEveryPrintWithNewline | Add a newline before every box. This helps with loggers that add tags and other stuff before every printout which splits the first line of the box (example: Logcat in Android). |
| charsPerLine | Number of characters to show per line. If `wrapContent` is set to `true`, this represents only the maximum possible width of the box. If `wrapContent` is set to `false`, this represents the fixed width of the box. <br/>Note: both the horizontal padding and margin are included in the `charsPerLine` value.   |
| wrapContent | If set to `true`, the box will take the minimum width needed to show all content without splitting lines, if possible. The box will not be wider than charsPerLine.<br/>If set to `false`, the box will have a fixed width of `charsPerLine` |
| closeOnTheLeft | If set to `true`, the box will be closed on the left side.<br/>If set to `false`, the left side of the box will be left open. |
| closeOnTheRight | If set to `true`, the box will be closed on the right side.<br/>If set to `false`, the right side of the box will be left open.<br/>Note: many "monospaced" fonts are not fully monospaced so closed boxes might not work properly (i.e. the lengths of the lines won't be the same). In that case you should set this value to `false`. |
| horizontalPadding | Sets the number of spaces between the text and the left/right sides of the box. Is part of the box width, e.g. a closed box with edges 1 space wide, horizontal padding of 10, and width of 40 would have 18 spaces left for content. |
| verticalPadding | Sets the number of newlines between the text and the top/bottom sides of the box. |
| horizontalMargin | Sets the number of spaces between the box left/right sides and the surrounding elements (e.g. line start, other boxes). Is part of the box width, e.g. a closed box with edges 1 space wide, horizontal margin of 10, and width of 40 would have 18 spaces left for content. |
| verticalMargin| Sets the number of newlines before and after the box is drawn. |

When setting the instance-level configuration, if the resulting configuration is not valid, previous configuration (or default configuration, if non was set previously) will not be changed and a warning message will be output with all future printing calls. Similarly, when setting the per-call configuration, if the resulting configuration is not valid, the instance-level configuration will be used, and a warning message will be output with that single call.