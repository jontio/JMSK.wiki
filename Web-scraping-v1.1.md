#Web scraping


[Back to Manual content](Manual latest)

Web scraping allows dynamic content to be included in transmissions. For example an ID like [time] is translated into the current time, [wind] into the current wind conditions and so on. These translations are performed by using [regular expressions][regexpr] on webpages and replacing the IDs with the captured text from the regular expression.

The built in IDs are...

* [time]
* [time_utc]
* [date]
* [date_utc]

Other IDs are user defined in `tools -> setting -> web scraper`.

![](http://jontio.github.io/JMSK/settings-web-scraper.png)

The following video shows how to set up this dynamic content.

[![Dynamic inclusions](http://img.youtube.com/vi/8qf3G8GeEyI/0.jpg)](http://www.youtube.com/watch?v=8qf3G8GeEyI)

https://www.youtube.com/embed/8qf3G8GeEyI


[Back to Manual content](Manual latest)

[regexpr]: https://en.wikipedia.org/wiki/Regular_expression