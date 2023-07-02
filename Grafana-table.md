## Grafana - Showing Data in a Table

Sometimes you may want to show the latest value for multiple time series in a table. For example, we could be interested in seeing the top three current request rates, broken up by path, method, and status code. Let's see how we can achieve this in Grafana.

## Creating a table panel
Add a new panel as you did previously. Then, click on the visualization type picker at the top of the right-hand-side menu:

<img width="655" alt="Screen Shot 2023-02-14 at 11 49 16 PM" src="https://user-images.githubusercontent.com/25653204/218934023-ab56152c-5d08-4cb0-932f-84c3b3a13ea0.png">

In the visualization type selector, choose "Table":

<img width="618" alt="Screen Shot 2023-02-14 at 11 50 46 PM" src="https://user-images.githubusercontent.com/25653204/218934297-237d4b07-26e8-4baa-9fff-1f17259d55d4.png">

## Setting a PromQL query

Now set the PromQL query to the following expression:

```code
topk(3, sum by (path, method, status) (rate(demo_api_request_duration_seconds_count[5m])))
```

This selects the top three request rates as described above.

You will get a table that doesn't quite do what we want yet: it shows a range of data for a single series at a time, with a dropdown selector at the bottom that allows you to choose which of the time series to display


## Configuring the table view
What we would like to display instead is a table that shows the latest value for each of the returned time series, all in one view. We will need to configure a few more table options to achieve this.

First, tell Prometheus to only query the latest value for each of the output series by turning on the "Instant" toggle in the "Query" pane:

<img width="927" alt="Screen Shot 2023-02-14 at 11 55 40 PM" src="https://user-images.githubusercontent.com/25653204/218935347-486b51b3-46c9-47b0-9e36-cced1f750372.png">

Then, set the "Format" field for the query to "Table":

<img width="924" alt="Screen Shot 2023-02-14 at 11 56 46 PM" src="https://user-images.githubusercontent.com/25653204/218935559-28968c48-86ad-4c20-bf32-955fdcced958.png">

Now head to the "Transform" tab (next to the "Query" tab). The options under this tab allow you to apply various kinds of transformations to the returned query data before it is displayed in the table. In our case, we want to remove the "Time" column, since we know it always shows the latest timestamp. For this, pick the "Organize fields" transformation option:

<img width="930" alt="Screen Shot 2023-02-14 at 11 57 46 PM" src="https://user-images.githubusercontent.com/25653204/218935722-77856165-47e7-495e-91d4-4a311e224940.png">

Click the eye icon next to the "Time" column to hide that column:

<img width="938" alt="Screen Shot 2023-02-14 at 11 58 39 PM" src="https://user-images.githubusercontent.com/25653204/218935889-321567a1-b58c-403b-905c-108bec5c6eb0.png">

Finally, set the title of the panel to "Top 3 request rates". The table will now show a clean view of the top three request rates:

<img width="935" alt="Screen Shot 2023-02-14 at 11 59 55 PM" src="https://user-images.githubusercontent.com/25653204/218936078-9ddfa617-3b9d-49df-a0ae-f53507cf20f8.png">

Apply the panel again and save the dashboard to persist your changes.

## Organizing Panels in Rows

The whole dashboard now looks like this (after dragging panels into the order shown below):

<img width="937" alt="Screen Shot 2023-02-15 at 12 03 17 AM" src="https://user-images.githubusercontent.com/25653204/218936656-4b003490-40d0-4f63-a490-80a200606b7c.png">


As you can see, it contains four panels that show metrics related to HTTP request handling, as well as one separate gauge panel showing CPU utilization. When panels in a dashboard fall into different thematic areas, it can make sense to organize them into separate panel groups, called rows. As an example, let's organize our panels into two rows: one for request handling metrics and one for resource utilization (currently only CPU usage).

Add a new panel and select "Row" as the panel type:

<img width="889" alt="Screen Shot 2023-02-15 at 12 03 52 AM" src="https://user-images.githubusercontent.com/25653204/218936725-93440992-405f-4c79-a149-5de2e5ea2830.png">

A new row with a default title of "Row title" will now appear at the top of the dashboard, with all five panels grouped under it by default:


Hover over the row and click the cog icon to open the row settings:

<img width="310" alt="Screen Shot 2023-02-15 at 12 04 27 AM" src="https://user-images.githubusercontent.com/25653204/218936815-dfd0d389-7f4a-4bc7-851e-1a2c2b34f382.png">

In the resulting dialog, name the row "HTTP Stats" and click "Update":


<img width="791" alt="Screen Shot 2023-02-15 at 12 05 15 AM" src="https://user-images.githubusercontent.com/25653204/218936924-5eaf12d0-8c2f-435b-884c-197fe9b4c259.png">


Now, insert a second row in the same way and name it "CPU Stats":


<img width="947" alt="Screen Shot 2023-02-15 at 12 05 46 AM" src="https://user-images.githubusercontent.com/25653204/218937026-ca3317ed-91ef-44a2-ac28-e40a89f7cf45.png">


To categorize the CPU gauge correctly, drag the "Average CPU Usage" gauge panel by its title bar and drop it into the "CPU Stats" row. Then, click the title of the "CPU Stats" row to collapse that row and make it draggeable.

Then, drag the "CPU Stats" row by its right-hand-side drag handle underneath the "HTTP Stats" row and click its title again to reopen the row. The final dashboard should look like this:

<img width="941" alt="Screen Shot 2023-02-15 at 12 06 39 AM" src="https://user-images.githubusercontent.com/25653204/218937191-444c9604-a8a2-40e6-ac63-7c229ea465a1.png">


You now know how to group panels into rows to create more organized dashboards.
