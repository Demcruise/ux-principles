# Laws of UX: reference

Paraphrased summaries of the 30 laws listed at https://lawsofux.com/. Open `https://lawsofux.com/<slug>/` for the original write-up.

## Perception and grouping (Gestalt)

| Law | Slug | Meaning | Apply |
|-----|------|---------|-------|
| Law of Common Region | `law-of-common-region` | Elements inside a bounded area read as a group. | Group related content with cards, borders, or background fills. |
| Law of Proximity | `law-of-proximity` | Things placed close together read as related. | Keep labels, fields, and actions near each other; add space between unrelated groups. |
| Law of Prägnanz | `law-of-pr%C3%A4gnanz` | Complex or ambiguous forms are seen in their simplest form. | Use simple, regular shapes and clean icons. |
| Law of Similarity | `law-of-similarity` | Similar-looking elements are grouped, even when apart. | Same role = same style; change style only when meaning changes. |
| Law of Uniform Connectedness | `law-of-uniform-connectedness` | Elements linked by lines or connectors read as more related. | Use connectors or shared containers in flows, trees, timelines. |
| Von Restorff Effect | `von-restorff-effect` | The item that differs from its peers is remembered. | Make the key CTA or warning distinct, sparingly. |

## Memory and attention

| Law | Slug | Meaning | Apply |
|-----|------|---------|-------|
| Chunking | `chunking` | Information is easier to hold when split into meaningful groups. | Break long numbers, forms, and nav into labeled sections. |
| Miller's Law | `millers-law` | Working memory holds about 7 ± 2 items. | Chunk content into small groups; treat 7 as a rough guide, not a hard limit. |
| Working Memory | `working-memory` | Short-term store for info needed right now. | Keep needed info visible; don't force recall from earlier screens. |
| Cognitive Load | `cognitive-load` | Mental effort needed to understand and use an interface. | Remove clutter, simplify copy, show only what the current step needs. |
| Selective Attention | `selective-attention` | People attend only to stimuli tied to their goal. | Make goal-relevant elements stand out; mute competing ones. |
| Serial Position Effect | `serial-position-effect` | First and last items in a series are remembered best. | Put key items at the start or end; least important in the middle. |
| Zeigarnik Effect | `zeigarnik-effect` | Unfinished tasks are remembered better than finished ones. | Use progress indicators and "resume where you left off". |
| Peak-End Rule | `peak-end-rule` | Experiences are judged by the peak moment and the ending. | Invest in the high point and make the ending clear and positive. |

## Decisions and behavior

| Law | Slug | Meaning | Apply |
|-----|------|---------|-------|
| Hick's Law | `hicks-law` | Decision time grows with number and complexity of choices. | Fewer choices per screen; progressive disclosure; highlight a default path. |
| Choice Overload | `choice-overload` | Too many options overwhelm and reduce choosing. | Cap visible options; add defaults, recommendations, filters. |
| Cognitive Bias | `cognitive-bias` | Systematic thinking errors skew perception and decisions. | Design around anchoring, defaults, framing; don't turn them against users. |
| Goal-Gradient Effect | `goal-gradient-effect` | People speed up as they near a goal. | Show progress; give a head start on multi-step flows. |
| Paradox of the Active User | `paradox-of-the-active-user` | People skip manuals and start using software. | Use contextual hints, empty-state guidance, inline help. |
| Flow | `flow` | Absorbed, energized focus during an enjoyable activity. | Remove interruptions; match difficulty to skill. |
| Parkinson's Law | `parkinsons-law` | Work expands to fill the time available. | Keep tasks close to expected duration; cut completion time (e.g. autofill). |

## Interaction and system design

| Law | Slug | Meaning | Apply |
|-----|------|---------|-------|
| Fitts's Law | `fittss-law` | Time to hit a target depends on distance and size. | Large, close targets for frequent actions; use edges and corners. |
| Doherty Threshold | `doherty-threshold` | Productivity rises when responses stay under ~400 ms. | Keep responses fast; show progress or skeletons when slower. |
| Jakob's Law | `jakobs-law` | Users expect your site to work like others they know. | Follow conventions unless there is a clear reason not to. |
| Mental Model | `mental-model` | Users' simplified picture of how a system works. | Match structure and language to what users already believe; research expectations. |
| Postel's Law | `postels-law` | Be liberal in what you accept, strict in what you send. | Tolerate messy input; output clean, standard formats. |
| Tesler's Law | `teslers-law` | Complexity can't be removed, only moved. | Absorb it in the system via defaults and automation. |

## Aesthetics and prioritization

| Law | Slug | Meaning | Apply |
|-----|------|---------|-------|
| Aesthetic-Usability Effect | `aesthetic-usability-effect` | Attractive interfaces are judged easier to use. | Polish visuals, but still test usability: looks can hide real problems. |
| Occam's Razor | `occams-razor` | Prefer the explanation with the fewest assumptions. | Pick the simplest design that works; cut needless steps. |
| Pareto Principle | `pareto-principle` | ~80% of effects come from ~20% of causes. | Find the few features or errors that matter most; prioritize them. |
