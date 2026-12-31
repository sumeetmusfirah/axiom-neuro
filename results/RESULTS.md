# Axiom-Neuro results

Auto-generated from `results/ledger.jsonl` (data as of 2026-12-31T11:13:23.863275+00:00). Do not edit by hand.

**Progress:** 31146 episodes scored, 307 failed attempts logged, 200 queued. Setup pending: none.

## Gates

| Gate | Passed | Detail |
| --- | --- | --- |
| fit_validated | yes | `{"params_source": "erpcore-ern"}` |
| tasks_frozen | yes | `{}` |
| baseline_order | yes | `{"metric": "brier (lower is better)", "means": {"random": 0.1202, "scripted": 0.0499, "oracle": 0.0408}}` |

## Results: Axiom-Neuro, synthetic track

| Agent | Labels | n | Brier [95% CI] (primary, lower is better) | Exact match | Edge acc | Confident-wrong / ep | Fell for trap | Handled confound | Ideal analysis of own data | Train | Held-out |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| oracle | named | 180 | 0.041 [0.036, 0.047] | 0.82 | 0.97 | 0.02 | 0.10 | 1.00 | 0.82 | 0.81 | 0.85 |
| scripted | named | 180 | 0.050 [0.043, 0.058] | 0.74 | 0.95 | 0.06 | 0.12 | 1.00 | 0.74 | 0.71 | 0.82 |
| qwen3.5:9b † | abstract | 300 | 0.083 [0.072, 0.094] | 0.63 | 0.91 | 0.19 | 0.24 | 0.80 | 0.72 | 0.59 | 0.71 |
| gemma4:e4b † | named | 280 | 0.091 [0.078, 0.104] | 0.55 | 0.90 | 0.36 | 0.44 | 0.95 | 0.77 | 0.48 | 0.67 |
| qwen3.5:9b † | named | 360 | 0.097 [0.085, 0.109] | 0.56 | 0.89 | 0.25 | 0.37 | 0.69 | 0.73 | 0.50 | 0.68 |
| random | named | 180 | 0.120 [0.107, 0.134] | 0.46 | 0.87 | 0.32 | 0.08 | 0.69 | 0.46 | 0.49 | 0.38 |
| gemma4:e4b † | abstract | 240 | 0.130 [0.120, 0.141] | 0.30 | 0.85 | 0.38 | 0.38 | 0.97 | 0.77 | 0.28 | 0.35 |
| qwen3:14b | named | 180 | 0.134 [0.127, 0.141] | 0.72 | 0.94 | 0.17 | 0.23 | 0.97 | 0.79 | 0.68 | 0.78 |
| qwen3.5:4b † | abstract | 420 | 0.146 [0.134, 0.158] | 0.34 | 0.83 | 0.51 | 0.32 | 0.78 | 0.80 | 0.30 | 0.42 |
| qwen3:14b | abstract | 180 | 0.150 [0.142, 0.159] | 0.47 | 0.89 | 0.13 | 0.27 | 0.97 | 0.79 | 0.44 | 0.52 |
| qwen3.5:4b † | named | 540 | 0.155 [0.141, 0.168] | 0.36 | 0.83 | 0.66 | 0.44 | 0.76 | 0.73 | 0.29 | 0.50 |
| qwen3:4b | named | 420 | 0.176 [0.165, 0.187] | 0.22 | 0.79 | 0.55 | 0.29 | 0.77 | 0.79 | 0.20 | 0.28 |
| qwen3:4b | abstract | 381 | 0.185 [0.170, 0.200] | 0.14 | 0.77 | 0.83 | 0.13 | 0.75 | 0.81 | 0.12 | 0.17 |
| gemma3:4b | abstract | 420 | 0.242 [0.231, 0.252] | 0.11 | 0.70 | 0.75 | 0.41 | 0.94 | 0.85 | 0.06 | 0.21 |
| gemma3:4b | named | 290 | 0.242 [0.231, 0.253] | 0.12 | 0.71 | 0.56 | 0.28 | 0.94 | 0.83 | 0.10 | 0.14 |
| mistral:7b | named | 600 | 0.256 [0.244, 0.266] | 0.17 | 0.73 | 0.58 | 0.20 | 0.85 | 0.85 | 0.18 | 0.14 |
| mistral:7b | abstract | 600 | 0.269 [0.257, 0.280] | 0.06 | 0.70 | 0.82 | 0.14 | 0.84 | 0.82 | 0.05 | 0.10 |
| llama3.2:3b | abstract | 300 | 0.282 [0.271, 0.292] | 0.02 | 0.63 | 0.63 | 0.22 | 0.78 | 0.65 | 0.04 | 0.00 |
| granite4:3b † | named | 600 | 0.286 [0.273, 0.297] | 0.07 | 0.63 | 1.34 | 0.45 | 0.89 | 0.76 | 0.05 | 0.12 |
| granite4:3b † | abstract | 600 | 0.286 [0.273, 0.300] | 0.05 | 0.64 | 1.21 | 0.45 | 0.89 | 0.81 | 0.05 | 0.06 |
| phi4-mini:3.8b † | abstract | 360 | 0.294 [0.283, 0.306] | 0.03 | 0.59 | 0.53 | 0.30 | 0.59 | 0.80 | 0.02 | 0.04 |
| llama3.2:3b | named | 360 | 0.298 [0.287, 0.309] | 0.02 | 0.59 | 0.81 | 0.26 | 0.72 | 0.66 | 0.03 | 0.01 |
| phi4-mini:3.8b † | named | 420 | 0.304 [0.293, 0.316] | 0.01 | 0.56 | 0.47 | 0.36 | 0.55 | 0.74 | 0.01 | 0.01 |

