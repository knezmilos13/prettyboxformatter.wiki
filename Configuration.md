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
| charsPerLine | 80 | Number of characters to show per line. If `wrapContent` is set to `true`, this represents only the maximum possible width of the box. If `wrapContent` is set to `false`, this represents the fixed width of the box. <br/>Note: both the horizontal padding and margin are included in the `charsPerLine` value. |
| closeOnTheLeft | true | If set to `true`, the box will be closed on the left side.<br/>If set to `false`, the left side of the box will be left open. |
| closeOnTheRight | true | If set to `true`, the box will be closed on the right side.<br/>If set to `false`, the right side of the box will be left open.<br/>Note: many "monospaced" fonts are not fully monospaced so closed boxes might not work properly (i.e. the lengths of the lines won't be the same). In that case you should set this value to `false`. |
| horizontalMargin | 0 | Sets the number of spaces between the box left/right sides and the surrounding elements (e.g. line start, other boxes). Is part of the box width, e.g. a closed box with edges 1 space wide, horizontal margin of 10, and width of 40 would have 18 spaces left for content. |
| horizontalPadding | 1 | Sets the number of spaces between the text and the left/right sides of the box. Is part of the box width, e.g. a closed box with edges 1 space wide, horizontal padding of 10, and width of 40 would have 18 spaces left for content. |
| prefixEveryPrintWithNewline | false | Add a newline before every box. This helps with loggers that add tags and other stuff before every printout which splits the first line of the box (example: Logcat in Android). |
| wrapContent | true | If set to `true`, the box will take the minimum width needed to show all content without splitting lines, if possible. The box will not be wider than charsPerLine.<br/>If set to `false`, the box will have a fixed width of `charsPerLine` |
| verticalMargin | 0 | Sets the number of newlines before and after the box is drawn. |
| verticalPadding | 0 | Sets the number of newlines between the text and the top/bottom sides of the box. |

When setting the instance-level configuration, if the resulting configuration is not valid, previous configuration (or default configuration, if none was set previously) will not be changed and a warning message will be output with all future printing calls. Similarly, when setting the per-call configuration, if the resulting configuration is not valid, the instance-level configuration will be used, and a warning message will be output with that single call.