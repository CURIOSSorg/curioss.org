---
title: "From Lab to Foundation: Helping Academic OSPOs Sustain AI Research Projects"
image: "/images/news/from-lab-to-foundation.png"
date: 2026-11-28
authors:
  - name: "Ana Jimenez Santamaria"
    orcid: "0009-0001-7465-9727"
    affiliations: ["PyTorch Foundation"]
Description: "How vLLM’s growth and the PyTorch Foundation are advancing academic open source."
---

PyTorch Foundation’s OSPO and Academic Outreach Working Group invites academic OSPOs to shape the 2027 plan by identifying promising campus and lab projects, connecting the group with their students and researchers, and sharing what support they need.

In 2023, researchers at the Sky Computing Lab at UC Berkeley released a piece of software called [vLLM](https://vllm.ai/). Three years later, vLLM is the open source engine that powers most open-weight models, and it runs in production at companies around the world. In 2025 it became a hosted project of the PyTorch Foundation.

The project no longer depends on one grant or one group of students. As a university project, vLLM grew [from 190 to 740 contributors during 2024](https://vllm.ai/blog/2025-01-10-vllm-2024-wrapped-2025-vision). When it joined the PyTorch Foundation in 2025, it had [more than 1,000 contributors](https://pytorch.org/blog/pytorch-foundation-welcomes-vllm/) and [more than 2,200 unique contributors](https://www.redhat.com/en/topics/ai/what-is-vllm) just one year later. GitHub's Octoverse report listed vLLM [among the ten fastest-growing open source projects by contributors](https://github.blog/news-insights/octoverse/what-the-fastest-growing-tools-reveal-about-how-software-is-being-built/).

The story of vLLM is a success for academic open source. It is also a path that the PyTorch Foundation is now building for more research projects through one of its working groups. This post describes that work and how academic OSPOs can take part in it.

## What Usually Happens To Research Software

Many research projects with the same potential do not get the chance to take that path. A lab publishes its code with a paper. Other people start to use it. Then the grant ends, or the PhD student who wrote the code graduates, and nobody is left to answer issues. The research was good, and the project still stops.

The cause is not a lack of talent. Academic funding rewards new results, not maintenance. Faculty divide their time between research, teaching and advising. Academic OSPOs [operate with very small teams](https://curioss.org/news/small-teams-big-impact/), and mentors from outside the university are hard to find and hard to keep. Students want experience on real projects that a future employer can see, but [structured opportunities are fewer than the students who need them](https://curioss.org/news/closing-the-skills-gap--how-academic-ospos-are-leading-the-way-with-open-source-internships/).

What vLLM had is not better research. It is everything around the research: a license that others can build on, clear governance, documentation, a way for new contributors to join, and a neutral home when the project becomes larger than the lab.

## A Working Group With One Mission: Find and Help the Next vLLM

PyTorch is one of the most common frameworks in AI research, and any institution with machine learning labs almost certainly has teams that use it.

The PyTorch Foundation, part of the Linux Foundation, is the home for PyTorch and for related projects in its ecosystem such as vLLM or Ray. PyTorch Foundation also has an OSPO and Academic Outreach Working Group which I happen to be part of as one of their co-chairs. The WG has an approved 2027 budget and aims now to achieve this simple but ambitious goal: help bring the next vLLM to the PyTorch Foundation. This means helping a research team get the support needed to keep its software alive, and ensuring that projects that are ready for a wider community have a clear path forward.

## What the Group Accomplished in 2026

The plan for 2027 builds on two results from this year:

- We hosted [From Academia to Adoption](https://events.linuxfoundation.org/pytorch-conference-north-america/features-add-ons/co-located-events/#from-academia-to-adoption-workshop) on Day 0 of PyTorch Conference North America. The group [invited academic projects from all domains to apply](https://pytorch.org/blog/from-research-project-to-open-source-ecosystem-bring-your-academic-pytorch-project-to-pytorchcon-na/). Selected projects presented lightning talks, and then worked with mentors in office hours on open source readiness, governance, reproducibility, community and security.
- We helped [TinyTorch](https://pytorch.org/blog/tinytorch-dont-just-import-pytorch-build-it/) gain visibility in the PyTorch community. It is a free, open source curriculum from Harvard University and ETH Zurich. Students use the curriculum to build a working machine learning framework from scratch, in 20 modules, on a laptop with no GPU.

## Opportunities for the AI Research Projects on your Campus in 2027

The 2027 plan has four aims:

- Support university groups: Connect student and research projects with mentors, resources and peers during the whole year.
- Help projects become sustainable: Give guidance on licensing, governance, documentation, contributor onboarding and maintainer succession, with a reusable repository template. One target is that at least one project is accepted for incubation in the Foundation.
- Make participation accessible: Run a free academic workshop linked to PyTorchCon, bring the program to one scientific conference such as NeurIPS, and fund travel to PyTorch Conference North America to students who could not attend without it.
- Improve outreach and learning: Promote the activities together with the conference CFP, coordinate dates with academic calendars, give an award for the best academic project, and run an academic survey to set the 2028 priorities.

## Get Involved

If you are part of an academic OSPO, we need you. We want this program to grow from the needs of your campus, so tell us: Which project on your campus could be the next vLLM? What would it need to get there? What is missing from the plan for your institution? The updated charter is open for comments in a [pull request](https://github.com/pytorch-fdn/wg-ospo-and-academic-outreach/pull/23), with a summary in [this issue](https://github.com/pytorch-fdn/wg-ospo-and-academic-outreach/issues/24).

The [working group](https://pytorch.org/working-groups/) meets on the third Wednesday of each month and uses the `#ospo-and-academic-outreach` channel in the PyTorch Foundation [Slack](https://pytorch.slack.com/archives/C0A8QAH4KGA) and [mailing list](https://lists.pytorch.org/g/ospo-outreach) for news and updates. The charter, meeting notes and materials are in the [repository](https://github.com/pytorch-fdn/wg-ospo-and-academic-outreach).

## Acknowledgements

Thanks to the chairs and members of the PyTorch Foundation OSPO and Academic Outreach Working Group for their work and support: Andrea Mattia Garavagno (ETH Zurich), George Chellapa (NVIDIA), Shoji Kajita (Nagoya University), Souvik Hazra, Stephanie Lieggi (UC Santa Cruz), Steven Pousty (Red Hat), Sumantro Mukherjee (Red Hat), Vessela Ensberg (University of California, Davis), Vijay Janapa Reddi (Harvard University), Zach Chandler (Stanford University), and more!

**AI tools** were used in preparing this blog post to quickly find references on how the featured projects’ contributor communities grew and to gather links to the working group’s contribution channels. They were also used for light proofreading, reordering sections, and clarifying section headings.
