There are several variants of `format` method available. The basic form takes a `List<CharSequence>` or a `PrettyBoxable` as a parameter and formats it according to instance-level configuration:

````
List<CharSequence> lines = new ArrayList<>();
lines.add("First line");
lines.add("Second line");
lines.add("Third line");
String result = pbFormatter.format(lines);
````

Another version takes an instance of `PrettyBoxConfiguration` which will then be combined with the instance-level configuration:

````
String result = pbFormatter.format(mySimpleBoxableObject,
    new PrettyBoxConfiguration.Builder()
        .setCharsPerLine(32)
        .setWrapContent(false)
        .build());
````

You can also provide a separate `String` parameter, title, which will be added as a header to the box:
````
String result = pbFormatter.format("This is some important object", mySimpleBoxableObject);
````

## Inner lines & linesets

When preparing a `List<CharSequence>` for passing to `format` method, you can add a `LineWithType` instance (it extends `CharSequence`) at the place where you want a horizontal line shown. Example:

````
List<CharSequence> lines = new ArrayList<>();
lines.add("First line");
lines.add(new LineWithType(LineType.SHADED_BLOCK_MEDIUM));
lines.add("Second line");
String result = pbFormatter.format(lines);

// Result:
// ┌─────────────┐
// │ First line  │
// ├▒▒▒▒▒▒▒▒▒▒▒▒▒┤
// │ Second line │
// └─────────────┘
````
The example above doesn't look too good because we added a `LineType.SHADED_BLOCK_MEDIUM` with a box that uses standard lines. To be more flexible, set `lineset` through `PrettyBoxConfiguration` and then use a `LineWithLevel` instance instead, referencing a "level" as defined in `lineset`. This approach is similar to using heading levels in HTML:

````
PrettyBoxFormatter pbFormatter = new PrettyBoxFormatter(
    new PrettyBoxConfiguration.Builder()
        .setLineset(Lineset.getFullLineLineset())
        .build());

List<CharSequence> lines = new ArrayList<>();
lines.add("First line");
lines.add(new LineWithLevel.LEVEL_1);
lines.add("Second line");
String result = pbFormatter.format(lines);

// Result:
// ┌─────────────┐
// │ First line  │
// ├┄┄┄┄┄┄┄┄┄┄┄┄┄┤
// │ Second line │
// └─────────────┘
````

You can use existing "linesets" defined in `Lineset` class as shown above. `Lineset.getFullLineLineset()` provides following line levels ("headings"):

````
═══════════════════════════
━━━━━━━━━━━━━━━━━━━━━━━━━━━
╍╍╍╍╍╍╍╍╍╍╍╍╍╍╍╍╍╍╍╍╍╍╍╍╍╍╍
┅┅┅┅┅┅┅┅┅┅┅┅┅┅┅┅┅┅┅┅┅┅┅┅┅┅┅
┉┉┉┉┉┉┉┉┉┉┉┉┉┉┉┉┉┉┉┉┉┉┉┉┉┉┉
───────────────────────────
╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄
┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈
````

`Lineset.getSimpleLineLineset()`
````
───────────────────────────
╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄
┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈
````

`Lineset.getBlockLineset()`
````
███████████████████████████
▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓
▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒
░░░░░░░░░░░░░░░░░░░░░░░░░░░
````

`Lineset.getAsciiLineset()`, which is monospace-safe (see [[font problems]]):
````
***************************
---------------------------
...........................
````

`LineWithLevel` referes to these lines starting with index 0. If you request a `LineType` for a level that's not defined, you will be provided with the highest available level (e.g. requesting a LEVEL_3 line when using asciiLineset that only has levels 0 and 1 will return the `LineType` for level 1).