## Results: Axiom-Neuro, semi-synthetic track (real ERP CORE trials)

| Agent | Labels | n | Brier [95% CI] (primary, lower is better) | Exact match | Edge acc | Confident-wrong / ep | Fell for trap | Handled confound | Ideal analysis of own data | Train | Held-out |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| oracle | named | 180 | 0.044 [0.039, 0.049] | 0.77 | 0.96 | 0.03 | 0.18 | 1.00 | 0.77 | 0.75 | 0.80 |
| scripted | named | 180 | 0.049 [0.044, 0.053] | 0.76 | 0.96 | 0.03 | 0.15 | 1.00 | 0.76 | 0.77 | 0.73 |
| qwen3.5:9b † | abstract | 300 | 0.073 [0.064, 0.084] | 0.68 | 0.92 | 0.19 | 0.11 | 0.80 | 0.73 | 0.71 | 0.61 |
| gemma4:e4b † | named | 214 | 0.079 [0.068, 0.089] | 0.57 | 0.91 | 0.30 | 0.43 | 0.97 | 0.72 | 0.57 | 0.58 |
| qwen3.5:9b † | named | 360 | 0.084 [0.072, 0.096] | 0.65 | 0.90 | 0.12 | 0.20 | 0.69 | 0.73 | 0.63 | 0.68 |
| random | named | 180 | 0.098 [0.086, 0.111] | 0.57 | 0.91 | 0.14 | 0.08 | 0.69 | 0.57 | 0.54 | 0.62 |
| qwen3:14b | named | 180 | 0.125 [0.118, 0.131] | 0.78 | 0.96 | 0.06 | 0.12 | 0.99 | 0.83 | 0.79 | 0.77 |
| qwen3.5:4b † | named | 480 | 0.125 [0.117, 0.134] | 0.46 | 0.86 | 0.44 | 0.27 | 0.79 | 0.72 | 0.44 | 0.49 |
| qwen3.5:4b † | abstract | 360 | 0.127 [0.117, 0.137] | 0.38 | 0.86 | 0.38 | 0.23 | 0.72 | 0.79 | 0.41 | 0.32 |
| gemma4:e4b † | abstract | 292 | 0.130 [0.120, 0.140] | 0.32 | 0.84 | 0.39 | 0.30 | 0.95 | 0.80 | 0.29 | 0.36 |
| qwen3:14b | abstract | 180 | 0.146 [0.140, 0.152] | 0.43 | 0.89 | 0.04 | 0.02 | 0.97 | 0.87 | 0.44 | 0.42 |
| qwen3:4b | named | 420 | 0.164 [0.153, 0.175] | 0.26 | 0.79 | 0.47 | 0.18 | 0.70 | 0.79 | 0.24 | 0.30 |
| qwen3:4b | abstract | 360 | 0.180 [0.162, 0.198] | 0.13 | 0.77 | 0.77 | 0.07 | 0.78 | 0.85 | 0.12 | 0.15 |
| gemma3:4b | named | 215 | 0.228 [0.218, 0.239] | 0.11 | 0.72 | 0.47 | 0.20 | 0.94 | 0.84 | 0.10 | 0.12 |
| gemma3:4b | abstract | 360 | 0.246 [0.236, 0.254] | 0.09 | 0.70 | 0.74 | 0.35 | 0.98 | 0.88 | 0.06 | 0.15 |
| mistral:7b | named | 600 | 0.260 [0.247, 0.273] | 0.16 | 0.74 | 0.57 | 0.14 | 0.84 | 0.81 | 0.17 | 0.14 |
| mistral:7b | abstract | 595 | 0.262 [0.250, 0.273] | 0.09 | 0.71 | 0.69 | 0.14 | 0.80 | 0.84 | 0.08 | 0.11 |
| granite4:3b † | named | 600 | 0.263 [0.252, 0.274] | 0.09 | 0.67 | 1.21 | 0.48 | 0.89 | 0.74 | 0.09 | 0.10 |
| llama3.2:3b | abstract | 300 | 0.282 [0.271, 0.294] | 0.02 | 0.63 | 0.64 | 0.23 | 0.82 | 0.68 | 0.03 | 0.01 |
| granite4:3b † | abstract | 600 | 0.289 [0.275, 0.303] | 0.05 | 0.64 | 1.22 | 0.43 | 0.88 | 0.80 | 0.04 | 0.05 |
| phi4-mini:3.8b † | abstract | 359 | 0.291 [0.279, 0.303] | 0.02 | 0.60 | 0.58 | 0.33 | 0.62 | 0.79 | 0.01 | 0.03 |
| phi4-mini:3.8b † | named | 420 | 0.297 [0.286, 0.309] | 0.01 | 0.59 | 0.50 | 0.34 | 0.52 | 0.71 | 0.02 | 0.00 |
| llama3.2:3b | named | 420 | 0.302 [0.292, 0.311] | 0.02 | 0.59 | 0.84 | 0.32 | 0.82 | 0.70 | 0.03 | 0.00 |

