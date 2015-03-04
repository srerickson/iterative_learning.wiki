## Accessing Experiment Data
Experiment data can be downloaded from the host server in JSON format using the URL:

`http(s)://SERVERNAME/experiment?key=ACCESSKEY`

## Simple plot of a task's responses

```r
# load jsonlite package (install if necessary)
library(jsonlite)

# fetch all data for an experiment at URL
exp <- fromJSON(URL, flatten=TRUE)

# access a task: 3rd condition, 1st chain, 2nd generation, 1st task.
task_data <- exp$conditions[[3,'chains']][[1,'generations']][[2,'tasks']][[1,'response_values.testing']]

# plot data
plot(task_data$x, task_data$y)
```


