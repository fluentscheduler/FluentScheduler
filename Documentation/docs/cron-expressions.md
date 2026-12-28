Thanks to [NCronTab](https://github.com/atifaziz/NCronTab), you can set up schedules using a cron expression:

```cs
var schedule = new Schedule(
    () => Console.WriteLine("5 minutes just passed."),
    "*/5 * * * *"
);

schedule.Start();
```

Or multiple expressions:

```cs
var schedule = new Schedule(
    () => Console.WriteLine("It's the last day of the month."),
    "0 0 31 1,3,5,7,8,10,12 *",
    "0 0 30 4,6,9,11 *",
    "0 0 28 2 *"
);
schedule.Start();
```

[Please refer to its documentation for expression examples](https://github.com/atifaziz/NCrontab/wiki/Crontab-Examples).