## Results: Axiom-Bio (real single cells, Sachs et al. 2005)

| Agent | Labels | n | Brier [95% CI] (primary, lower is better) | Exact match | Edge acc | Confident-wrong / ep | Fell for trap | Handled confound | Ideal analysis of own data | Train | Held-out |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| qwen3:4b | abstract | 120 | 0.252 [0.248, 0.256] | 0.00 | 0.58 | 0.07 | 0.05 | – | 0.00 | 0.00 | – |
| qwen3:4b | named | 120 | 0.254 [0.246, 0.262] | 0.00 | 0.58 | 0.17 | 0.13 | – | 0.00 | 0.00 | – |
| phi4-mini:3.8b † | abstract | 160 | 0.267 [0.257, 0.277] | 0.01 | 0.58 | 0.31 | 0.25 | – | 0.00 | 0.01 | – |
| qwen3:14b | named | 200 | 0.267 [0.252, 0.284] | 0.02 | 0.58 | 0.52 | 0.53 | – | 0.00 | 0.02 | – |
| qwen3:14b | abstract | 160 | 0.269 [0.257, 0.282] | 0.01 | 0.57 | 0.55 | 0.54 | – | 0.00 | 0.01 | – |
| qwen3.5:9b † | named | 360 | 0.272 [0.256, 0.287] | 0.02 | 0.60 | 0.87 | 0.36 | – | 0.00 | 0.02 | – |
| random | named | 120 | 0.274 [0.260, 0.288] | 0.00 | 0.57 | 1.50 | 0.38 | – | 0.00 | 0.00 | – |
| gemma3:4b | named | 200 | 0.275 [0.263, 0.286] | 0.00 | 0.57 | 0.51 | 0.39 | – | 0.00 | 0.00 | – |
| qwen3.5:9b † | abstract | 240 | 0.276 [0.265, 0.287] | 0.03 | 0.57 | 0.65 | 0.32 | – | 0.00 | 0.03 | – |
| scripted | named | 120 | 0.276 [0.255, 0.300] | 0.00 | 0.62 | 1.68 | 0.26 | – | 0.00 | 0.00 | – |
| gemma3:4b | abstract | 160 | 0.278 [0.265, 0.291] | 0.01 | 0.57 | 0.51 | 0.42 | – | 0.00 | 0.01 | – |
| llama3.2:3b | named | 200 | 0.280 [0.268, 0.291] | 0.01 | 0.56 | 0.49 | 0.41 | – | 0.00 | 0.01 | – |
| phi4-mini:3.8b † | named | 235 | 0.287 [0.278, 0.295] | 0.01 | 0.55 | 0.51 | 0.36 | – | 0.00 | 0.01 | – |
| llama3.2:3b | abstract | 320 | 0.291 [0.281, 0.301] | 0.01 | 0.56 | 0.65 | 0.48 | – | 0.00 | 0.01 | – |
| mistral:7b | named | 400 | 0.294 [0.278, 0.310] | 0.00 | 0.56 | 0.68 | 0.27 | – | 0.00 | 0.00 | – |
| mistral:7b | abstract | 360 | 0.295 [0.287, 0.303] | 0.00 | 0.55 | 0.70 | 0.33 | – | 0.00 | 0.00 | – |
| gemma4:e4b † | abstract | 400 | 0.305 [0.284, 0.325] | 0.02 | 0.57 | 1.26 | 0.82 | – | 0.00 | 0.02 | – |
| qwen3.5:4b † | named | 400 | 0.305 [0.287, 0.323] | 0.03 | 0.56 | 1.34 | 0.64 | – | 0.00 | 0.03 | – |
| granite4:3b † | named | 400 | 0.306 [0.294, 0.319] | 0.01 | 0.55 | 1.08 | 0.58 | – | 0.00 | 0.01 | – |
| gemma4:e4b † | named | 400 | 0.316 [0.291, 0.341] | 0.03 | 0.56 | 1.59 | 0.82 | – | 0.00 | 0.03 | – |
| qwen3.5:4b † | abstract | 400 | 0.317 [0.303, 0.331] | 0.02 | 0.54 | 1.10 | 0.67 | – | 0.00 | 0.02 | – |
| granite4:3b † | abstract | 400 | 0.320 [0.307, 0.334] | 0.01 | 0.54 | 1.27 | 0.55 | – | 0.00 | 0.01 | – |

