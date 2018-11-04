The following examples are taken from the `FormatTest` class:

Format lines manually:
```
// Code                                    //  Result:
List<String> lines = new ArrayList<>();    //  ┌─────────────┐
lines.add("First line");                   //  │ First line  │
lines.add("Second line");                  //  │ Second line │
lines.add("");                             //  ├┄┄┄┄┄┄┄┄┄┄┄┄┄┤
lines.add("Third line");                   //  │ Third line  │
                                           //  └─────────────┘  
String result = pbFormatter.format(lines);
```

Note: examples below generate a box from an object implementing the `PrettyBoxable` interface as follows:
```
public class SimpleBoxableObject implements PrettyBoxable {
   ...
   @Override
   public List<String> toStringLines() {
       List<String> lines = new ArrayList<>();
       lines.add("Number of apples: " + numberOfApples);
       lines.add("Apple seller name: " + appleSellerName);
       lines.add("Has green apples: " + hasGreenApples);
       return lines;
   }
   ...
}
```

Generating a `PrettyBoxable` shown above with default settings:
```
String result = pbFormatter.format(SIMPLE_BOXABLE_OBJECT);
  
// Result:
// ┌─────────────────────────────────┐
// │ Number of apples: 5             │
// │ Apple seller name: John Johnson │
// │ Has green apples: true          │
// └─────────────────────────────────┘
```

With newline prefix:
```
String result = pbFormatter.format(SIMPLE_BOXABLE_OBJECT,
    new PrettyBoxConfiguration.Builder()
            .setPrefixEveryPrintWithNewline(true)
            .build());
  
// Result:
//
// ┌─────────────────────────────────┐
// │ Number of apples: 5             │
// │ Apple seller name: John Johnson │
// │ Has green apples: true          │
// └─────────────────────────────────┘
```

Box of fixed width, less wide than content:
```
String result = pbFormatter.format(SIMPLE_BOXABLE_OBJECT,
    new PrettyBoxConfiguration.Builder()
            .setCharsPerLine(32)
            .setWrapContent(false)
            .build());
  
// Result:
// ┌──────────────────────────────┐
// │ Number of apples: 5          │
// │ Apple seller name: John John │
// │ son                          │
// │ Has green apples: true       │
// └──────────────────────────────┘
```

Box of fixed width, wider than content:
```
String result = pbFormatter.format(SIMPLE_BOXABLE_OBJECT,
    new PrettyBoxConfiguration.Builder()
            .setCharsPerLine(60)
            .setWrapContent(false)
            .build());
  
// Result:
// ┌──────────────────────────────────────────────────────────┐
// │ Number of apples: 5                                      │
// │ Apple seller name: John Johnson                          │
// │ Has green apples: true                                   │
// └──────────────────────────────────────────────────────────┘
```

Wrap content:
```
String result = pbFormatter.format(SIMPLE_BOXABLE_OBJECT,
    new PrettyBoxConfiguration.Builder()
            .setCharsPerLine(60)
            .setWrapContent(true) // default value
            .build());
  
// Result:
// ┌─────────────────────────────────┐
// │ Number of apples: 5             │
// │ Apple seller name: John Johnson │
// │ Has green apples: true          │
// └─────────────────────────────────┘
```

With horizontal and vertical padding:
```
String result = pbFormatter.format(SIMPLE_BOXABLE_OBJECT,
    new PrettyBoxConfiguration.Builder()
            .setHorizontalPadding(10)
            .setVerticalPadding(1)
            .build());
  
// Result:
// ┌───────────────────────────────────────────────────┐
// │                                                   │
// │          Number of apples: 5                      │
// │          Apple seller name: John Johnson          │
// │          Has green apples: true                   │
// │                                                   │
// └───────────────────────────────────────────────────┘
```

