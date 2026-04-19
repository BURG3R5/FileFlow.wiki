For each `MOVE` rule, enter a regex pattern to match against files in the source folder, and a regex template to use while naming the files created in the destination folder. For `DELETE_STALE` rules, the latter is not required.

## Patterns

The pattern must match the entire file name (along with its extension). Here are some examples:

#### Target one specific file

```regex
trackbook-backup\.zip
```

> [!IMPORTANT]
> Escape special characters, like periods and parentheses.

#### Target files starting with a certain string and having a certain extension

```regex
AntennaPodBackup(.*)\.db
```

> [!CAUTION]
> Ensure that the prefix is specific enough. Too-broad patterns may lead to data loss.

#### Target files while extracting information to be used in the template (see below)

```regex
TubularData-(?<Date>\d{8})_(?<Time>\d{6})\.zip
```

## Templates

The template can contain references to groups captured in the pattern. Prefer named groups to avoid ambiguity. Here are some examples:

#### Static template

```
antennapod.db
```

> [!IMPORTANT]
> If a file with the same name is already present in the destination and the "overwrite existing" option has not been turned on, the flow will fail.

#### Dynamic template (named references)

```
tubular${Date}.zip
```

> [!TIP]
> FileFlow implements several special references to make it easier to manage your files.
> 
> 1. `${folder}` will be replaced by the name of the direct parent of the file being considered.
>     - This is useful for "flattening" rules (i.e., rules which scan subfolders, but don't recreate structure).
>     - Example: for the file `/storage/emulated/0/Foo/Bar/Baz.png`, `${folder}` will be replaced by `Bar`.
> 2. `${extension}` will be replaced by the source file's extension.
> 3. `${date}`/`${time}` will be replaced by the date/time at the time of execution.
>     - The format will be ISO-8601(-ish): `2011-12-03` or `11-59-59`.
>     - To customize the format, refer to [this table](https://developer.android.com/reference/java/time/format/DateTimeFormatter#patterns) and use the special reference `${datetime:YOUR_FORMAT_HERE}`.
> 4. `${uuid}` will be replaced by a random UUIDv4.
>     - This is useful when you wish to prevent collisions and/or anonymize names.
>     - Example: `5658d008-940a-433c-9c6a-fdcee41e6552`
> 5. `${path:SEPARATOR}` will be replaced by the "visible" path of the parent of the file being considered, with `/` replaced by the provided separator.
>     - Example: for the file `/storage/emulated/0/Foo/Bar/Baz.png`, `${path:_}` will be replaced by `For_Bar`.

#### Dynamic template (indexed references)

```
tubular$1.zip
```

> [!TIP]
> `$0` will be replaced by the source file's name (including the extension). This is useful for copying/moving files without renaming them.

***

Use these examples to build your own patterns and templates. You can visit [rexegg.com](https://www.rexegg.com/regex-quickstart.php#ref) to learn regex (refer to the Java engine), and [regexr.com](https://regexr.com/) to build & test patterns. For advanced patterns, it might be a good idea to test against the actual Kotlin regex engine, which you can do in [this](https://pl.kotl.in/ed32lNzdW) playground.

If you're having difficulty targetting certain files, you can [raise an issue](https://github.com/BURG3R5/FileFlow/issues/new?template=BLANK_ISSUE) describing your situation.