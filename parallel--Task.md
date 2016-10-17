# `<parallel/>` Task

The __`parallel`__ task is the primary addition made by pNAnt.  This task allows you to call multiple targets simultaneously.  All child items of the task started simultaneously.  The `parallel` task will complete only once all child items are completed.
The task has the following attributes (there are no required attributes):

### Optional Attributes:
* __`name`__: Allows you to give a name to the task.  This serves both to increase build script readability and is also used by pNAnt when logging to the console.  
* __`description`__: Allows you to describe this task to improve buildscript readability.  Unlike `name`, the value of this attribute is ignored by pNAnt.  
* __`forceSequential`__: A boolean value that, when evaluated to `true`, foreces this `parallal` task to execute each target in order, rather than in parallel, thereby disabling any parallalization.  This is useful if you would like to run targets in parallel only under certain circumstances.  _The default value is `false`, obviously_.  
* __`cacophony`__: A boolean value that, when evaluated to `true`, makes all children of this `parallel` task output their log messages immediately as they happen.  See [here](Logging-Parallel-Activities) for more information about cacophony logging.  The use of this attribute is not recommended.  _The default value is `false`_.  
* __`if`__: Same as the `if` attrubute of other NAnt tasks.
* __`unless`__: Same as the `unless` attrubute of other NAnt tasks.
* __'failonerror`__: Same as the `failonerror` of other NAnt tasks.

## Nested Elements
The `parallel` task supports three nested element types which are used to specify the actions that should be performed in parallel:

* [`<pcall/>`](#pcall)
* [`<sequence/>`](#sequence)
* [`<parallel/>`](#parallel)

#### __`<pcall>`__
The `pcall` element is the the most important element within the `<parallel>`' task.  It specifies a target to perform in parallel.  The `pcall` element has one required attrubute, __`target`__, which specifies the name of the target.  In addition, the __`if`__ and __`unless`__ attributes are supported and behave as expected.

#### __`<sequence>`__
The `sequence` task specifies targets that are to be run in sequence, but the sequence as a whole can be run in parallel with other children on this __`<parallel>`__.  See the [examples section](#examples) below and the [sequence](sequence--task) page for more information.

#### __`<parallel/>`__
A `parallel` task can contain other nested `parallel` tasks.  This serves no direct purpose other than to allow for logical groupings in the build script.  All targets within a nested parallel are executed at the same time as the `pcall`s in the parent task.

## Examples

A simple example that calls three targets in parallel.  The parallel has a name and description, neither of which are required.

```
<parallel name="Simple Example" description="This is a simple example">
    <pcall target="target_alpha"/>
    <pcall target="${target_name}" if="${some_condition}" />
    <pcall target="target_charlie" unless="${some_condition"/>
</parallel>
```

The following shows the use of the nested `sequence` task.  In this example, TargetX will start at the same time as TargetA and TargetB.  Once TargetX completes, TargetY will start.  Once TargetY finishes. TargetZ will start.  

```
<parallel>
    <pcall target="targetA"/>
    <sequence description="This will start at the same time as targetA and TargetB">
        <pcall target="targetX"/>
        <pcall target="targetY"/>
        <pcall target="targetZ"/>
    </sequence>
    <pcall target="targetB"/>
</parallel>
```

Sequence tasks can themselves have `parallel` and `sequence` tasks within them.  Here is a more complicated example.  In this examples, all the "X" targets will start at the same time and all of the "Y" targets will start simultaneously once X3 finishes.

```
<parallel>
    <pcall target="X1"/>
    <sequence>
        <parallel>
            <pcall target="X2"/>
            <pcall target="X3"/>
        </parallel>        
        <parallel>
            <pcall target="Y1"/>
            <pcall target="Y2"/>
            <sequence>
                <pcall target="Y3"/>
                <parallel>
                    <pcall target="Z1"/>
                    <pcall target="Z2"/>
                </parallel>
            </sequence>
        </parallel>        
    </sequence>
</parallel>
```