### Assessment
A set of CBS scores belonging to a single participant that were collected at a specific time. Typically, this would be one "time point" of a study. Individual test scores within an assessment can be linked by a variable called `session_id` or `time_point` or `report`. An assessment can contain any number of [tasks](https://github.com/TheOwenLab/cbs-toolkit/wiki/Terminology#task--test), and that depends on the study design and trial setup. The task composition of an assessment is determined by it's [batch](https://github.com/TheOwenLab/cbs-toolkit/wiki/Terminology#batch) name.

### Batch

### Entrypoint (Script)
The command that used to override the default command that is executed when a Docker container is launched. They are often, but not always, synonymous with the name of a script because the entrypoint usually points to an executable script within a Docker container. AKA "script entrypoint".

### Task / Test
One of the twelve cognitive tasks in the Cambridge Brain Sciences battery.

### Trial