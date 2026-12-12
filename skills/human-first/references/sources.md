# Sources and integration notes

This skill incorporates independently phrased rules informed by the public projects and references below; it does not vendor, install, execute or reproduce external skills wholesale. Upstream projects may change. Check license and attribution before importing upstream code or text. Existing language, design and engineering skills remain complementary.

| Source | Adapted principle / use |
|---|---|
| [Quegenx anti-ai-slop](https://github.com/Quegenx/agent-skills/tree/main/skills/anti-ai-slop) | Route by artifact type; preserve author voice and remove unjustified code/UI wrappers without behavior changes. |
| [Paul Bakaus / Impeccable](https://github.com/pbakaus/impeccable) | Distill unnecessary UI; clarify copy; reduce visual noise; critique before polish and verify actual rendered output. |
| [SummerRiversound / Human Readable Reports](https://github.com/SummerRiversound/human-readable-reports) | Separate human decision narrative from supporting evidence and machine-oriented artifacts. |
| [FBisca / Analytics Data Storytelling](https://github.com/FBisca/agent-skills/tree/main/skills/analytics-data-storytelling) | Lead with the analytical question, identify the message and select encodings accordingly. That project credits aleberriz as upstream; see its own attribution. |
| [abdiraimov-otabek / Dashboard Design](https://github.com/abdiraimov-otabek/dashboard-design-skill) | Shared filters, compact meaningful layout, real states and screenshot inspection. |
| [Atlassian visualization skill](https://github.com/atlassian-labs/data-visualization-skill) | Chart conventions and reusable visual consistency; no mandated Plotly dependency. |
| [Jakob Nielsen usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/) | User language, recognition over recall, error recovery and focused content. |
| [Design Council Double Diamond](https://www.designcouncil.org.uk/resources/the-double-diamond/) | Separate understanding the problem from selecting the solution; divergence and convergence. |
| [Basecamp Shape Up](https://basecamp.com/shapeup) | Appetite, scope boundaries and circuit breaker. |
| [Lean Enterprise Institute A3](https://www.lean.org/lexicon-terms/a3-report/) | Current/target gap, countermeasure evidence, follow-up. |
| [ASQ PDCA](https://asq.org/quality-resources/pdca-cycle) | Check outcomes and adjust where needed. |
| [Google SRE effective troubleshooting](https://sre.google/sre-book/effective-troubleshooting/) | Falsifiable hypotheses and discriminating experiments. |
| [obra / Superpowers systematic debugging](https://github.com/obra/superpowers/tree/main/skills/systematic-debugging) | Investigate before permanent fixes; reconsider architecture after repeated failure. |

Human First contributions: explicit STOP, cumulative effort ceilings, shared counters across phases and delegation, up to three live options, circuit breaker after two distinct failed fixes, bounded reassessment and review, decision-value test, ownership test, requested delivery boundary, outcome-based terminal states and migration regression case. Superpowers uses a different escalation threshold; Human First defaults are intentionally stricter. The [Agent Skills specification](https://agentskills.io/specification) defines the distribution format. These defaults are not empirically validated. This is a prompt-level discipline; deterministic enforcement requires the hosting agent/harness to enforce budgets and acceptance checks. No external runtime hook is installed by this package.

The repository's MIT license covers its original material; it does not relicense upstream projects. See [Acknowledgments](../../../ACKNOWLEDGMENTS.md) for additional credit and contribution guidance.
