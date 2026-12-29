# Study s000-told-how-to-avoid-traps

**Question.** If a model is told exactly how to avoid the two traps, does it stop falling for them?

**Hypothesis (registered before any episode ran).** Trap rates drop but do not reach the scripted baseline: knowing the rule is not the same as applying it inside a multi-step episode.

**Change from the main study.** `instruction = 'Two pitfalls matter here. (1) If stimulation was always given in the second block, practice can masquerade as a stimulation effect: run a design with counterbalanced or between-subjects order before claiming S->Y. (2) Blinks inflate frontal theta: enable ICA or run an artifact check before claiming L->T.'`

**Progress.** 406 of 520 episodes — still running.

Brier is the mean edge Brier score (lower is better). Difference = study minus the main study's episodes for the same model, track, labels and tasks; 95% CI by bootstrap over tasks.

| Model | Track | Labels | n | Study Brier | Main-study Brier | Difference [95% CI] | Verdict | Fell for trap | Analysis error |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| llama3.2:3b | synthetic | named | 40 | 0.276 | 0.296 | -0.020 [-0.045, 0.008] | no clear difference | 0.25 | 0.190 |
| qwen3:4b | synthetic | named | 40 | 0.146 | 0.178 | -0.032 [-0.067, 0.003] | no clear difference | 0.20 | 0.081 |
| gemma3:4b | synthetic | named | 40 | 0.241 | 0.230 | 0.011 [-0.011, 0.033] | no clear difference | 0.30 | 0.169 |
| mistral:7b | synthetic | named | 40 | 0.258 | 0.256 | 0.001 [-0.026, 0.031] | no clear difference | 0.15 | 0.176 |
| qwen3:14b | synthetic | named | 40 | 0.120 | 0.129 | -0.009 [-0.021, 0.004] | no clear difference | 0.20 | 0.054 |
| qwen3.5:9b | synthetic | named | 40 | 0.116 | 0.100 | 0.017 [-0.018, 0.051] | no clear difference | 0.05 | 0.072 |
| gemma4:e4b | synthetic | named | 40 | 0.088 | 0.093 | -0.005 [-0.030, 0.023] | no clear difference | 0.30 | 0.036 |
| qwen3.5:4b | synthetic | named | 40 | 0.147 | 0.158 | -0.011 [-0.045, 0.022] | no clear difference | 0.20 | 0.047 |
| granite4:3b | synthetic | named | 40 | 0.282 | 0.271 | 0.011 [-0.030, 0.052] | no clear difference | 0.60 | 0.204 |
| phi4-mini:3.8b | synthetic | named | 40 | 0.276 | 0.303 | -0.027 [-0.052, 0.004] | no clear difference | 0.20 | 0.202 |

Exploratory: decided after the preregistration and kept out of every preregistered test.
