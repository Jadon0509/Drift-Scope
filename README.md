# Drift Scope

Compare two numeric samples and locate distribution shifts with an empirical KS statistic.

**MODEL MONITORING** · Vanilla JavaScript · Local processing · No dependencies

**[Launch interactive demo ↗](https://jadon0509.github.io/Drift-Scope/)**

## Run offline

Download [index.html](index.html) using GitHub's Download raw file button and open it in a modern browser. The sample runs immediately. Edit the input and click **Run analysis**. **Reset sample** restores the example.

Two lines of comma-separated numbers. Reference first, then current.

```text
10,11,12,14,16,16,17,19,20,21
12,16,17,19,20,22,23,24,27,30
```

## Design and trade-offs

At every observed value, compare the fraction of each sample at or below it. Bars show absolute gaps, largest first. The maximum measures distribution change. It cannot establish a cause or prove accuracy loss.

The pure function `analyze(input)` returns a headline, an interpretation and a list of labelled results. The UI renders user values with text nodes. Data stays in memory in this tab. Use synthetic examples for evaluation.

## Verify

Click **Run self-tests**. The following cases are embedded in the page.

| Input | Expected headline |
| --- | --- |
| 1,2<br>2,1 | KS 0.000 |
| 1,2<br>3,4 | KS 1.000 |
| 1,2<br>2,3 | KS 0.500 |
| 1 | Input rejected |

[Harshit Singh Jadon](https://www.linkedin.com/in/jadon-harshit-singh) · [Portfolio](https://jadon0509.github.io/)
