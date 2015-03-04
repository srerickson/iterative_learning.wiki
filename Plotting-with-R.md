## Accessing Experiment JSON
Experiment data can be downloaded from the host server in JSON format using the URL:

`http:/SERVERNAME/experiment?key=ACCESSKEY`

## plotting response values from a single task

```r
# load jsonlite package (install if necessary)
> library(jsonlite)

# fetch all data for an experiment at URL
exp <- fromJSON(URL)$conditions

# access a task: 3rd condition, 1st chain, 2nd generation, 1st task.
> task_data <- exp[[3,'chains']][['1','generations']][[2,'tasks']][[1,'response_values.testing']]

# plot data
plot(task_data$x, task_data$y)
```