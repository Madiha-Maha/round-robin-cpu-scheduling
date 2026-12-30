# Round Robin CPU Scheduling Simulator

A small, interactive CPU scheduling simulator demonstrating **Round Robin scheduling with a circular ready queue**. It calculates the completion time, waiting time, and turnaround time for every process.

## Open and run

- The repository's main page displays the sample result below, so opening the repository does not lead to an empty page or a 404.
- Open [`index.html`](index.html) in a browser to run the interactive simulator. No installation or external libraries are required.
- To use a local copy: `git clone https://github.com/Madiha-Maha/round-robin-cpu-scheduling.git`, then open `index.html`.
- To publish a hosted interactive version, open **Settings → Pages**, set the source to **GitHub Actions**, then run the **Deploy simulator to GitHub Pages** workflow in the Actions tab. The site URL will be `https://madiha-maha.github.io/round-robin-cpu-scheduling/`.

Enter each process's arrival and burst times, set a positive time quantum, and select **Run simulation**. The execution timeline and per-process results update in the page.

## Example

Input:

| Process | Arrival time | Burst time |
| --- | ---: | ---: |
| P1 | 0 | 5 |
| P2 | 1 | 4 |
| P3 | 2 | 2 |

Time quantum: **2**

Execution order: `0 P1 2 P2 4 P3 6 P1 8 P2 10 P1 11`

| Process | Arrival | Burst | Completion | Turnaround | Waiting |
| --- | ---: | ---: | ---: | ---: | ---: |
| P1 | 0 | 5 | 11 | 11 | 6 |
| P2 | 1 | 4 | 10 | 9 | 5 |
| P3 | 2 | 2 | 6 | 4 | 2 |
| **Average** |  |  |  | **8.00** | **4.33** |

- **Turnaround time** = completion time − arrival time
- **Waiting time** = turnaround time − burst time

## Circular queue logic

Each process that arrives is enqueued at the tail. The scheduler removes the head, runs it for at most one time quantum, adds any newly arrived processes, and places the unfinished process at the tail. This preserves first-in, first-out order while the queue wraps around its fixed-size buffer.

All scheduling logic runs in the browser in `index.html`; the example is calculated on page load. Process names must be unique, arrival times non-negative integers, and burst times and quantum positive integers.