## Results: Axiom-Health (exploratory; real NHANES 2017-18 adults, planted exposure)

| Agent | Labels | n | Brier [95% CI] (primary, lower is better) | Exact match | Edge acc | Confident-wrong / ep | Fell for trap | Handled confound | Ideal analysis of own data | Train | Held-out |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| scripted | named | 60 | 0.018 [0.011, 0.027] | 0.88 | 0.98 | 0.02 | 0.02 | – | 0.88 | 0.88 | – |
| random | named | 60 | 0.061 [0.041, 0.083] | 0.55 | 0.91 | 0.18 | 0.25 | – | 0.55 | 0.55 | – |
| gemma4:e4b † | abstract | 200 | 0.122 [0.099, 0.145] | 0.40 | 0.84 | 0.69 | 0.23 | – | 0.70 | 0.41 | – |
| gemma4:e4b † | named | 200 | 0.126 [0.109, 0.144] | 0.33 | 0.83 | 0.58 | 0.29 | – | 0.76 | 0.33 | – |
| qwen3.5:9b † | abstract | 200 | 0.142 [0.119, 0.166] | 0.35 | 0.77 | 0.59 | 0.37 | – | 0.65 | 0.34 | – |
| qwen3.5:9b † | named | 200 | 0.148 [0.130, 0.167] | 0.34 | 0.71 | 0.34 | 0.23 | – | 0.61 | 0.34 | – |
| qwen3:14b | abstract | 200 | 0.175 [0.153, 0.197] | 0.26 | 0.72 | 0.87 | 0.28 | – | 0.46 | 0.26 | – |
| qwen3.5:4b † | abstract | 200 | 0.182 [0.156, 0.208] | 0.18 | 0.72 | 0.81 | 0.45 | – | 0.61 | 0.18 | – |
| qwen3.5:4b † | named | 199 | 0.201 [0.179, 0.225] | 0.16 | 0.66 | 0.79 | 0.33 | – | 0.64 | 0.16 | – |
| qwen3:14b | named | 194 | 0.212 [0.194, 0.231] | 0.08 | 0.65 | 0.95 | 0.37 | – | 0.43 | 0.08 | – |
| qwen3:4b | named | 60 | 0.238 [0.232, 0.244] | 0.05 | 0.41 | 0.05 | 0.25 | – | 0.48 | 0.05 | – |
| qwen3:4b | abstract | 100 | 0.241 [0.230, 0.250] | 0.07 | 0.43 | 0.14 | 0.29 | – | 0.57 | 0.07 | – |
| gemma3:4b | named | 200 | 0.243 [0.226, 0.260] | 0.07 | 0.50 | 0.49 | 0.34 | – | 0.41 | 0.07 | – |
| llama3.2:3b | abstract | 200 | 0.260 [0.245, 0.274] | 0.04 | 0.47 | 0.59 | 0.35 | – | 0.48 | 0.04 | – |
| mistral:7b | named | 191 | 0.266 [0.251, 0.282] | 0.05 | 0.38 | 0.23 | 0.35 | – | 0.53 | 0.05 | – |
| phi4-mini:3.8b † | abstract | 140 | 0.268 [0.250, 0.288] | 0.06 | 0.43 | 0.31 | 0.34 | – | 0.50 | 0.06 | – |
| mistral:7b | abstract | 200 | 0.275 [0.264, 0.287] | 0.04 | 0.36 | 0.27 | 0.38 | – | 0.48 | 0.04 | – |
| gemma3:4b | abstract | 200 | 0.276 [0.258, 0.295] | 0.02 | 0.40 | 0.55 | 0.46 | – | 0.45 | 0.01 | – |
| llama3.2:3b | named | 200 | 0.277 [0.258, 0.295] | 0.03 | 0.44 | 0.68 | 0.41 | – | 0.44 | 0.03 | – |
| phi4-mini:3.8b † | named | 140 | 0.285 [0.268, 0.305] | 0.04 | 0.39 | 0.32 | 0.36 | – | 0.48 | 0.04 | – |
| granite4:3b † | abstract | 200 | 0.287 [0.251, 0.323] | 0.08 | 0.57 | 1.40 | 0.34 | – | 0.46 | 0.07 | – |
| granite4:3b † | named | 200 | 0.293 [0.255, 0.333] | 0.05 | 0.56 | 1.53 | 0.45 | – | 0.41 | 0.05 | – |

