---
title: "Checking the St. Lawrence Seaway bridge statuses"
date: 2026-12-04T17:24:41-05:00
tags: ["elixir"]
---

Living in the Niagara region of Ontario, one can't help but admire the St. Lawrence Seaway bridges and
watching the ships pass through the narrow canal.

One thing that nobody likes is arriving at a bridge only to see it raised and having to wait for
it to lower or taking the gamble of driving to a different bridge, only to see it raised as well.

Of course, things aren't that bad, we have a dedicated radio station which tells the statuses of each
bridge and does that on a loop and we also have a nice and easy
[page](https://seaway-greatlakes.com/bridgestatus/detailsnai?key=BridgeSCT) which tells us the status of each bridge.

But of course, why keep things simple when we can complicate / over-engineer something :laughing:

One thing that I like doing is asking Siri (or any AI agent) for the bridge statuses while I'm driving and
hear the statuses instead of having to check on an application / clicking one button on the radio.

Enter [TrollWatch](https://github.com/zaid/troll_watch). It acts as a middleman by scraping and caching data from the official bridge status page.
This exposes a simple API that any JSON-friendly tool, such as Apple Shortcuts, can easily query.

A sample response from the API endpoint looks like this:

{{< highlight json "linenos=inline">}}
{
  "Carlton St. (Bridge 3A)": "Available",
  "Glendale Ave. (Bridge 5)": "Available",
  "Highway 20 (Bridge 11)": "Available",
  "Lakeshore Rd (Bridge 1)": "Unavailable (raised since 10:04)",
  "Queenston St. (Bridge 4)": "Available"
}
{{< / highlight >}}
