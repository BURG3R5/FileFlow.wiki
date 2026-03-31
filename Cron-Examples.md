For each rule, (you can) enter a cron expression to precisely control the execution time and frequency. This requires the app to be exempt from background usage restrictions.

Refer to cron.help for [more examples](https://cron.help/examples) as well as a [builder](https://cron.help/).

#### Once every 42 minutes

```
*/42 * * * *
```

#### Once every 6 hours (at the top of the hour)

```
0 */6 * * *
```

#### At 8 am every Thursday

```
0 8 * * 4
```

> [!TIP]
> Sunday is 0, Monday is 1, etc.

#### At 8 am on the 3rd every month

```
0 8 3 * *
```

---

If you're having difficulty creating your desired schedule, you can [raise an issue](https://github.com/BURG3R5/FileFlow/issues/new?template=BLANK_ISSUE) describing your situation.

> [!IMPORTANT]
> When using advanced patterns, please note that FileFlow uses the [`cron-utils` `UNIX` definition](https://github.com/jmrozanec/cron-utils/blob/9.2.1/src/main/java/com/cronutils/model/definition/CronDefinitionBuilder.java#L498-L504) for parsing and scheduling.