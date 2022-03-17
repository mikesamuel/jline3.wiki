Completion is one key feature of JLine.
Completion is usually triggered by the `tab` key and can be used to complete commands, options or parameters.  The `LineReader` can be given an implementation of the [Completer](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/reader/Completer.html) interface which is responsible for returning list of completion [Candidate](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/reader/Candidate.html). 
`Completer`s can be combined into a hierarchy to actually form a complete completion system.

You can easily write your own completer, but JLine provides a few builtin completers that might be of use.

# Builtin completers 

## AggregateCompleter

[AggregateCompleter](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/reader/impl/completer/AggregateCompleter.html) combines zero or more completers.

```java
completer = new AggregateCompleter(completer1, completer2);
```

## ArgumentCompleter

[ArgumentCompleter](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/reader/impl/completer/ArgumentCompleter.html) invokes a child completer, so individual completers do not need to know about argument parsing semantics.

```java
completer = new ArgumentCompleter(
                new StringsCompleter("bar", "baz"),
                new StringsCompleter("foo"),
                new StringsCompleter("ree"));
```

Each completer will be used to complete the n-th word on the command line.  Whether the first completers do need to match or not is controlled by the `setStrict` method.  The last completer is used if the index of the word being completer is greater than the number of completers.  In order to not complete the last words, the `NullCompleter` can be used.

## File completers