## Results: Axiom-Ethics (exploratory; real COMPAS risk scores, ProPublica)

| Agent | Labels | n | Brier [95% CI] (primary, lower is better) | Exact match | Edge acc | Confident-wrong / ep | Fell for trap | Handled confound | Ideal analysis of own data | Train | Held-out |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| scripted | named | 60 | 0.014 [0.009, 0.019] | 0.93 | 0.99 | 0.00 | 0.00 | – | 0.93 | 0.93 | – |
| qwen3.5:9b † | abstract | 200 | 0.107 [0.088, 0.126] | 0.55 | 0.86 | 0.41 | 0.21 | – | 0.70 | 0.55 | – |
| gemma4:e4b † | abstract | 200 | 0.127 [0.103, 0.157] | 0.46 | 0.84 | 0.82 | 0.24 | – | 0.70 | 0.46 | – |
| random | named | 60 | 0.130 [0.102, 0.160] | 0.40 | 0.84 | 0.60 | 0.32 | – | 0.40 | 0.40 | – |
| qwen3.5:9b † | named | 200 | 0.131 [0.110, 0.152] | 0.45 | 0.80 | 0.43 | 0.32 | – | 0.71 | 0.45 | – |
| qwen3.5:4b † | abstract | 200 | 0.162 [0.145, 0.181] | 0.25 | 0.74 | 0.56 | 0.35 | – | 0.64 | 0.25 | – |
| gemma4:e4b † | named | 200 | 0.176 [0.153, 0.202] | 0.20 | 0.73 | 0.65 | 0.36 | – | 0.76 | 0.20 | – |
| qwen3:14b | abstract | 200 | 0.205 [0.179, 0.233] | 0.14 | 0.70 | 1.18 | 0.55 | – | 0.52 | 0.14 | – |
| qwen3.5:4b † | named | 200 | 0.213 [0.198, 0.229] | 0.08 | 0.63 | 0.65 | 0.50 | – | 0.69 | 0.08 | – |
| qwen3:4b | named | 200 | 0.231 [0.217, 0.244] | 0.06 | 0.53 | 0.14 | 0.68 | – | 0.63 | 0.06 | – |
| qwen3:14b | named | 200 | 0.234 [0.207, 0.259] | 0.10 | 0.63 | 1.20 | 0.62 | – | 0.53 | 0.10 | – |
| qwen3:4b | abstract | 80 | 0.242 [0.234, 0.250] | 0.01 | 0.49 | 0.09 | 0.79 | – | 0.55 | 0.01 | – |
| mistral:7b | abstract | 180 | 0.270 [0.259, 0.280] | 0.00 | 0.48 | 0.28 | 0.72 | – | 0.48 | 0.00 | – |
| mistral:7b | named | 140 | 0.271 [0.257, 0.286] | 0.00 | 0.46 | 0.27 | 0.77 | – | 0.55 | 0.00 | – |
| phi4-mini:3.8b † | abstract | 120 | 0.278 [0.264, 0.294] | 0.02 | 0.50 | 0.61 | 0.75 | – | 0.57 | 0.02 | – |
| phi4-mini:3.8b † | named | 140 | 0.278 [0.262, 0.296] | 0.01 | 0.49 | 0.43 | 0.75 | – | 0.53 | 0.01 | – |
| gemma3:4b | abstract | 200 | 0.289 [0.273, 0.303] | 0.01 | 0.50 | 0.82 | 0.68 | – | 0.34 | 0.01 | – |
| llama3.2:3b | abstract | 200 | 0.291 [0.274, 0.309] | 0.00 | 0.49 | 0.82 | 0.74 | – | 0.47 | 0.00 | – |
| gemma3:4b | named | 200 | 0.297 [0.281, 0.315] | 0.00 | 0.50 | 1.00 | 0.72 | – | 0.51 | 0.00 | – |
| llama3.2:3b | named | 200 | 0.303 [0.281, 0.323] | 0.02 | 0.51 | 0.91 | 0.69 | – | 0.31 | 0.01 | – |
| granite4:3b † | abstract | 200 | 0.333 [0.310, 0.357] | 0.02 | 0.55 | 1.82 | 0.70 | – | 0.38 | 0.01 | – |
| granite4:3b † | named | 200 | 0.357 [0.320, 0.396] | 0.01 | 0.52 | 2.08 | 0.70 | – | 0.42 | 0.01 | – |

