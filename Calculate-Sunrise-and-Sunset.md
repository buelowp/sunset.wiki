# Sunset
This library was designed to make it easy to calculate Sunrise and Sunset on small devices that can provide reasonably accurate time. If you have the date, and a timezone, you can compute when the Sun will rise and fall in that location down to the second.

The library is fed a local date consisting of the Year, Month, and Day, and a timezone offset from UTC
```
sun.setCurrentDate(2020, 1, 1);
sun.setTZOffset(-5);
```

The date must be a 4 digit year, and month and day are 1 based, so January is month 1, and the first day of the month is day 1. The values are integers.

The timezone is a double, and can be fractional, so IST would be
```
sun.setTZOffset(5.5);
```
Once these values are set, you can simply run the calc functions for the sunrise/sunset values you want.

You can calculate the following with this library
* Standard
* Astronomical
* Civil
* Nautical

These values are single times, they do not compute ranges and cannot tell you more than when the sun will cross a specific computed angle on the horizon.