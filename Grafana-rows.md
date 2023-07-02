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
