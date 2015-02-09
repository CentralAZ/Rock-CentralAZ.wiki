**********************************************
**NOTICE** :bangbang:

:clock10: THIS DOCUMENT IS SCHEDULED FOR DELETION. 

You can find this material in the [Dates and Times](http://www.rockrms.com/Rock/BookContent/16/16#datesandtimes) section of the [101 Launchpad book](http://www.rockrms.com/Rock/BookContent/16/16#datesandtimes).
**********************************************


## Intro
When writing Linq (or SQL) queries where there is a Date, Time, Date/Time, or Numeric comparison involved, it's important to be consistent in how they are written.  For example, if the user wants to filter the a list of records using a Date/Time range, do you use `>=` and `<` or `>` and `<=`? 

### Example of what can go wrong.
Let's say a user wants to filter records "between 11/1/2012 01:00 pm and 11/2/2012 01:00 pm". How do we turn this into a query?

```csharp
  
  var qry = new MyService().Queryable();

  DateTime startDateTime = DateTime.Parse("11/1/2012 01:00 pm");
  DateTime endDateTime = DateTime.Parse("11/2/2012 01:00 pm");
  
  // Note: this doesn't always work! 
  qry = qry.Where( a => a.DateTime >= startDateTime && a.DateTime <= endTimeTime)
```

Most of the time, this will work, however, there is a small problem. The user exports this to Excel, then runs the query again, but for "between 11/2/2012 01:00 pm and 11/3/2012 01:00 pm".  The user exports this, and combines it to their previous export. It turns out that there are a couple of records with a datetime of "11/2/2012 01:00 pm" show up twice! Why is that? Isn't it extremely unlikely for something to happen at EXACTLY that time? You dig into it and it turns out the date/times are rounded a tiny bit (for example, to the nearest second).  OK, so that explains it.  We were pretty busy at 1pm. That could happen.

So, how do we avoid this? There are a few ways that might work, but what's going to work consistently?

In general, we're going to say let your **start be "inclusive" and your end be "exclusive"**.

### This is how to do it

+ DateTime range
```csharp
  
  var qry = new MyService().Queryable();

  DateTime startDateTime = DateTime.Parse("11/1/2012 01:00 pm");
  DateTime endDateTime = DateTime.Parse("11/2/2012 01:00 pm");
 
  // get the records equal to and greater than the StartDateTime, but just less than (but not equal) the EndDateTime
  qry = qry.Where( a => a.DateTime >= startDateTime && a.DateTime < endTimeTime)
```

+ Date range
```csharp
  
  var qry = new MyService().Queryable();

  DateTime startDate = DateTime.Parse("11/1/2012");
  DateTime endDate = DateTime.Parse("11/2/2012");
 
  // for a little extra safety, since we are doing a Date comparison (not a DateTime comparison)
  // get just the Date portion without the time (just in case)
  startDate = startDate.Date;
  endDate = endDate.Date;

  // get the records equal to and greater than the StartDate, but add a whole day to 
  // the selected endDate since users will expect to see all the stuff that happened 
  // on the endDate up until the very end of that day.

  // calculate the query endDate before including it in the qry statement to avoid Linq error
  endDate = endDate.AddDays(1); 

  qry = qry.Where( a => a.DateTime >= startDate && a.DateTime < endDate)
```

+ Specific Date (of a DateTime column)
```csharp
  
  var qry = new MyService().Queryable();

  DateTime startDate = DateTime.Parse("11/1/2012");
 
  // for a little extra safety, since we are doing a Date comparison (not a DateTime comparison)
  // get just the Date portion without the time (just in case)
  startDate = startDate.Date;

  // when querying for stuff that occurred on a specific date, when the data is a DateTime, 
  // just add a day to the specific date to get records for the entire day

  // calculate the query endDate before including it in the qry statement to avoid Linq error
  DateTime endDate = startDate.AddDays(1); 

  qry = qry.Where( a => a.DateTime >= startDate && a.DateTime < endDate)
```

+ Specific Date (of a Date column)
```csharp
  
  var qry = new MyService().Queryable();

  DateTime specificDate = DateTime.Parse("11/1/2012");
 
  // for a little extra safety, since we are doing a Date comparison (not a DateTime comparison)
  // get just the Date portion without the time (just in case)
  specificDate = specificDate.Date;

  qry = qry.Where( a => a.LogDate == specificDate )
```

+ Numeric range
```csharp
  
  var qry = new MyService().Queryable();

  int startValue = int.Parse("100");
  int endValue = int.Parse("150");
 
  // Unless the UI has some text that explicitly states how the values are going to be compared,
  // simply get the records equal to and greater than the startValue and less than or equal to the endValue
  // In other words, for integer comparison, do an "inclusive" compare

  qry = qry.Where( a => a.Rating >= startValue && a.Rating <= endValue)
```

+ Time Range (when querying off of a Time column)
```csharp
  
  var qry = new MyService().Queryable();

  TimeSpan startime = TimeSpan.Parse("01:00 pm");
  TimeSpan endTime = TimeSpan.Parse("02:00 pm");
 
  // get the records equal to and greater than the startTime, but just less than (but not equal) the endTime
  qry = qry.Where( a => a.Time >= startTime && a.Time < endTime)
  
```

+ Time Range (when querying off of a DateTime column)
```csharp
  
  var qry = new MyService().Queryable();

  TimeSpan startime = TimeSpan.Parse("01:00 pm");
  TimeSpan endTime = TimeSpan.Parse("02:00 pm");

  // we can't do DateTime.TimeOfDay in a queryable, so fetch it into a list first
  var list = qry.ToList();
 
  // get the records equal to and greater than the startTime, but just less than (but not equal) the endTime
  list = list.Where( a => a.DateTime.TimeOfDay >= startTime && a.DateTime.TimeOfDay < endTime)
  
```






