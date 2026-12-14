# Media intelligence

I work on media monitoring and review the rules that distinguish extra links to one article from separate placements across outlets. The count depends on what we agree to treat as a placement.

## How many placements do nine links represent?

The [public demo](https://paulkim960.github.io/coverage-review-queue/) contains nine fictional clips. Counting unique headlines in the [sample](https://github.com/paulkim960/coverage-review-queue/blob/main/review.js) gives six. That would combine coverage from two outlets and collapse separate morning and evening editions.

Choose **Try the 8-placement example** in the demo to replay these decisions.

1. Merge C01 and C02. Only the tracking tag differs.
2. Mark C03 and C04 as related. Each outlet gets a placement.
3. Keep the two editions and the two versions of the updated story separate.

The total is now **eight**. If your policy counts both versions at the same address as one placement, merge C07 and C08 to get **seven**. The software flags matches. The reviewer chooses the counting policy and can export a record of each decision.

[Back to profile](https://github.com/paulkim960)
