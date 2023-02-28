The MacroSteps plugin uses the ability of some firmware to send commands to the host to update information about the running macros. These commands can be included in your "start G-code" on your slicer, or programed in your macros.

**P.S.**: some users are experiencing limitations on the number of characters in Marlin FW. If you have an error similar to this [max lenght issue](https://github.com/SinisterRj/OctoPrint-MacroSteps/issues/2) try to send some M118 commands on Octoprint's Terminal to determine the biggest char length your printer accepts.

All commands must be preceded by "$MS" must have this syntax:

``` 
$MS [command] [argument1]=[value1] [argument2]=[value2] ...
```

The plugin uses two structures: the "macro" and the "step". Each macro has an number ID and a label and can include several steps whose will be arranged by its own number ID, in an increasing order:

1. Macro 1
   1. Step 1
   1. Step 2
   1. Step 3
   1. Step 4

1. Macro 2
   1. Step 1
   1. Step 2
   1. Step 5
   1. Step 6

Keeping this in mind, here are all the available commands:

### ADDSTEP
Include a new step or updates an existing one with a new label in an existing Macro.

Syntax:
```
$MS addstep macroid=[number] step=[number] label="[text]"
```

### CLEARALL
Erase all macros and subsequent steps.

Syntax:
```
$MS clearall
```

### CREATE
Create a MACRO number identifier on the plugin, called "macroid". All the commands or steps to be included on this macro should reference this "macroid".

### FAIL
Define the actual step status to "fail"

Syntax:
```
$MS fail macroid=[number]
```

### MSG
Send a popup message to Octoprint's UI. Messages can be of four different types: info, warning, error or success.

Syntax:
```
$MS msg="[text]" macroid=[number] step=[number] type=[info|warning|error|success]"
```

### NEXTSTEP
Set the actual step status to "done" and set the next one status to "run".

Syntax:
```
$MS nexstep macroid=[number]
```

### RESET
Clear the status of all steps in a macro.

Syntax:
```
$MS reset macroid=[number]
```

### SKIP
Set the actual step status do "skip" and set the next one to "run".

Syntax:
```
$MS skip macroid=[number]
```

### STATUS
Set some step a status. Steps can have four different status: run, done, fail or skip.

Syntax:
```
$MS status=[run|done|fail|skip] macroid=[number] step=[number]
```

# Example:

1. Create a "Print Start" macro with 4 steps:
```
M118 $MS create macroid=1 label="Print Start"
M118 $MS addstep macroid=1 step=1 label="Heat Soak"
M118 $MS addstep macroid=1 step=2 label="Homing"
M118 $MS addstep macroid=1 step=3 label="Bed Level"
M118 $MS addstep macroid=1 step=4 label="Wipe Nozzle"
```

2. Run the "Heat soak" step:
```
M118 $MS nextstep macroid=1
```

3. Run the "Homing" step:
```
M118 $MS nextstep macroid=1
```

4. Skip the "Bed Level" step and send a message to Octoprint UI:
```
M118 $MS SKIP macroid=1
M118 $MS msg="Skipping Bed Leveling..." macroid=1 step=3 type=warning
```

5. Finish the macro:
```
M118 $MS nextstep macroid=1
```

