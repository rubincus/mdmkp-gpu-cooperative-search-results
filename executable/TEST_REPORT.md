# Tests of the executable distribution

Image cots-mdmkp:1.0.0, 2026-12-17 09:16:15 to 2026-12-17 09:36:13.

```json
{
 "T1_info": {
  "device": "NVIDIA GeForce RTX 5080",
  "kernel_arch": "sm_120",
  "sources_match_manifest": true,
  "cpu_programs": [
   "cots-cpu",
   "cots-cpu-design2"
  ]
 },
 "T2_summary": {
  "n100_equal_to_campaign_best": true,
  "n1000_mean_diff_percent": -0.0127,
  "n1000_diffs_percent": [
   -0.0044,
   0.0591,
   0.1146,
   -0.1054,
   -0.1385,
   -0.0017
  ],
  "rate_ratio_mean": 0.9784,
  "all_verified": true
 },
 "T3_native_cubin": [
  {
   "instance": "4-0.25-P",
   "seed": 1,
   "profit": 136995,
   "campaign_at_same_time": 137102,
   "diff_percent": -0.07804408396668173,
   "rate_ratio": 0.9827,
   "kernel_arch": "sm_120"
  },
  {
   "instance": "2-0.5-M",
   "seed": 1,
   "profit": 57824,
   "campaign_at_same_time": 57857,
   "diff_percent": -0.05703717786957499,
   "rate_ratio": 0.9831,
   "kernel_arch": "sm_120"
  }
 ],
 "T4_cpu_walk": {
  "linux_profit": 36754,
  "windows_profit": 36754,
  "linux_steps": 13603,
  "windows_steps": 16780,
  "improvements_linux": 230,
  "improvements_windows": 230,
  "identical_prefix": 230,
  "identical_over_common_length": true
 },
 "T5_scherer": {
  "profit": 24565.0,
  "feasible_original": true,
  "gap_percent": -0.085414463515822,
  "campaign_profit": 24565.0,
  "campaign_gap_percent": -0.085414463515822
 }
}
```
