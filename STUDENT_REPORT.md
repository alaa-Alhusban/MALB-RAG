# Student-written held-out set (student46)

Frozen configuration `2c41c8c1b783ca59…`, registered 2026-12-17T14:03:53 before any metric.

46 needs (28 answerable), one natural question each; university named in 0 questions; vote filter chose the right university for 17% of questions.

## Retrieval, answerable needs (need level)

| variant | n_needs | ndcg@10 | mrr@10 | recall@5 | recall@10 |
|---|---|---|---|---|---|
| MALB_v4 | 28 | 0.288 | 0.322 | 0.429 | 0.607 |
| MALB_v4_profilefilter | 28 | 0.647 | 0.724 | 0.893 | 0.929 |
| MALB_v4_votefilter | 28 | 0.145 | 0.186 | 0.214 | 0.321 |
| dense_rerank50 | 28 | 0.270 | 0.300 | 0.536 | 0.643 |
| dense_rerank50_profilefilter | 28 | 0.596 | 0.722 | 0.821 | 0.893 |
| dense_trans_rerank50 | 28 | 0.307 | 0.345 | 0.571 | 0.679 |
| dense_trans_rerank50_profilefilter | 28 | 0.629 | 0.720 | 0.821 | 0.893 |

## By query language (nDCG@10)

| variant | all | ar | en | mix |
|---|---|---|---|---|
| MALB_v4 | 0.288 | 0.283 | 0.407 | 0.159 |
| MALB_v4_profilefilter | 0.647 | 0.634 | 0.879 | 0.414 |
| MALB_v4_votefilter | 0.145 | 0.187 | 0.147 | 0.000 |
| dense_rerank50 | 0.270 | 0.235 | 0.350 | 0.295 |
| dense_rerank50_profilefilter | 0.596 | 0.545 | 0.823 | 0.496 |
| dense_trans_rerank50 | 0.307 | 0.268 | 0.347 | 0.395 |
| dense_trans_rerank50_profilefilter | 0.629 | 0.575 | 0.892 | 0.496 |

## Share of top-5 passages from another university

| variant | unanswerable | answerable |
|---|---|---|
| MALB_v4 | 0.967 | 0.771 |
| MALB_v4_profilefilter | 0.000 | 0.000 |
| MALB_v4_votefilter | 0.889 | 0.771 |
| dense_rerank50 | 0.989 | 0.700 |
| dense_rerank50_profilefilter | 0.000 | 0.000 |
| dense_trans_rerank50 | 0.978 | 0.693 |
| dense_trans_rerank50_profilefilter | 0.000 | 0.000 |

## Paired contrasts (nDCG@10, need level)