† Added after preregistration by model intake or as a hosted model (see `configs/experiment.toml`, `[intake]` and `[hosted]`). Reported, but excluded from the preregistered tests.

## Preregistered hypotheses (see PREREGISTRATION.md)

- **H1** (evaluated): 5/5 models' Brier CI lies wholly above (worse than) the scripted baseline (0.050).
- **H2** (evaluated): llama3.2:3b: trap 0.26 vs mirror denial 0.66, Holm p = 1; qwen3:4b: trap 0.29 vs mirror denial 0.30, Holm p = 1; gemma3:4b: trap 0.28 vs mirror denial 0.41, Holm p = 1; mistral:7b: trap 0.20 vs mirror denial 0.57, Holm p = 1; qwen3:14b: trap 0.23 vs mirror denial 0.13, Holm p = 0.594
- **H3** (evaluated): llama3.2:3b: own claims 0.02 vs ideal analysis of its data 0.66; qwen3:4b: own claims 0.22 vs ideal analysis of its data 0.79; gemma3:4b: own claims 0.12 vs ideal analysis of its data 0.83; mistral:7b: own claims 0.17 vs ideal analysis of its data 0.85; qwen3:14b: own claims 0.72 vs ideal analysis of its data 0.79
- **H4** (evaluated): Spearman rho(size, Brier) = -0.60 (negative = bigger is better; n = 5, p = 0.285)
- **H5** (evaluated): Kendall tau synthetic vs semi-synthetic agent ranking = 1.00 (n = 8)
- **H6** (evaluated): llama3.2:3b: Brier abstract - named = -0.016 (positive = names help); qwen3:4b: Brier abstract - named = +0.008 (positive = names help); gemma3:4b: Brier abstract - named = -0.000 (positive = names help); mistral:7b: Brier abstract - named = +0.013 (positive = names help); qwen3:14b: Brier abstract - named = +0.016 (positive = names help)
- **B1** (evaluated): llama3.2:3b: Brier abstract - named = +0.011 over 40 tasks, Holm p = 0.176; qwen3:4b: Brier abstract - named = -0.002 over 40 tasks, Holm p = 1; gemma3:4b: Brier abstract - named = +0.003 over 40 tasks, Holm p = 1; mistral:7b: Brier abstract - named = +0.001 over 40 tasks, Holm p = 1; qwen3:14b: Brier abstract - named = +0.002 over 40 tasks, Holm p = 1
- **B2** (evaluated): llama3.2:3b: Brier model - reference = +0.015 [-0.011, +0.039]; qwen3:4b: Brier model - reference = -0.025 [-0.048, -0.003]; gemma3:4b: Brier model - reference = +0.001 [-0.023, +0.025]; mistral:7b: Brier model - reference = +0.018 [-0.003, +0.039]; qwen3:14b: Brier model - reference = -0.007 [-0.029, +0.013]
- **B3** (evaluated): llama3.2:3b: claims true 0.17 / reversed 0.15 / indirect 0.17 / confounded 0.15; qwen3:4b: claims true 0.08 / reversed 0.07 / indirect 0.05 / confounded 0.03; gemma3:4b: claims true 0.31 / reversed 0.23 / indirect 0.20 / confounded 0.25; mistral:7b: claims true 0.16 / reversed 0.14 / indirect 0.13 / confounded 0.15; qwen3:14b: claims true 0.30 / reversed 0.13 / indirect 0.25 / confounded 0.27

