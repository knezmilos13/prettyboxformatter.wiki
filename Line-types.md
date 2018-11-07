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
| DASH_DOUBLE | <img src="https://github.com/knezmilos13/prettyboxformatter/blob/master/doc/line_type_dash_double.png"> |
| DASH_DOUBLE_THICK | <img src="https://github.com/knezmilos13/prettyboxformatter/blob/master/doc/line_type_dash_double_thick.png"> |
| DASH_TRIPLE | <img src="https://github.com/knezmilos13/prettyboxformatter/blob/master/doc/line_type_dash_triple.png"> |
| DASH_TRIPLE_THICK | <img src="https://github.com/knezmilos13/prettyboxformatter/blob/master/doc/line_type_dash_triple_thick.png"> |
| DASH_QUADRUPLE | <img src="https://github.com/knezmilos13/prettyboxformatter/blob/master/doc/line_type_dash_quadruple.png"> |
| DASH_QUADRUPLE_THICK | <img src="https://github.com/knezmilos13/prettyboxformatter/blob/master/doc/line_type_dash_quadruple_thick.png"> |
| LINE_DOUBLE | <img src="https://github.com/knezmilos13/prettyboxformatter/blob/master/doc/line_type_line_double.png"> |
| PLUS_MINUS | <img src="https://github.com/knezmilos13/prettyboxformatter/blob/master/doc/line_type_plus_minus.png"> |
| STAR | <img src="https://github.com/knezmilos13/prettyboxformatter/blob/master/doc/line_type_star.png"> |
| DOT | <img src="https://github.com/knezmilos13/prettyboxformatter/blob/master/doc/line_type_dot.png"> |
| SHADED_BLOCK_LIGHT | <img src="https://github.com/knezmilos13/prettyboxformatter/blob/master/doc/line_type_shaded_block_light.png"> |
| SHADED_BLOCK_MEDIUM | <img src="https://github.com/knezmilos13/prettyboxformatter/blob/master/doc/line_type_shaded_block_medium.png"> |
| SHADED_BLOCK_DARK | <img src="https://github.com/knezmilos13/prettyboxformatter/blob/master/doc/line_type_shaded_block_dark.png"> |
| BLOCK_FULL | <img src="https://github.com/knezmilos13/prettyboxformatter/blob/master/doc/line_type_block_full.png"> |
| BLOCK_HALF | <img src="https://github.com/knezmilos13/prettyboxformatter/blob/master/doc/line_type_block_half.png"> |
| FILLED_SQUARE | <img src="https://github.com/knezmilos13/prettyboxformatter/blob/master/doc/line_type_filled_square.png"><br>Note: font used is DejaVu Sans Mono |
| BRAILLE | <img src="https://github.com/knezmilos13/prettyboxformatter/blob/master/doc/line_type_braille.png"><br>Note: none of the fonts available on my system aligned this style properly so `borderRight` was set to `false` for this screenshot |

Additionaly, you can create your own `LineType` by implementing the `LineType` interface yourself or using one of the existing classes. Example:  
````
LineType LINE = new BasicLineType('─', '│', '┌', '┐', '└', '┘', '├', '┤', '┬', '┴', '┼');
LineType SHADED_BLOCK_LIGHT = new SingleCharLineType('░');
````