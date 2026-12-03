# CaseForge

**Watch a team of software agents investigate a fictional theft. Rewind the case, change one thing, and see what they do differently.**

CaseForge runs on your computer. The built-in agents follow rules you can inspect, so you don't need an AI account, an API key, or Docker to try it.

[See it in action](#see-it-in-action) · [Quick start](#quick-start) · [Try an experiment](#try-an-experiment) · [How it works](#how-it-works) · [Documentation](#documentation)

## See it in action

![CaseForge screen capture: rewind the investigation to tick 6, fork it, leak the door log on the new branch, and compare both runs](docs/assets/caseforge-rewind-branch-compare.gif)

In *The Missing Prototype*, both runs solve the theft. In this run (seed 7), leaking the door log to the press adds one tick and one false public claim. The original run stays intact. [Try the same experiment](#try-an-experiment).

## Why CaseForge?

An investigator can be right for the wrong reason, or build a convincing case against the wrong person. I wanted to see the difference without guessing what an agent knew when it made a decision.

Pick an agent and you can see which records it holds, who passed them along, and why it chose its last action. Move back to an earlier tick and you see what was known **then**, not what was found later. If you want to try a different choice, start a branch from that moment instead of starting the whole investigation over.

![Running CaseForge at tick 6: the detective's view of the evidence graph, the event timeline, and her recorded decisions](docs/assets/caseforge-investigation.webp)

*The detective's view in an open case. The graph shows the records she can see; the Decisions tab shows what she chose and why.*

## Quick start

For the web app, install **Python 3.11+** and **Node.js 22+**. Clone the repository so you have the two bundled cases and the Lab's recorded results.

**Windows PowerShell**

```powershell
git clone https://github.com/sukumarmuthusamy/caseforge.git
cd caseforge
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ./backend
cd frontend
npm ci
npm run build
cd ..
.\.venv\Scripts\python.exe -m caseforge serve
```

<details>
<summary><b>Linux and macOS</b></summary>

```bash
git clone https://github.com/sukumarmuthusamy/caseforge.git
cd caseforge
python3 -m venv .venv
.venv/bin/python -m pip install -e ./backend
(cd frontend && npm ci && npm run build)
.venv/bin/python -m caseforge serve
```

See the [release notes](docs/RELEASE.md) for the environments covered by CI. macOS was not tested for this release candidate.

</details>

Open [127.0.0.1:8000](http://127.0.0.1:8000) and choose **Open the case**. Press **Step** to let each agent act once, or **Play** to watch the investigation unfold. Keep the server on your own machine: the local API has no login.

<details>
<summary><b>Just want the terminal demo? Skip Node.js.</b></summary>

From the checkout, after installing the backend into the virtual environment, run:

```powershell
.\.venv\Scripts\python.exe -m caseforge demo --seed 7
```

On Linux or macOS, use `.venv/bin/python` in place of `.\.venv\Scripts\python.exe`. The demo prints the investigation, the result, and its replay checks. It reveals the solution at the end.

</details>

## Try an experiment

The quickest way to see the difference between replaying a case and changing it:

1. In **New run**, choose *The Missing Prototype*, set the seed to **7**, and leave the policies at their defaults. Select **Run to end**.
2. Drag the timeline back to **tick 6**, open the **Lab** tab inside the investigation, and select **Branch here**.
3. Under **Leak the door log to the press**, select **Apply now**, then **Run to end**.
4. Still in **Lab**, pick the original run under **Compare with another run** and select **Compare**. Look at where the timelines split, then compare the **Ticks** and **False claims** rows.

The two runs share 93 events before they split. The original finishes in 15 ticks with one false claim; the branch finishes in 16 with two. That's one example, not a general claim about how the leak affects every run.

<details>
<summary><b>Try another case: what makes an investigator stop trusting a witness?</b></summary>

Open *The Quiet Substitution* with seed **7**, set the registrar's policy to **deceptive**, and step to tick 8. Select the inspector and open **Said**. One statement was accepted at tick 1 and rejected at tick 2. Rewind to tick 1 to see what the inspector believed before she had contradictory evidence.

![Actual CaseForge testimony panel: the inspector accepts a statement at tick 1 and rejects it at tick 2](docs/assets/caseforge-testimony.webp)

*The listener's view, before the case is closed. The statement card records when the inspector changed her mind.*

</details>

## How it works

| In the app | What's happening |
| --- | --- |
| **Step through a case** | Agents search, ask for records, share information, and sometimes accuse someone. Their choices depend on what they've learned so far and the policy they're using. |
| **See what an agent knows** | The same evidence can reach different people at different times. The inspector shows what each agent holds and how it got there. |
| **Rewind or branch** | Each run keeps a log of what happened. CaseForge rebuilds the earlier state from that log. A branch shares the original history up to the selected tick. |
| **Check the result** | CaseForge checks two things separately: whether the accusation was correct and whether the accuser had enough evidence under the rules. |
| **Verify replay** | For the built-in rules-based policies, you can check that running the same decisions again reproduces the same event log. |

**Lab** inside a run is where you branch, compare, and check a replay. **Counterfactual Lab** in the top bar is a separate collection of experiments: change the evidence in a case, try the same rules, and see where those rules fail. Open a recorded seed as an ordinary, playable investigation.

<details>
<summary><b>See the Counterfactual Lab</b></summary>

![Actual CaseForge Counterfactual Lab showing the recorded results and an unresolved challenge, with the solution still hidden](docs/assets/caseforge-lab.webp)

*Opening the Lab shows recorded results; it doesn't start a new run. Re-running a seed is a separate action.*

</details>

## What the results do and don't show

In the 40 recorded seeds for *The Missing Prototype*, the baseline detective solved all 40. With the **hasty** policy, the detective solved 30 and accused the wrong person in 10. Those wrong accusations still met the rules' standard of proof. See the [full results and method](docs/REFERENCE.md#measured-results).

These are two authored investigations and a collection of deliberately constructed variants. The results show where these rules work and where they break on those cases. They aren't a benchmark for general investigative ability.

## Documentation

| If you want to… | Start here |
| --- | --- |
| See more experiments, test coverage, or optional model-backed agents | [Reference guide](docs/REFERENCE.md) |
| Dig into the rules, stored events, and replay | [Architecture](docs/ARCHITECTURE.md) · [Event model](docs/EVENT_MODEL.md) · [Design decisions](docs/DECISIONS.md) |
| Read the Lab protocol and full recorded results | [Lab method](docs/LAB.md) · [Collection 1 report](docs/lab/collection-1/report.md) |
| Read how the cases are written (spoilers) | [The Missing Prototype](docs/SCENARIO.md) · [The Quiet Substitution](docs/SCENARIO_QUIET_SUBSTITUTION.md) |
| See what was tested for this release | [Release notes](docs/RELEASE.md) · [Changelog](CHANGELOG.md) |

Built with Python, FastAPI, and SQLite for the local engine and API, and React and TypeScript for the browser UI.

[Contributing](CONTRIBUTING.md) · [MIT license](LICENSE)
