
## Why the mask matters

An attention block returns a weighted average of values, so if the mask is wrong
the model silently reads the future. Every "my loss goes to zero" bug I have hit
was that or a layout mistake (heads x seq vs seq x heads).

- testing note: notes/attention returns none for blank
