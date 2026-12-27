### Say

**Category:**
Dialogue

**Syntax:**

```scorpionengine
Say "Expression" Frames=Expression ForFire Goto Label
```

**Description:**

Print a line of dialogue to the talkpad

Expression: A string expression such as "Hello World"
Frames: The number of frames
ForFire: If this command waits for the user to press fire
Goto: The Destination Label

```scorpionengine

Say "Hello world" Frames=1 ForFire MyLabel

```
