## Grafana - Adding a Gauge Panel

Sometimes you may want to visualize the current value of a time series as a speedometer-style gauge. This allows focusing on the current state of a metric, as well as giving you a clearer idea of where the current value lies within the range of possible values (often a gauge will have a natural minimum and maximum value). Grafana has a "Gauge" visualization type for this purpose.

Let's look at how we can show the demo service's average CPU usage in a gauge panel, as a value between 0% and 100%.

## Creating the gauge panel

Add a new panel as you did previously. Then, click on the visualization type picker at the top of the right-hand-side menu:

<img width="584" alt="Screen Shot 2023-02-14 at 10 53 12 PM" src="https://user-images.githubusercontent.com/25653204/218924904-58454128-e185-4d00-9cde-375e823b6705.png">

In the visualization type selector, choose "Gauge":

<img width="601" alt="Screen Shot 2023-02-14 at 10 53 41 PM" src="https://user-images.githubusercontent.com/25653204/218925000-552a3358-336c-419f-8670-1584d9848c5d.png">

## Setting a PromQL query
Now set the PromQL query to the following expression:

```code
sum(rate(demo_cpu_usage_seconds_total{mode!="idle"}[5m]) * 100) / 3 / 4
```

In this example, we aggregate over all the non-idle CPU usage percentages from the three demo instances, and then scale the value down to a maximum of 100% by dividing the result by the three demo service instances (/ 3) as well as the four CPU cores (/ 4) that each instance has.

Grafana will now show the current average CPU usage percentage in a gauge panel:


<img width="989" alt="Screen Shot 2023-02-14 at 10 55 09 PM" src="https://user-images.githubusercontent.com/25653204/218925199-261fc563-6960-43e9-affc-1e3d8b52b1af.png">


## Configuring the gauge settings

Let's change a couple of settings to improve on the gauge's default display mode.

By default, Grafana will query values for the above PromQL expression over a range of time (corresponding to the dashboard's overall display time range) and then only show the latest non-null value within that range in the gauge panel. While this final aggregation step is configurable (e.g. choosing the average, min, or max value), running a range query is wasteful if we really only care about the very latest value.

To only query the latest value from Prometheus, enable the "Instant" toggle in the "Query" pane:

<img width="993" alt="Screen Shot 2023-02-14 at 11 01 20 PM" src="https://user-images.githubusercontent.com/25653204/218926055-1184af94-8dab-4da4-91d4-6bd0909ebdb7.png">


Our PromQL expression returns a value between 0 and 100 that should be interpreted as a percentage. To make Grafana show the correct unit, set the "Unit" field to "Misc > Percent (0-100)":

<img width="591" alt="Screen Shot 2023-02-14 at 11 41 01 PM" src="https://user-images.githubusercontent.com/25653204/218932539-37f4634a-2d8a-425c-9774-fc66f5e498f4.png">

To scale the display of the current CPU usage value properly, we can also tell Grafana what the possible range of our values is (in our case, this is between 0 and 100). Set the "Min" and "Max" fields under the "Standard options" section on the right-hand side to 0 and 100, respectively:


<img width="592" alt="Screen Shot 2023-02-14 at 11 41 36 PM" src="https://user-images.githubusercontent.com/25653204/218932631-b14be8fd-7b95-4493-82c0-a501e112a3ec.png">

Finally, set the title of the panel to "Average CPU Usage". The panel should now look like this:

<img width="892" alt="Screen Shot 2023-02-14 at 11 43 48 PM" src="https://user-images.githubusercontent.com/25653204/218933057-48af8f68-4ca8-45a1-8b29-e39255394221.png">


Apply the panel again and save the dashboard to persist your changes.


