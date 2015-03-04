### Accessing experiment data
Experiment data can be downloaded from the host server in JSON format using the URL:

`http(s)://SERVERNAME/experiment?key=ACCESSKEY`

### Simple plot of a task response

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

### Plot Target Values
```r
# add target values (i.e., selection criteria) to the plot generated above
target_values <- exp$conditions[[3,'target_values']]
points(target_values$x, target_values$y, col="red")
```

### Plot Starting Value
```r
# add task's start values to the plot
start_values <- exp$conditions[[3,'chains']][[1,'generations']][[2,'tasks']][[1,'_start_values.testing']]
points(start_values$x, start_values$y, col="blue")
```
