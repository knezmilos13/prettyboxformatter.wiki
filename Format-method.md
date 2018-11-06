There are several variants of `format` method available. The basic form takes a `List<CharSequence>` or a `PrettyBoxable` as a parameter and formats it according to instance-level configuration:

````
List<CharSequence> lines = new ArrayList<>();
lines.add("First line");
lines.add("Second line");
lines.add("Third line");
String result = pbFormatter.format(lines);
````

Another version takes an instance of PrettyBoxConfiguration which will then be combined with the instance-level configuration:

````
String result = pbFormatter.format(SIMPLE_BOXABLE_OBJECT,
    new PrettyBoxConfiguration.Builder()
        .setCharsPerLine(32)
        .setWrapContent(false)
        .build());
````

