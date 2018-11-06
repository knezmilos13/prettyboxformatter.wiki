There are several variants of `format` method available. The basic form takes a `List<CharSequence>` or a `PrettyBoxable` as a parameter and formats it according to instance-level settings:

````
List<CharSequence> lines = new ArrayList<>();
        lines.add("First line");
        lines.add("Second line");
        lines.add("Third line");

        String result = pbFormatter.format(lines);
        Assert.assertEquals(test001expectedResult, result);
        System.out.println(result);
````