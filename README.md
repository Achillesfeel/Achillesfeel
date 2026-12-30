![Cameron Thompson, fire safety assessor and software developer in New South Wales, Australia. Datasets Frontier.](assets/frontier-profile.svg)

I’m a fire safety assessor in NSW and I run [**Datasets Frontier**](https://www.datasetsfrontier.com). I’ve spent ten years in the fire industry. Most of my software starts with something I’d like to make easier on my own jobs.

[Fire safety tools](https://www.datasetsfrontier.com/how-it-works) · [Open-source software](https://github.com/Achillesfeel/Datasets-Frontier-Agent-Workflows) · [Research data](https://github.com/Achillesfeel/Datasets-Frontier-Agent-Workflows/blob/main/benchmarks/results.json) · [Get in touch](mailto:enquiries@datasetsfrontier.com)

## Annual Fire Safety Statements

Back from site, I need to match the photos and the tester’s reports to the measures on the building’s fire safety schedule. I built a tool that lets me go straight from each measure to the records behind it.

I test it on my own inspections first. It prepares a draft Annual Fire Safety Statement (AFSS) job pack for assessors and fire protection firms. A qualified practitioner checks the evidence and makes the final assessment.

[How it works](https://www.datasetsfrontier.com/how-it-works) · [Product status](https://www.datasetsfrontier.com/products) · [Try it on a job](https://www.datasetsfrontier.com/pilot) · [Pricing](https://www.datasetsfrontier.com/pricing)

## Open-source software

### [Agent Workflows · Prefetch + Bare Agents](https://github.com/Achillesfeel/Datasets-Frontier-Agent-Workflows)

I wrote these two Claude Code plugins after watching several agents on my laptop search for the same files.

- [**Prefetch**](https://github.com/Achillesfeel/Datasets-Frontier-Agent-Workflows/tree/main/plugins/prefetch) collects the relevant code and tests, with file names and line numbers. I can keep the index open for the next question.
- [**Bare Agents**](https://github.com/Achillesfeel/Datasets-Frontier-Agent-Workflows/tree/main/plugins/bare-agents) lets me give several reviewers the same code, compare their answers and run a test against a proposed fix.

You can use either plugin on its own. Both are available under the MIT licence.

Across three tasks on 100 MB of code, the readers using a prebuilt index took 52.7 seconds less in total. Building that index took 382 seconds. Both blind reviewers gave higher scores overall to readers who built their own indexes.

[Try the offline demo](https://github.com/Achillesfeel/Datasets-Frontier-Agent-Workflows#try-it-without-a-model) · [Read the measurements](https://github.com/Achillesfeel/Datasets-Frontier-Agent-Workflows/blob/main/docs/evidence.md) · [Tool catalogue](https://github.com/Achillesfeel/Datasets-Frontier-Agent-Workflows/blob/main/catalog.json)

## Contributing

If you’ve seen a coding agent cite a function that never runs in your example, I’d like to turn that into a [regression test](https://github.com/Achillesfeel/Datasets-Frontier-Agent-Workflows/blob/main/docs/roadmap.md). A short example with made-up data is ideal.

For AFSS work, email [enquiries@datasetsfrontier.com](mailto:enquiries@datasetsfrontier.com).