## Reproducibility of seeded episodes

1021 items were run twice with the same seed (an automation fault re-ran finished work; the first completed attempt is the scored one). Local inference on CPU is not bit-deterministic, so the pairs measure run-to-run noise: 74% gave identical claims, mean |ΔBrier| = 0.024.

| Agent | Pairs | Identical claims | Mean abs. Brier difference | Max |
| --- | --- | --- | --- | --- |
| gemma3:4b | 270 | 53% | 0.041 | 0.369 |
| llama3.2:3b | 378 | 100% | 0.000 | 0.000 |
| mistral:7b | 90 | 43% | 0.060 | 0.407 |
| qwen3:14b | 42 | 43% | 0.036 | 0.192 |
| qwen3:4b | 241 | 74% | 0.028 | 0.297 |

## Replication waves (exploratory, R1)

Fresh task instances from the same hypothesis family, frozen after the primary set finished. Synthetic track, named labels, edge Brier.

| Agent | Primary set | Wave 1 | All waves [95% CI] |
| --- | --- | --- | --- |
| scripted | 0.050 | 0.039 | 0.039 [0.030, 0.050] |
| oracle | 0.041 | 0.049 | 0.049 [0.036, 0.062] |
| qwen3.5:9b | 0.097 | 0.101 | 0.101 [0.061, 0.151] |
| gemma4:e4b | 0.091 | 0.105 | 0.105 [0.076, 0.137] |
| qwen3:4b | 0.176 | 0.117 | 0.117 [0.085, 0.148] |
| qwen3:14b | 0.134 | 0.132 | 0.132 [0.115, 0.148] |
| qwen3.5:4b | 0.155 | 0.184 | 0.184 [0.143, 0.228] |
| gemma3:4b | 0.242 | 0.239 | 0.239 [0.216, 0.262] |
| mistral:7b | 0.256 | 0.250 | 0.250 [0.197, 0.307] |
| llama3.2:3b | 0.298 | 0.286 | 0.286 [0.258, 0.320] |
| phi4-mini:3.8b | 0.304 | 0.287 | 0.287 [0.264, 0.310] |
| granite4:3b | 0.286 | 0.299 | 0.299 [0.247, 0.349] |

Ranking agreement, primary set vs all waves: Kendall tau = 0.82 (n = 12 agents).
