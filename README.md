![Cameron Thompson, fire safety assessor and software developer in New South Wales, Australia. Datasets Frontier.](assets/frontier-profile.svg)

I’m Cameron, the person behind [**Datasets Frontier**](https://www.datasetsfrontier.com). I’ve spent ten years in the fire industry. On an inspection, I need to be able to point to the photo, report or schedule behind a decision. I want the same thing from the software I build.

[Fire safety tools](https://www.datasetsfrontier.com/how-it-works) · [Open-source software](https://github.com/Achillesfeel/Datasets-Frontier-Agent-Workflows) · [Research data](https://github.com/Achillesfeel/Datasets-Frontier-Agent-Workflows/blob/main/benchmarks/results.json) · [Get in touch](mailto:enquiries@datasetsfrontier.com)

## From site evidence to a draft AFSS

I build tools for NSW assessors and fire protection firms. They bring site photos, tester reports and fire safety schedules together in a draft Annual Fire Safety Statement (AFSS) job pack. Each measure links back to its evidence so a qualified practitioner can review it and make the final assessment.

I use my own inspections to test the workflow first. The product pages carry dated status labels so you can see what’s ready to try.

[How it works](https://www.datasetsfrontier.com/how-it-works) · [Product status](https://www.datasetsfrontier.com/products) · [Discuss a pilot job](https://www.datasetsfrontier.com/pilot) · [Pricing](https://www.datasetsfrontier.com/pricing)

## My first combined open-source release

### [Agent Workflows · Prefetch + Bare Agents](https://github.com/Achillesfeel/Datasets-Frontier-Agent-Workflows)

I started with a laptop and a question. **When ten AI workers investigate the same project, why should all ten start by finding the same files?**

- [**Prefetch**](https://github.com/Achillesfeel/Datasets-Frontier-Agent-Workflows/tree/main/plugins/prefetch) finds the relevant code, callers and tests. A local index can stay ready between questions.
- [**Bare Agents**](https://github.com/Achillesfeel/Datasets-Frontier-Agent-Workflows/tree/main/plugins/bare-agents) gives workers a focused job and checks their proposals against the behaviour you asked for.

They’re independent Claude Code plugins with Python tools, tests and a shared MIT-licensed repository.

**One result worth investigating.** Across three tasks on a 100 MB code sample, readers using a prebuilt index took 52.7 seconds less in total than readers who built their own. Building the shared index took 382 seconds, and both blind reviewers gave the warm answers lower marks. I’m publishing the timings, grades and failures together because I want to find out where the evidence gets lost.

[Try the offline demo](https://github.com/Achillesfeel/Datasets-Frontier-Agent-Workflows#try-it-without-a-model) · [Read the measurements](https://github.com/Achillesfeel/Datasets-Frontier-Agent-Workflows/blob/main/docs/evidence.md) · [Explore the AI tool catalogue](https://github.com/Achillesfeel/Datasets-Frontier-Agent-Workflows/blob/main/catalog.json)

## Help me test it

Can you build a small example where two pieces of code look right, but only one runs? That’s the [first experiment I’m looking for help with](https://github.com/Achillesfeel/Datasets-Frontier-Agent-Workflows/blob/main/docs/roadmap.md). You can contribute a test without paying for model calls.

For fire safety work or a product enquiry, reach me at [enquiries@datasetsfrontier.com](mailto:enquiries@datasetsfrontier.com).