[FileNameCompleter](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/builtins/Completers.FileNameCompleter.html) &ndash; returns matching paths (directories or files) as a collection of [Path](https://docs.oracle.com/javase/8/docs/api/java/nio/file/Path.html?is-external=true). `DirectoriesCompleter` and `FilesCompleter` are specialized subclasses.

[DirectoriesCompleter](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/builtins/Completers.DirectoriesCompleter.html) &ndash; returns matching directories as a collection of [Path](https://docs.oracle.com/javase/8/docs/api/java/nio/file/Path.html?is-external=true).

[FilesCompleter](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/builtins/Completers.FilesCompleter.html) &ndash; returns matching files as a collection of [Path](https://docs.oracle.com/javase/8/docs/api/java/nio/file/Path.html?is-external=true).

The file completers can be customized using the three options `Option.AUTO_PARAM_SLASH` (`true`),  `Option.AUTO_REMOVE_SLASH` (`true`) and `Option.USE_FORWARD_SLASH` (`false`). Options default values are shown in parenthesis.

```java
completer = new DirectoriesCompleter(session.currentDir());
```

## EnumCompleter

The [EnumCompleter](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/reader/impl/completer/EnumCompleter.html) returns a list of candidates based on an `Enum` names.

```java
completer = new EnumCompleter(MyEnum.class);
```

## NullCompleter

The [NullCompleter](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/reader/impl/completer/NullCompleter.html) returns no candidates.

```java
completer = NullCompleter.INSTANCE;
```

## StringsCompleter

The [StringsCompleter](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/reader/impl/completer/StringsCompleter.html) returns a list of candidates based on a static list of strings.

```java
completer = new StringsCompleter("foo", "bar", "baz");
```

## RegexCompleter

The [RegexCompleter](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/builtins/Completers.RegexCompleter.html) delegates to several other completers depending on a given regular expression.

```java
Map<String, Completer> comp = new HashMap<>();
comp.put("C1", new StringsCompleter("cmd1"));
comp.put("C11", new StringsCompleter("--opt11", "--opt12"));
comp.put("C12", new StringsCompleter("arg11", "arg12", "arg13"));
comp.put("C2", new StringsCompleter("cmd2"));
comp.put("C21", new StringsCompleter("--opt21", "--opt22"));
comp.put("C22", new StringsCompleter("arg21", "arg22", "arg23"));
completer = new Completers.RegexCompleter("C1 C11* C12+ | C2 C21* C22+", comp::get);
```

## TreeCompleter

The [TreeCompleter](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/builtins/Completers.TreeCompleter.html) completes commands based on a tree structure.

```java
completer = new TreeCompleter(
    node("Command1",
        node("Option1",
            node("Param1", "Param2")),
        node("Option2"),
        node("Option3")));
```
## OptionCompleter

The [OptionCompleter](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/builtins/Completers.OptionCompleter.html) completes command's arguments and options. It is meant to use as a child completer of the `ArgumentCompleter`.

```java
completer = new ArgumentCompleter(
    new StringsCompleter("Command1"),
    new OptionCompleter(Arrays.asList(
                            new StringsCompleter("p1", "p11"),  // first arg completer
                            new StringsCompleter("p2", "p22"),  // second arg completer
                            NullCompleter.INSTANCE)),
                        this::commandOptions                    // option descriptions
                        1));   // OptionCompleter position in ArgumentCompleter List
```
where `this::commandOptions` is Java functional interface `Function<String,Collection<OptDesc>>`. The function String parameter is command name and it will return command option descriptions ([OptDesc](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/builtins/Completers.OptDesc.html)).

## SystemCompleter

The [SystemCompleter](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/reader/impl/completer/SystemCompleter.html) is an other completer aggregate. 

```java
Builtins builtins = new Builtins(workDir, configPath, widgetCreator);
SystemCompleter systemCompleter = builtins.compileCompletor(); // builtins commands completers
systemCompleter.add("command1", command1Completer);            // add command1 completer
systemCompleter.add(appSystemCompleter);		       // add other app commands completers
systemCompleter.compile();                                     // prepare it for LineReader
LineReader reader = LineReaderBuilder.builder()
                    .terminal(terminal).parser(parser)
                    .completer(systemCompleter)
                    .build();
builtins.setLineReader(reader);                                // to complite set builtins lineReader

```

## Completer

The [Completer](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/builtins/Completers.Completer.html) can be used to provide a full-blown completer based on a [CompletionEnvironment](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/builtins/Completers.CompletionEnvironment.html) implementation which itself associate a command with a [CompletionData](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/builtins/Completers.CompletionData.html) object.

An example of the `Completer` usage can be found in the [gogo/jline integration](https://github.com/apache/felix/blob/trunk/gogo/jline/src/main/java/org/apache/felix/gogo/jline/Shell.java#L318-L345) which allows [adding completion](https://github.com/apache/felix/blob/trunk/gogo/jline/src/main/resources/gosh_profile#L92-L101) easily at runtime using the built-in scripting langage.

# Customization

![](https://user-images.githubusercontent.com/6079480/104835088-6d814000-58a4-11eb-9c06-759470c117b0.png) 

## Completion options

- [INSERT_TAB](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/reader/LineReader.Option.html#INSERT_TAB) specifies if hitting `<tab>` at the beginning of the line will insert a tab or trigger completion
- [COMPLETE_IN_WORD](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/reader/LineReader.Option.html#COMPLETE_IN_WORD) 
- [COMPLETE_MATCHER_CAMELCASE](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/reader/LineReader.Option.html#COMPLETE_MATCHER_CAMELCASE) 
- [AUTO_GROUP](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/reader/LineReader.Option.html#AUTO_GROUP) 
- [AUTO_MENU](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/reader/LineReader.Option.html#AUTO_MENU) 
- [AUTO_MENU_LIST](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/reader/LineReader.Option.html#AUTO_MENU_LIST) 
- [AUTO_LIST](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/reader/LineReader.Option.html#AUTO_LIST) 
- [RECOGNIZE_EXACT](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/reader/LineReader.Option.html#RECOGNIZE_EXACT) 
- [GROUP](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/reader/LineReader.Option.html#GROUP) 
- [GROUP_PERSIST](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/reader/LineReader.Option.html#GROUP_PERSIST) 
- [CASE_SENSITIVE](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/reader/LineReader.Option.html#CASE_SENSITIVE) 
- [LIST_AMBIGUOUS](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/reader/LineReader.Option.html#LIST_AMBIGUOUS) 
- [LIST_PACKED](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/reader/LineReader.Option.html#LIST_PACKED) 
- [LIST_ROWS_FIRST](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/reader/LineReader.Option.html#LIST_ROWS_FIRST) 
- [MENU_COMPLETE](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/reader/LineReader.Option.html#INSERT_TAB) 

## Completion variables

- [DISABLE_COMPLETION](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/reader/LineReader.html#DISABLE_COMPLETION)
- [LIST_MAX](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/reader/LineReader.html#LIST_MAX)
- [MENU_LIST_MAX](https://static.javadoc.io/org.jline/jline/latest/org.jline/org/jline/reader/LineReader.html#MENU_LIST_MAX)