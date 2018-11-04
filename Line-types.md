You can use different line types for borders and inner lines. For example, you can set the line types in the instance-level configuration:
````
pbFormatter = new PrettyBoxFormatter(
                new PrettyBoxConfiguration.Builder()
                        .setBorderLineType(LineType.LINE_DOUBLE)
                        .setInnerLineType(LineType.LINE_DOUBLE)
                        .build());
String result = pbFormatter.format(stuff);
````

There is a number of predefined `LineType` instances that you can use, shown in the table below. They will look different depending on the font used (see also [[Font problems]]). The screenshots below use the Source Code Pro font, where not stated differently.

| Instance| Screenshot |
| --- | --- |
| SPACE | <img src="https://github.com/knezmilos13/prettyboxformatter/blob/master/doc/line_type_space.png"> |
| LINE | <img src="https://github.com/knezmilos13/prettyboxformatter/blob/master/doc/line_type_line.png"> |
| LINE_THICK | <img src="https://github.com/knezmilos13/prettyboxformatter/blob/master/doc/line_type_line_thick.png"> |
| LINE_THICK | <img src="https://github.com/knezmilos13/prettyboxformatter/blob/master/doc/line_type_line_thick.png"> |
| LINE_THICK | <img src="https://github.com/knezmilos13/prettyboxformatter/blob/master/doc/line_type_line_thick.png"> |
| LINE_THICK | <img src="https://github.com/knezmilos13/prettyboxformatter/blob/master/doc/line_type_line_thick.png"> |
| LINE_THICK | <img src="https://github.com/knezmilos13/prettyboxformatter/blob/master/doc/line_type_line_thick.png"> |
| LINE_THICK | <img src="https://github.com/knezmilos13/prettyboxformatter/blob/master/doc/line_type_line_thick.png"> |
| LINE_THICK | <img src="https://github.com/knezmilos13/prettyboxformatter/blob/master/doc/line_type_line_thick.png"> |
| LINE_THICK | <img src="https://github.com/knezmilos13/prettyboxformatter/blob/master/doc/line_type_line_thick.png"> |
| LINE_THICK | <img src="https://github.com/knezmilos13/prettyboxformatter/blob/master/doc/line_type_line_thick.png"> |