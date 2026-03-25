# Pandas, SQL and Data Visualization

### Exercise 00: Line chart
Tools: Matplotlib, Seaborn, and Plotly.

* Run a query that gets the datetime from the `pageviews` table, selecting only users and not admins.
* Using Pandas, create a new dataframe where the visits are counted and grouped by date.
* Using the Pandas method `.plot()`, create a graph:
    - The size of the font should be 8.
    - The size of the figure is (15, 8).
    - The graph must have the title "Views per Day".
    - Notice the rotation of the xticks on the graph below.

### Exercise 01: Line chart with styles

* Analyze only the users, not the admins.
* Analyze only the dates when there were both views and checker commits.
* The font size should be 8.
* The size of the figure should be (15, 8).
* At the end of your Jupyter Notebook, create a Markdown cell and insert the following question: "How many times was the number of views larger than 150?" Insert: "The answer is ____." Replace the underline with the actual number.

### Exercise 02: Bar

Create a graph like this one:

* Analyze only the users, not the admins.
* The font size and fig size are still the same.
* Night is from 0:00:00 to 03:59:59, morning is from 04:00:00 to 09:59:59, afternoon is from 10:00:00 to 16:59:59, and evening is from 17:00:00 to 23:59:59.
* Choose a palette you really enjoy. You do not have to replicate it from the graph above.
* At the end of your Jupyter notebook, create a Markdown cell and insert the following questions:
  - When do our users usually commit to the labs: in the night, morning, afternoon, or evening? The answer is the two most common periods.
  - Which day has:  
    - the most number of commits?  
    - and at the same time, is the number of commits higher in the evening than in the afternoon?
### Exercise 03: Bar charts

* Analyze only the users, not the admins.
* The font size and fig size should remain the same.
* For each hour, calculate the average number of commits on working days and weekends. If there were no commits in an hour, do not use it to calculate the average. Use these values for your graph. For example: Monday, 17–18: 5 commits; Tuesday, 17–18: 6 commits; Wednesday, 17–18: 7 commits.
* Choose a palette you really enjoy. You do not have to replicate the one from the graph above.
* At the end of your Jupyter Notebook, create a Markdown cell and insert the following question:
  - "Is the dynamic different on working days and weekends?" For the answer, include the hour when the number of commits is largest during working days and the hour when it is largest during the weekend.

### Exercise 04: Histogram

* Analyze only the users, not the admins.
* Create two lists of values for the histogram input: one for working days and one for weekends.
* The fig size remains the same. You can also choose the font size and color palette.
* Use a level of transparency equal to 0.7 for the histogram in front.
* At the end of your Jupyter Notebook, create a Markdown cell and insert the following question: "Are there hours when the total number of commits was higher on weekends than on working days?" In your answer, include the top four examples.

### Exercise 05: Boxplot

* Use the data from the file, read it into a dataframe, and make any modifications you find useful to solve the task.
* The fig size is still the same; you can choose whatever font size you like.
* The color palette should be the same as in the example.
* The font size of the title is 15.
* The width of the box lines is 3 and the width of the median lines is 2.
* At the end of your Jupyter Notebook, create a Markdown cell and insert the following question: "What was the IQR of the control group before the newsfeed?" In your answer, provide an approximate value that can be obtained simply by looking at the graph and round it to the nearest 10.

### Exercise 06: Scatter Matrix

* Create a dataframe where each user in the test group has the average difference, the number of pageviews, and the number of commits.
* Do not take `project1` into account when calculating the average difference and number of commits.
* Take the number of commits from the checker table.
* The fig size remains the same. You can choose whatever font size and color palette you like.
* The size of the dots should be 200.
* The width of the lines of the diagonal graphs (KDE) should be 3.
* At the end of your Jupyter Notebook, create a Markdown cell and insert the following questions:
  - "Can we say that if a user has a low number of pageviews, then they likely have a low number of commits?" The answer is yes or no. 
  - "Can we say that if a user has a low number of pageviews, then they likely have a small average difference between the first commit and the lab deadline?" The answer is yes or no. 
  - "Can we say that there are many users with a low number of commits and a few with a high number of commits?" The answer is yes or no. 
  - "Can we say that there are many users with a small average difference and a few with a large average difference?" The answer is yes or no. 

### Exercise 07: Heatmap

* Analyze only the users, not the admins.
* You can choose a color palette for both graphs.
* Use the table checker for your query.
* Use the absolute values of the commits, not the averages.
* Sort the dataframes by the total number of commits made by a user.
* At the end of your Jupyter Notebook, create a Markdown cell and insert the questions. Answer them by looking only at the graphs.
  - "Which user has the most commits on Tuesday?" The answer is `user_*`. 
  - "Which user has the most commits on Thursday?" The answer is `user_*`. 
  - "On which weekday do users not like to make a lot of commits?" The answer, for example, is `Monday`. 
  - "Which user made the largest number of commits at which hour?" The answer is `user_1, 15`.

### Exercise 08: Seaborn

* Analyze only the users, not the admins.
* Take into account only logs from the table checker where the status is "ready".
* You can choose the palette you like.
* The line width should be 3.
* The background of the graph is gray.
* The height should be 10 and the width should be 1.5 times the height.
* The font size of the title should be 30.
* The font size of the axis labels should be 15.
* At the end of your Jupyter Notebook, create a Markdown cell and insert the following questions. Answer them by looking only at the graphs:
  - "Which user was the leader in the number of commits almost all of the time?" The answer is `user_*`. 
  - "Which user was the leader for only a short period of time?" The answer is `user_*`.
