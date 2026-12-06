# How Early Can You Pit for Softs in Abu Dhabi?

*A pre-race strategy analysis of Red Bull’s unused Softs, followed by a lap-by-lap investigation of Verstappen’s late-race chase of Piastri at the 2026 Abu Dhabi Grand Prix.*

Read the full article on Medium. [How Early Can You Pit for Softs in Abu Dhabi?](https://medium.com/@nahid.nm57/how-early-can-you-pit-for-softs-in-abu-dhabi-85a02a0b9209)

After the race, I went back through the timing to see where Verstappen made up the time on Piastri. [Post-race follow-up](#post-race-follow-up)

## Project overview

When Ruth Buscombe pointed out that Isack Hadjar and Max Verstappen each had an unused set of Softs for Abu Dhabi, I wondered what those sets could buy Red Bull. The team was level with McLaren on 456 points heading into the final race. [Buscombe’s qualifying analysis](https://ruthbuscombe.substack.com/p/why-abu-dhabi-qualifying-is-the-final) · [FIA standings after Qatar](https://www.fia.com/sites/default/files/2026_22_qat_f1_r0_timing_constructorschampionship_v01.pdf#page=1)

- Could a fresh set let Red Bull pit earlier?
- How much of a lead would the earlier stop need to cover the time it might give back on older tyres?

I worked backwards from the chequered flag in Python, using FIA timing, OpenF1 tyre-stint records and information available before the race.

## Key findings

| Question | What I found |
| --- | --- |
| How early could Red Bull pit? | If a used Soft can deliver 27 competitive race laps, two more from a fresh set move the earliest feasible stop from lap 31 to lap 29, provided the opening Medium can get there. |
| Can the C5 still be quick that late? | At tyre age 29 in Hungary, all three clean C5 laps were quicker than their same-lap Hard benchmarks. That’s three observations from three stints. |
| How much of a lead would lap 29 need? | With equally fresh Softs and a pace loss of 0.05 seconds per additional lap of tyre age, the early stop needs a **2.60-second lead** by the end of lap 32 relative to the alternative lap-31 strategy for the same driver. |
| How much does that change with the pace assumptions? | Across 20 scenarios with equal starting tyre ages, the break-even lead ranges from **1.32 to 6.89 seconds**. |
| What if the lap-31 set has already been used? | In the constant-slope example, giving the later set hypothetical starting ages of zero, one and two laps yields leads of **2.60, 1.30 and 0.00 seconds**, respectively. |

## Analysis

### When can the Soft get to the flag?

I assumed a dry, 58-lap race and one stop from C4 Mediums to C5 Softs. A stop at the end of lap `p` leaves `58 − p` race laps on the Soft, including the out-lap. In the 27-lap used-set example, one extra competitive lap opens lap 30 and two open lap 29. Three would give a fresh set enough life for lap 28, just outside the indicative 29–35 window. [Formula1-Data’s Abu Dhabi strategy preview](https://formula1-data.com/article/f1-abudhabi-gp-grid-and-tyre-strategy-2026)

![Heatmap of the extra competitive laps a fresh Soft would need at each pit-in lap.](outputs/pit_window_heatmap.png)

*Figure 1. Follow the row marked 27 from lap 31 back to lap 29. The boxed 2 is the additional competitive life the fresh Soft would need.*

### How much pace was left in the C5?

I matched FIA lap times and race-control messages to OpenF1 tyre stints. I counted prior use and each lap on the set when reconstructing tyre age. Pit laps, deleted laps and laps affected by flags still count towards that age. I excluded them from the pace comparisons.

I looked at four long finishing stints in Hungary, using same-lap median benchmarks with at least two Medium runners or three Hard runners. By tyre age 29, the comparisons were all against Hards. The cars were in different traffic and Hungary’s track was much hotter than Yas Marina was on Friday.

![Hungary C5 pace relative to same-lap Hard and Medium benchmarks, with sample counts by tyre age.](outputs/hungary_late_stint_pace.png)

*Figure 2. The bottom panel shows how many laps support each comparison. The Medium series ends well before the tyre ages I was interested in for the final laps.*

At Yas Marina, my FP2 filters retained 116 C5 laps from 17 runs. Thirteen stints had enough laps to fit a linear trend. The median raw pace loss was 0.058 seconds per additional lap of tyre age, with the middle half ranging from 0.039 to 0.143. The retained pace sample reached age 19. Unknown fuel loads and run plans affect those slopes, so I used them to vary the model and tested different assumptions for the later ages.

### What would the earlier stop have to gain?

I compared the same Red Bull stopping on lap 29 or lap 31. Both versions have finished their out-laps by the end of lap 32. If the Softs go on equally fresh in both cases, the lap-29 set is two laps older over the remaining 26 laps. At 0.05 seconds per lap of tyre age, that gives **26 × 2 × 0.05 = 2.60 seconds** to cover.

The lead is measured against where the same driver would have been after waiting until lap 31. How much time he could actually bank before the checkpoint would depend on the out-laps, traffic and how McLaren responded. A two-lap effective starting-age offset on the later set makes both sets the same modelled age from the checkpoint onwards. The fresh Soft would still need to cover 29 competitive race laps.

The notebook also works through an example of why one place matters. With Hadjar winning and the McLarens second and third, Verstappen in sixth gives both teams 33 points and Red Bull takes third on countback. Seventh gives McLaren the edge, 33–31. [FIA scoring and countback rules](https://api.fia.com/system/files/documents/fia_2026_f1_regulations_-_section_a_general_provisions_-_iss_02_-_2026-02-27.pdf#page=9)

## Post-race follow-up

Both Red Bulls started on Softs. That ruled out the Medium-to-Soft one-stop strategy I’d explored before the race. [Formula 1 race recap](https://www.formula1.com/en/latest/article/verstappen-storms-to-sensational-victory-over-piastri-in-abu-dhabi-thriller.4tjWMYdxUNZVi4Rh1DttkW)

Lap 34 gave me another way to look at the C5. Verstappen and Piastri both came in at the end of that lap, with Verstappen switching to Softs and Piastri to Mediums. I wanted to see how the gap changed after those stops, so I compared their elapsed times at the end of each lap. [FIA pit-stop summary](https://www.fia.com/sites/default/files/2026_23_uae_f1_r0_timing_racepitstopsummary_v01.pdf) · [Formula 1 live blog](https://www.formula1.com/en/latest/article/live-coverage-formula-1-etihad-airways-abu-dhabi-grand-prix-2026.bJqhgV2xLNhHokMy9mgxx)

At the end of lap 36, Verstappen was **7.244 seconds behind**. He finished **1.672 seconds ahead**, a swing of **8.916 seconds**. The biggest gain came from the end of lap 39 to the end of lap 49, when he made up **3.434 seconds** as he caught and passed both Mercedes. [FIA race history chart](https://www.fia.com/sites/default/files/2026_23_uae_f1_r0_timing_racehistorychart_v01.pdf) · [FIA provisional classification](https://www.fia.com/system/files/decision-document/2026_abu_dhabi_grand_prix_-_provisional_race_classification.pdf)

![Verstappen’s finish-line gap to Piastri from lap 36 to lap 58, with the VSC and four overtakes marked.](outputs/verstappen_chase_gap.png)

*Figure 3. Positive gaps show Verstappen behind. The shaded band covers the VSC-affected laps 38–39.*

The chase stalled after lap 46. Verstappen was **1.843 seconds behind** at the end of that lap. Six laps later, at the end of lap 52, he was still **1.893 seconds behind**. He eventually made the pass on lap 57.

For a closer look, I picked **lap 46**. Verstappen gained **0.247 seconds**, close to the median across eight screened laps in the post-restart phase. He gained **1.961 seconds** on lap 57. The notebook compares the FIA sector times for both laps and gives the selections to use in Jessica Steele’s tool. Different cars, compounds and traffic all fed into the observed gap, so the 8.916-second swing cannot be attributed to tyre choice alone. [Executed chase notebook](abu_dhabi_2026_verstappen_chase.ipynb) · [FIA sector analysis](https://www.fia.com/sites/default/files/2026_23_uae_f1_r0_timing_racesectoranalysis_v01.pdf) · [Jessica Steele’s F1 Lap Segmentation tool](https://f1lapsegmentation-production.up.railway.app/)

## Repository structure

| File or directory | What you’ll find |
| --- | --- |
| [Pre-race notebook](abu_dhabi_2026_soft_window.ipynb) | Data checks, pit-window calculations, pace comparisons and sensitivity tests. |
| [Post-race notebook](abu_dhabi_2026_verstappen_chase.ipynb) | The lap-by-lap chase, phase totals and the lap 46 and lap 57 comparisons. |
| [Data](data/) | FIA and OpenF1 snapshots, including the [cached race timing and sources](data/verstappen_chase/) for the post-race notebook. |
| [Pit-window heatmap](outputs/pit_window_heatmap.png) and [scenario grid](outputs/pit_window_scenarios.csv) | Extra competitive life required for each pit-in lap and used-set budget. |
| [Hungary pace chart](outputs/hungary_late_stint_pace.png), [matched laps](outputs/hungary_c5_matched_pace.csv) and [pace by age](outputs/late_stint_pace_by_age.csv) | The same-lap comparisons, pace thresholds and sample counts by tyre age. |
| [Tyre lap audit](outputs/tyre_lap_audit.csv) | Lap timings, reconstructed tyre ages and the flags behind the pace filters. |
| [Chase chart](outputs/verstappen_chase_gap.png) and [lap-by-lap CSV](outputs/verstappen_chase_laps.csv) | The gap across all 58 race laps in the CSV, with the final stint plotted in the chart. |

## Reproducing the analysis

I ran both notebooks with Python 3.13. From the repository root, create a virtual environment and open Jupyter.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install notebook numpy "pandas>=2" matplotlib
jupyter notebook
```

Open either notebook and run all cells from top to bottom. Each reads its included snapshots from `data/` and regenerates its charts and CSVs in `outputs/`. Once the dependencies are installed, both run offline.

## Data sources and references

- Timing and tyre stints. [FIA Hungary timing](https://www.fia.com/events/fia-formula-one-world-championship/season-2026/hungarian-grand-prix/eventtiming-information) · [FIA Abu Dhabi FP2 lap times](https://www.fia.com/sites/default/files/2026_23_uae_f1_p2_timing_secondpracticesessionlaptimes_v01.pdf) · [OpenF1](https://openf1.org/)
- The qualifying allocation and the question that sent me to Python. [Ruth Buscombe’s qualifying analysis](https://ruthbuscombe.substack.com/p/why-abu-dhabi-qualifying-is-the-final) · [Buscombe’s race preview](https://ruthbuscombe.substack.com/p/not-all-champions-get-a-trophy-this)
- Compound performance. [Pirelli’s Hungary race report](https://press.pirelli.com/norris-wins-in-hungary-with-a-late-charge-on-softs/) · [Pirelli’s Abu Dhabi Friday report](https://press.pirelli.com/norris-tops-friday-in-abu-dhabi-on-soft/)
- Post-race timing, classification and race coverage. [Cached sources and verification notes](data/verstappen_chase/source_snapshot.json)

## Author

**Nahid Ahmadvand** · [LinkedIn](https://www.linkedin.com/in/nahid-ahmadvand/)
