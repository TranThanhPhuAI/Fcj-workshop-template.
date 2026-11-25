---
title: "Week 9 Worklog"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives

* Make progress on the personalized recommendation system.
* Improve the input data and fix problems in the training cycle.

### Tasks Carried Out This Week

| Day | Tasks | Start Date | End Date | Reference Material |
| --- | ----- | ---------- | -------- | ------------------ |
| 2 | - Set up the first model: choose the algorithm, load the datasets and run a first training | 09/11/2026 | 09/11/2026 | <https://docs.aws.amazon.com/personalize/> |
| 3 | - Review the first results and look into unexpected outputs | 10/11/2026 | 10/11/2026 | <https://docs.aws.amazon.com/personalize/> |
| 4 | - Refine the data: add fields, clean the data and train again | 11/11/2026 | 11/11/2026 | <https://docs.aws.amazon.com/personalize/> |
| 5 | - Evaluate the new model and compare the metrics | 12/11/2026 | 12/11/2026 | <https://docs.aws.amazon.com/personalize/> |
| 6 | - Plan the next improvements | 13/11/2026 | 13/11/2026 | - |

### Week 9 Achievements

* Trained the first recommendation model with Amazon Personalize.

* Found the main data problem: the dataset only records completed bookings, so there are few interaction signals.

* Learned that the pipeline is sensitive to schema changes and that results are hard to validate without a front end.

* Main takeaway: a clear, repeatable data preparation process matters as much as the model.