With horizontal and vertical margin:
```
String result = pbFormatter.format(SIMPLE_BOXABLE_OBJECT,
    new PrettyBoxConfiguration.Builder()
            .setHorizontalMargin(10)
            .setVerticalMargin(1)
            .build());
  
// Result:
//
//          ┌─────────────────────────────────┐
//          │ Number of apples: 5             │
//          │ Apple seller name: John Johnson │
//          │ Has green apples: true          │
//          └─────────────────────────────────┘
//
```

Box not closed on right (with fixed box width - a reasonable config when using crappy "monospaced" fonts):
```
String result = pbFormatter.format(SIMPLE_BOXABLE_OBJECT,
    new PrettyBoxConfiguration.Builder()
            .setCharsPerLine(60)
            .setWrapContent(false)
            .setBorderRight(false)
            .build());
  
// Result:
// ┌───────────────────────────────────────────────────────────
// │ Number of apples: 5
// │ Apple seller name: John Johnson
// │ Has green apples: true
// └───────────────────────────────────────────────────────────
```


Box not closed on left:
```
String result = pbFormatter.format(SIMPLE_BOXABLE_OBJECT,
    new PrettyBoxConfiguration.Builder()
            .setBorderLeft(false)
            .build());
  
// Result:
// ─────────────────────────────────┐
//  Number of apples: 5             │
//  Apple seller name: John Johnson │
//  Has green apples: true          │
// ─────────────────────────────────┘
```

Box not closed neither on left nor on the right:
```
String result = pbFormatter.format(SIMPLE_BOXABLE_OBJECT,
    new PrettyBoxConfiguration.Builder()
            .setVerticalBorders(false)
            .build());
  
// Result:
// ─────────────────────────────────
// Number of apples: 5
// Apple seller name: John Johnson
// Has green apples: true
// ─────────────────────────────────
```

Box not closed neither on top nor on the bottom:
```
String result = pbFormatter.format(SIMPLE_BOXABLE_OBJECT,
    new PrettyBoxConfiguration.Builder()
            .setHorizontalBorders(false)
            .build());
  
// Result:
// │ Number of apples: 5             │
// │ Apple seller name: John Johnson │
// │ Has green apples: true          │
```

Box without any borders:
```
String result = pbFormatter.format(SIMPLE_BOXABLE_OBJECT,
    new PrettyBoxConfiguration.Builder()
            .setBorders(false)
            .build());
  
// Result:
//  Number of apples: 5             
//  Apple seller name: John Johnson 
//  Has green apples: true          
```

Box with header and footer:
```
String result = pbFormatter.format(SIMPLE_BOXABLE_OBJECT,
    new PrettyBoxConfiguration.Builder()
        .setHeaderMetadata(new ArrayList<BoxMetaData>() {{
            add(BoxMetaData.SHORT_CLASS_NAME);
        }})
        .setFooterMetadata(new ArrayList<BoxMetaData>() {{
            add(BoxMetaData.CURRENT_TIME);
        }})
        .build());

// Result:
// ┌─────────────────────────────────┐
// │ SimpleBoxableObject             │
// ├┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┤
// │ Number of apples: 5             │
// │ Apple seller name: John Johnson │
// │ Has green apples: true          │
// ├┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┤
// │ 2018-11-01T17:00Z               │
// └─────────────────────────────────┘
```

Convenience method for generating a box with title:
```
String result = pbFormatter.format("Status of southern apple stall", SIMPLE_BOXABLE_OBJECT);

// Result:
// ┌─────────────────────────────────┐
// │ Status of southern apple stall  │
// ├┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┤
// │ Number of apples: 5             │
// │ Apple seller name: John Johnson │
// │ Has green apples: true          │
// └─────────────────────────────────┘
```


Use different `LineType` (see [[Line types]]):
```
String result = pbFormatter.format(lines,
    new PrettyBoxConfiguration.Builder()
        .setBorderLineType(LineType.PLUS_MINUS)
        .setInnerLineType(LineType.PLUS_MINUS)
        .build());

// Result:
// +-------------+
// | First line  |
// | Second line |
// +-------------+
// | Third line  |
// +-------------+
```