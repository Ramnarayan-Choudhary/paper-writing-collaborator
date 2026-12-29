# Worked examples

All data below are fictional. Use the reasoning pattern only.

## 1. Rewrite a claim that mixes two changes

**Author request**

> Make the finding precise in two sentences. Preserve the table reference.

**Draft**

> Our architecture dramatically improves factual reasoning (Table 3).

**Available evidence**

Table 3 reports 162 correct answers out of 200 with retrieval and a 4,000-token budget. The baseline had 148 correct answers out of 200 without retrieval and a 2,000-token budget. The items were identical.

**Manuscript text**

> With retrieval and a 4,000-token budget, the system answered 81% of questions correctly, compared with 74% for the baseline without retrieval at 2,000 tokens (Table 3). The seven-percentage-point difference leaves the individual contributions of retrieval and token budget unresolved.

**Editorial check**

The score measures answer accuracy. To isolate retrieval, compare both conditions at the same budget. A claim about the reasoning process would still require a suitable measure.

## 2. Find the strongest conclusion when sources disagree

**Author request**

> Can we say the new index is faster and more reliable?

**Evidence audit**

| Claim | Record | Assessment | Action |
| --- | --- | --- | --- |
| Lower median latency | Table 1 gives 80 ms versus 100 ms on the same 500 queries | Supported for this workload | Report a 20% reduction |
| Fewer timeouts | Table 1 gives 8 versus 10 while the run export gives 12 versus 10 | Conflicting | Reconcile run IDs, retry rules, and filters |
| Faster on mobile devices | Only server measurements supplied | Missing | Remove the device claim |

**Manuscript text**

> On the 500-query server workload, the new index reduced median latency from 100 to 80 ms (Table 1).

**Note for the author**

The timeout counts disagree enough to reverse the comparison. Withhold the reliability conclusion. If timeouts were omitted from the latency calculation, check whether the two medians still describe comparable sets of queries.

## 3. Keep an unexpected result useful

**Author request**

> The main comparison is flat. Can the paper still make a contribution?

**Available evidence**

A planned evaluation compared two translation systems on 120 documents. Reviewers preferred each system on 50 documents and tied on 20. After inspecting several splits, the authors found that the new system won 18 of 24 documents containing equations, lost four, and tied on two.

**Manuscript text**

> Each system won 50 of 120 comparisons, with 20 ties. In an exploratory split, reviewers preferred the new system in 18 of 24 documents containing equations. Document type and length may also account for this pattern.

**Next test**

Define the equation criterion in advance. On fresh documents, match subject and length across groups and compare the difference in preference rates between groups. A replicated contrast would support a narrower finding about documents containing equations. Without it, keep the subgroup observation exploratory.

## 4. Answer a reviewer without promising an experiment

**Reviewer**

> Please report variation over random seeds. The draft claims the improvement is stable.

**Author's record**

One seed was run. The author has already removed the stability claim from Section 4.2.

**Response**

> We agree that a single run cannot establish stability across seeds. We removed the stability claim from Section 4.2 and now report the comparison as a single-run result. Variation across seeds remains unmeasured.

Use completed-action language only after checking that the revision was made or receiving explicit confirmation from the author.
