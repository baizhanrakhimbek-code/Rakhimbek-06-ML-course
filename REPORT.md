# Task 6 report

Student ID: 7301
Variant: 1

## Part A — Who will leave?

1. Columns used: city, plan, contract, age, tenure_months, monthly_fee_tg, data_used_gb, support_calls_90d, late_payments_12m, outages_90d. Left out: customer_id (only an identifier) and days_since_last_login. The second one is counted up to the export date: train was exported after the 90 days, so people who had left had stopped logging in, while test was exported on the snapshot date and nobody has left yet. The column means different things in the two files (with it my cross-validation gave 0.95, an illusion caused by this leak).
2. My estimate of precision at 10 % is about 0.56 (0.562, sd 0.026; the base rate of churn is 0.146). I ran stratified 5-fold cross-validation on churn_train.csv, repeated 3 times, and in each validation fold I measured the share of real leavers among the 10 % highest scores. Logistic regression gave 0.538, gradient boosting 0.563 and the rank-average of both 0.562; the final file uses the average, fitted on all 6,000 customers.
3. One limit: train customers were observed on 1 June and test customers on 1 September, so a change in season, prices or contracts can shift who leaves; my estimate comes only from the June group and may be too optimistic for the September group.

## Part B — Customer types, and records to check

1. I did not use customer_id or account_number (identifiers, not behaviour). I also left out monthly_spend_tg: the bill is calculated from data_gb, voice_min and roaming_days (see point 3), so it adds nothing about the customer type, and about 40 of its values are wrong. I clustered data_gb, voice_min, roaming_days and topups_per_month. I standardised them (mean 0, sd 1), because they have different units and otherwise voice_min, which is in hundreds, would decide everything. Method: Gaussian mixture, because the groups differ in spread as well as in centre.
2. I tried k = 2..8. The silhouette score is highest at k = 4 (0.530; k = 3 gives 0.465, k = 5 gives 0.490) and the BIC of the mixture is also lowest at 4. Groups: voice-heavy (about 890 min, little data); data-heavy (about 40 GB); roamers (about 9 roaming days, the most top-ups); light users (about 4 GB and 125 min, the lowest bill, about 3,000 tg). KMeans and Ward clustering gave almost the same groups.
3. The bill should follow the usage. A robust (Huber) regression of monthly_spend_tg on data_gb, voice_min and roaming_days gives spend = 1524 + 149 * GB + 5.96 * minutes + 220 * roaming days, with a typical error of only about 255 tg. I measured every customer's error in robust standard deviations (z). Exactly 40 records have z between 9.8 and 17.9, and the 41st has only 3.2, so there is a clear gap. I listed these 40. I have no true labels, so this is my own check, not a measured score.

## Part C — Support messages

1. My estimate of macro-F1 is about 0.83 (0.827 with C = 10, sd 0.001). I used stratified 5-fold cross-validation on messages_train.csv, repeated 3 times; TF-IDF and the classifier are refitted inside each fold, so no validation text is seen during fitting. F1 per topic: billing 0.855, network 0.850, account 0.829, device 0.781. The remaining errors are mostly tickets with no topic word ("It does not work") or with sentences from two topics.
2. Most important words: billing = payment, month, price, billed, discount, receipt; network = network, district, outage, reach, website, speed; device = router, modem, tablet, hotspot, handset, overheats; account = app, number, address, profile, registered, mistake. They are sensible for each topic. I removed the "Ref KZ-.., desk .." line before training: in the training tickets the desk code alone gives the right topic for 98.9 %, but the helpdesk adds it after the sorting and the new tickets are not sorted yet, so a model using it would look perfect in validation and fail on new tickets.