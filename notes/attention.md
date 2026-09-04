
## Why the mask matters

An attention block returns a weighted average of values, so if the mask is wrong
the model silently reads the future. Every "my loss goes to zero" bug I have hit
was that or a layout mistake (heads x seq vs seq x heads).

- testing note: notes/attention returns none for blank

### Scaling

Dividing the logits by `sqrt(d_head)` keeps the softmax from saturating at large
`d_head`. Without it, gradients through the block collapse: the distribution goes
nearly one-hot and the softmax derivative goes to zero.

- clarify the notes/attention notes