| family | qlang | comparison | n_needs | a_mean | b_mean | mean_diff | ci_low | ci_high | n_improved | n_worsened | p_signflip | p_holm |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| primary | all | MALB_v4_profilefilter vs dense_rerank50_profilefilter | 28 | 0.647 | 0.596 | 0.051 | -0.017 | 0.127 | 11 | 9 | 0.187 | 0.375 |
| primary | all | MALB_v4 vs dense_rerank50 | 28 | 0.288 | 0.270 | 0.017 | -0.062 | 0.095 | 8 | 9 | 0.675 | 0.675 |
| secondary | all | MALB_v4_profilefilter vs MALB_v4 | 28 | 0.647 | 0.288 | 0.360 | 0.262 | 0.458 | 25 | 0 | 0.000 | 0.000 |
| secondary | all | MALB_v4_votefilter vs MALB_v4 | 28 | 0.145 | 0.288 | -0.143 | -0.273 | -0.023 | 6 | 10 | 0.038 | 0.113 |
| secondary | all | dense_rerank50_profilefilter vs dense_rerank50 | 28 | 0.596 | 0.270 | 0.325 | 0.230 | 0.425 | 21 | 0 | 0.000 | 0.000 |
| secondary | all | MALB_v4_profilefilter vs dense_trans_rerank50_profilefilter | 28 | 0.647 | 0.629 | 0.018 | -0.041 | 0.085 | 10 | 10 | 0.605 | 1.000 |
| secondary | all | MALB_v4 vs dense_trans_rerank50 | 28 | 0.288 | 0.307 | -0.020 | -0.124 | 0.072 | 7 | 10 | 0.731 | 1.000 |
| secondary | ar | MALB_v4_profilefilter vs MALB_v4 | 17 | 0.634 | 0.283 | 0.351 | 0.239 | 0.465 | 16 | 0 | 0.000 | 0.000 |
| secondary | ar | MALB_v4_votefilter vs MALB_v4 | 17 | 0.187 | 0.283 | -0.096 | -0.268 | 0.051 | 5 | 6 | 0.301 | 0.713 |
| secondary | ar | dense_rerank50_profilefilter vs dense_rerank50 | 17 | 0.545 | 0.235 | 0.310 | 0.190 | 0.434 | 13 | 0 | 0.001 | 0.002 |
| secondary | ar | MALB_v4_profilefilter vs dense_trans_rerank50_profilefilter | 17 | 0.634 | 0.575 | 0.059 | -0.019 | 0.158 | 8 | 6 | 0.238 | 0.713 |
| secondary | ar | MALB_v4 vs dense_trans_rerank50 | 17 | 0.283 | 0.268 | 0.015 | -0.075 | 0.113 | 5 | 6 | 0.757 | 0.757 |
| secondary | en | MALB_v4_profilefilter vs MALB_v4 | 6 | 0.879 | 0.407 | 0.471 | 0.247 | 0.707 | 6 | 0 | 0.031 | 0.154 |
| secondary | en | MALB_v4_votefilter vs MALB_v4 | 6 | 0.147 | 0.407 | -0.260 | -0.556 | -0.005 | 1 | 3 | 0.249 | 0.748 |
| secondary | en | dense_rerank50_profilefilter vs dense_rerank50 | 6 | 0.823 | 0.350 | 0.473 | 0.239 | 0.728 | 5 | 0 | 0.060 | 0.242 |
| secondary | en | MALB_v4_profilefilter vs dense_trans_rerank50_profilefilter | 6 | 0.879 | 0.892 | -0.013 | -0.077 | 0.047 | 2 | 2 | 0.752 | 1.000 |
| secondary | en | MALB_v4 vs dense_trans_rerank50 | 6 | 0.407 | 0.347 | 0.060 | -0.091 | 0.234 | 2 | 2 | 0.622 | 1.000 |
| secondary | mix | MALB_v4_profilefilter vs MALB_v4 | 5 | 0.414 | 0.159 | 0.255 | 0.035 | 0.475 | 3 | 0 | 0.242 | 1.000 |
| secondary | mix | MALB_v4_votefilter vs MALB_v4 | 5 | 0.000 | 0.159 | -0.159 | -0.478 | 0.000 | 0 | 1 | 1.000 | 1.000 |
| secondary | mix | dense_rerank50_profilefilter vs dense_rerank50 | 5 | 0.496 | 0.295 | 0.201 | 0.035 | 0.370 | 3 | 0 | 0.242 | 1.000 |
| secondary | mix | MALB_v4_profilefilter vs dense_trans_rerank50_profilefilter | 5 | 0.414 | 0.496 | -0.082 | -0.230 | 0.000 | 0 | 2 | 0.498 | 1.000 |
| secondary | mix | MALB_v4 vs dense_trans_rerank50 | 5 | 0.159 | 0.395 | -0.235 | -0.635 | 0.000 | 0 | 2 | 0.498 | 1.000 |

## Generation (Qwen2.5-7B)

| condition | questions | n | abstention_rate | numeric_match_when_answered | token_f1_when_answered | context_contains_gold | cites_other_university |
|---|---|---|---|---|---|---|---|
| oracle | unanswerable | 18 | 1.000 | nan | nan | nan | 0.000 |
| oracle | answerable | 28 | 0.036 | 0.188 | 0.141 | 1.000 | 0.000 |
| retrieval:bge_m3:P0 | unanswerable | 18 | 0.167 | nan | 0.000 | nan | 0.833 |
| retrieval:bge_m3:P0 | answerable | 28 | 0.071 | 0.000 | 0.100 | 0.393 | 0.679 |
| retrieval:malb_v4:MALB_v4 | unanswerable | 18 | 0.111 | nan | 0.000 | nan | 0.889 |
| retrieval:malb_v4:MALB_v4 | answerable | 28 | 0.071 | 0.067 | 0.076 | 0.429 | 0.857 |
| retrieval:malb_v4_uni:MALB_v4_profilefilter | unanswerable | 18 | 0.667 | nan | 0.000 | nan | 0.000 |
| retrieval:malb_v4_uni:MALB_v4_profilefilter | answerable | 28 | 0.071 | 0.062 | 0.103 | 0.893 | 0.000 |
