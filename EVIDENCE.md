# What was found: Shared site memory

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 2 out of 5. **Has anyone done it?** Nearly.

## Signs anyone wants it
There is indirect evidence only. Investors and pilot customers back Stateful's robot memory (funding article above). InOrbit, which sells software for mixed fleets, says fleets are 'islands of automation with no shared view' (https://www.inorbit.ai), but that is a seller's claim. A new international standard for mixed robot fleets, ISO 21423, was published in 2026: https://roboticsandautomationnews.com/2026/11/02/new-iso-standard-enables-mobile-robots-from-different-vendors-to-work-together/106635/. I found no operator asking for memory that a world model can read.

## Who might pay
Most likely large sites with several robot brands, such as hospitals, warehouses and airports, or the fleet-software companies that serve them. None was found asking for this exact thing.

## What the second check changed
I opened the OpenMind page the first answer could not find. It says robots placed in the same group share their memory, maps and routes, and OpenMind's hardware page lists supported robots such as Unitree and LimX. The page does not say outright that one group can mix makes, and the memory it describes is people met, past interactions and daily logs, not how floors or doors behave. MemoryLake's page describes storing failures such as a package dropped on a wet surface, and sharing every near-miss across a fleet, which is close to the 'what surprised a robot here' part of the idea. Spranic, also missed, is building a memory of buildings that it says robot fleets will read next. I lowered promise from 3 to 2 because sharing between robots is already a documented product, running one maker's software on every robot removes much of the cross-maker problem, a map note covers many cases, and five searches found no site operator asking for a memory that a world model can load.

## Closest matches
- [OpenMind Memory Sync and Groups](https://docs.openmind.com/cloud-services/memory-sync) (company, near): A cloud service that saves a robot's long-term memory and lets robots in the same group share memory, maps and routes; no predicting model is mentioned.
- [MemoryLake for Robotics](https://www.memorylake.ai/en/solutions/robots) (company, near): Markets a shared memory layer that every robot in a fleet adds to, including failures, near-misses and changes to the site; the page names no robot customer and its performance claims are unproven.
- [Spranic](https://spranic.com) (company, near): Early test version of an app that turns a walk through a building with a phone or depth camera into a 3D map that tracks what changed; it says robot fleets will read the same memory next.
- [RakuAI](https://rakuai.com/robotics.html) (company, loose): Markets a shared, lasting 3D model of a room or facility that people, software agents and robots can use; the page is mostly general claims and says nothing about learned behaviour of a place.
- [World Dreamer v5-lite](https://arxiv.org/abs/2610.37518) (paper, near): One world-action model keeps a shared picture of the workspace from several robots' cameras and predicts each robot's actions; it is one model for all robots during a task, not a lasting memory of a site.
- [Physical Experience Builds Continual Spatial World Models](https://arxiv.org/abs/2611.04016) (paper, near): In a simulated maze, a world model remembers across visits how the place tends to change and what its own actions did, and so plans better; nothing in its summary describes sharing between robots.
- [Sharing learned information among robots (US patent 11475291, X Development, now listed under Google DeepMind's holding company)](https://patents.google.com/patent/US11475291B2/en) (other, loose): Patent for robots in a fleet passing each other learned object descriptions so all can recognise a new object at once; it relies on every robot running the same model.
- [Stateful Robotics](https://theaiinsider.tech/2026/03/25/oxford-spinout-stateful-robotics-raises-4-8m-in-pre-seed-funding-to-develop-long-term-memory-for-physical-ai/) (company, near): Oxford spin-out that raised $4.8M for software that keeps a lasting, shared model of tasks, places and past behaviour so robots can adapt; it says it has pilot customers in infrastructure and logistics, and its own site says it works for any type of robot.
- [Mobileye REM](https://www.mobileye.com/news/mobileye-to-supply-cloud-enhanced-adas-for-select-future-stellantis-vehicles/) (company, near): Sells carmakers a shared road map built from data sent by cars of many brands; Mobileye says five of the ten largest carmakers contribute and that over 8 million vehicles sent data last year.
- [Outsight Dynamic World Model](https://www.outsight.ai/insights/outsight-and-enchanted-tools-bring-beyond-line-of-sight-awareness-to-service-rob/) (company, near, page not opened): Page blocked; according to search summaries, it gives robots a live picture of a whole building from fixed laser sensors, starting with Enchanted Tools robots, and describes fleets of several makes as a future step; it appears to track what is there now, not predict what happens next.
- [Industrial ReMEmbR (builds on NVIDIA ReMEmbR)](https://arxiv.org/abs/2610.28624) (paper, near): A shared, searchable memory of what warehouse robots saw, where and when, sent as compact model outputs without raw video; it answers questions about the past and does not feed a predicting model.
- [SEER](https://arxiv.org/abs/2611.30310) (paper, near): Pools the camera views of several robots into one shared memory, encodes it with a predicting model, and feeds the result to different navigation agents, which then navigate better; it covers shared views during a task, not lasting facts such as slippery floors.
- [LeMémoire](https://arxiv.org/abs/2611.38780) (paper, near): Gives a JEPA world model a lasting memory of what its own actions did in one place, raising success on a pushing task from 50% to 72% when hidden physics change; the memory belongs to one model and is not shared.

## Turned out not to match
- Outsight Dynamic World Model: its site blocked me too, so nobody has confirmed the claim from the page itself; treat it as unverified.
- Stateful Robotics: the shared-memory claim comes from a founder's quote in a funding article; its own site talks about planning missions for any type of robot and does not describe a memory that other makers' robots can load.

## World model companies whose pages mention it
- [Stanhope AI](https://www.stanhopeai.com/defence) (sells it): Drones in a team share one world model, so what one learns the others know at once; this is described only for machines running Petra, and dated entries are not mentioned.

## LLM companies it came from
GBrain, Hyper, Memory Store, Savant, Mosaic, Glen, Agent Relay, OpenCrawl
