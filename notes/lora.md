
## Rank and alpha

Rank controls capacity, alpha controls how much of the update lands. The useful
rule I keep: scale alpha with rank instead of tuning both independently
(`alpha = 2 * r` is a sane default).

- clarify the notes/lora notes

- testing note: notes/lora returns none for blank

### Which matrices

Adapting every linear projection fits more of the task but costs memory and
overfits small sets. `q_proj`/`v_proj` is the cheapest useful default; add
`k_proj`/`o_proj` when the task changes style rather than facts.
