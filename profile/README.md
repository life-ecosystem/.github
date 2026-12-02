# Life Ecosystem

![Life Ecosystem](../assets/hero-banner.png)

> Living by Assembly.

## Vision

Life Ecosystem is an open, modular and human-centered ecosystem
for organizing, supporting and enriching everyday life.

Every day, we perform activities, follow routines, consume
resources, maintain possessions, develop skills and pursue
ambitions.

Rather than managing these independently, Life Ecosystem
brings them together through a coherent, composable
architecture inspired by Open Engineering.

We assemble the means to live our lives, leaving more
time and energy for actually living them.

## Mission

Our mission is to make everyday life:

- More intentional.
- Less complicated.
- More sustainable.
- More adaptable.
- More enjoyable.
- Less dependent on remembering everything.

Life Ecosystem is not about optimizing every minute of life.

It is about reducing the friction of everyday necessities
to create room for what truly matters.

## Philosophy

Where Open Engineering introduces:

> Engineering by Assembly.

Life Ecosystem introduces:

> Living by Assembly.

Both ecosystems embrace:

- Modularity.
- Composability.
- Reusability.
- Interoperability.
- Separation of concerns.
- Continuous improvement.
- Human autonomy.

We assemble rather than repeatedly reinvent.

## Anatomy

Life Ecosystem adopts the Brick, Capsule, Assembly and
Product anatomy of Open Engineering.

| Life Ecosystem | Open Engineering | Responsibility |
| --- | --- | --- |
| Item | Brick | Provides a resource |
| Service | Capsule | Provides a capability |
| Activity | Behaviour | Makes use of a capability |
| Routine | Assembly | Orchestrates activities and services |
| Life | Product | Brings routines together |
| Routine Run | Execution Instance | Records an execution |

### Conceptual Model

```mermaid
flowchart TD
    Life["Life · Product"]
    Routine["Routine · Assembly"]
    Activity["Activity · Behaviour"]
    Service["Service · Capsule"]
    Item["Item · Brick"]
    Run["Routine Run · Execution Instance"]

    Life -->|comprises| Routine
    Routine -->|orchestrates| Activity
    Routine -->|composes| Service
    Activity -->|uses| Service
    Service -->|contains| Item
    Run -->|instantiates| Routine
```

## Items

An Item is the smallest independently identifiable
resource within Life Ecosystem.

Items are implementations of Open Engineering Bricks.

An Item may be physical, digital or informational.

Examples include:

- Toothbrush.
- Toothpaste.
- Coffee beans.
- Coffee machine.
- Clothing.
- Laptop.
- Software application.
- Recipe.
- Playing cards.
- Musical instrument.

Items may have properties such as:

- Identity.
- Quantity.
- Location.
- Availability.
- Condition.
- Ownership.
- Expiration date.
- Replacement interval.
- Maintenance requirements.

Items can be shared across multiple Services.

## Services

A Service brings together Items to provide a meaningful
capability.

Services are implementations of Open Engineering Capsules.

A Service does not necessarily represent an external
service provider or a software microservice.

It represents an organized collection of resources
that enables one or more Activities.

Examples include:

| Service | Items |
| --- | --- |
| Dental Care | Toothbrush, toothpaste, dental floss |
| Body Care | Soap, shampoo, towel |
| Coffee | Coffee machine, coffee beans, cup |
| Software Engineering | Laptop, IDE, documentation |
| Card Magic | Playing cards, close-up mat |
| Piano Practice | Piano, sheet music, metronome |
| Dog Care | Dog food, leash, feeding bowl |

A Service is assembled once and can be reused by
multiple Routines.

## Activities

An Activity represents something that a person
intends to do or actually does.

An Activity makes use of one or more Services.

Examples include:

- Brushing teeth.
- Taking a shower.
- Making coffee.
- Walking the dog.
- Writing software.
- Practicing piano.
- Practicing a card trick.
- Reading a book.
- Preparing dinner.

An Activity may define:

- Purpose.
- Required Services.
- Instructions.
- Expected duration.
- Preconditions.
- Completion criteria.
- Optional alternatives.

Activities represent behaviour rather than an
additional layer in the composition hierarchy.

## Routines

A Routine orchestrates a collection of Activities
and their supporting Services.

Routines are implementations of Open Engineering
Assemblies.

Examples include:

- Morning Routine.
- Evening Routine.
- Work Routine.
- Learning Routine.
- Exercise Routine.
- Household Routine.
- Dog Care Routine.
- Creative Routine.
- Travel Routine.
- Financial Routine.
- Weekly Reflection Routine.

Routines can be scheduled, triggered by circumstances
or initiated manually.

They may be sequential, parallel, conditional or flexible.

## Life

Life brings together Routines into a coherent,
personal ecosystem.

Within the Open Engineering anatomy, Life is
represented as a Product.

A Life Product may comprise multiple areas of life,
including:

- Health and wellbeing.
- Relationships.
- Personal development.
- Professional development.
- Household management.
- Financial management.
- Creativity.
- Education.
- Recreation.
- Personal ambitions.

The term Product is used in its architectural sense.

A human life is not a commodity, nor should its value
be measured by productivity.

Every individual remains the owner and architect of
their own Life Ecosystem.

## Example: Morning Routine

Consider an ordinary morning.

```mermaid
flowchart TD
    Life["Life · Product"]
    Morning["Morning Routine · Assembly"]

    Life --> Morning

    Morning --> Brush["Brush Teeth · Activity"]
    Morning --> Shower["Take Shower · Activity"]
    Morning --> Coffee["Make Coffee · Activity"]

    Brush --> Dental["Dental Care · Capsule"]
    Shower --> Body["Body Care · Capsule"]
    Coffee --> CoffeeService["Coffee · Capsule"]

    Dental --> Toothbrush["Toothbrush · Brick"]
    Dental --> Toothpaste["Toothpaste · Brick"]

    Body --> Soap["Soap · Brick"]
    Body --> Shampoo["Shampoo · Brick"]
    Body --> Towel["Towel · Brick"]

    CoffeeService --> Machine["Coffee Machine · Brick"]
    CoffeeService --> Beans["Coffee Beans · Brick"]
    CoffeeService --> Cup["Cup · Brick"]
```

The Morning Routine defines what to do.

The Activities describe the actions to perform.

The Services provide the capabilities.

The Items provide the resources.

Together, they form an executable assembly.

## Declarative Definitions

Life Ecosystem aims to support declarative definitions
of Items, Services, Activities and Routines.

### Item Definition

```yaml
apiVersion: life.ecosystem/v1
kind: Item

metadata:
  name: toothpaste

spec:
  category: personal-care
  lifecycle: consumable

  inventory:
    unit: milliliter
    replenishmentThreshold: 10
```

### Service Definition

```yaml
apiVersion: life.ecosystem/v1
kind: Service

metadata:
  name: dental-care

spec:
  items:
    - ref: toothbrush
    - ref: toothpaste
    - ref: dental-floss

  capabilities:
    - brush-teeth
    - floss-teeth
```

### Activity Definition

```yaml
apiVersion: life.ecosystem/v1
kind: Activity

metadata:
  name: brush-teeth

spec:
  service: dental-care
  capability: brush-teeth
  duration: PT2M
```

### Routine Definition

```yaml
apiVersion: life.ecosystem/v1
kind: Routine

metadata:
  name: morning-routine

spec:
  services:
    - ref: dental-care
    - ref: body-care
    - ref: coffee

  activities:
    - ref: brush-teeth
    - ref: take-shower
    - ref: make-coffee

  execution:
    strategy: sequential
```

### Life Definition

```yaml
apiVersion: life.ecosystem/v1
kind: Life

metadata:
  name: my-life

spec:
  routines:
    - ref: morning-routine
    - ref: work-routine
    - ref: learning-routine
    - ref: creative-routine
    - ref: evening-routine
```

These definitions are illustrative proposals and
do not yet constitute a finalized API specification.

## Definition versus Execution

Life Ecosystem distinguishes between the definition
of a Routine and its actual execution.

A Morning Routine is defined once.

Every morning, a new Routine Run can be instantiated
from that definition.

```mermaid
flowchart LR
    Definition["Morning Routine"]

    Definition --> Monday["Monday Run"]
    Definition --> Tuesday["Tuesday Run"]
    Definition --> Wednesday["Wednesday Run"]
    Definition --> Thursday["Thursday Run"]
    Definition --> Friday["Friday Run"]
```

Each Routine Run may record:

- Start time.
- Completion time.
- Completed Activities.
- Skipped Activities.
- Unavailable Services.
- Resource consumption.
- Observations.
- Optional reflections.

A Routine Run describes what happened without
necessarily changing the underlying Routine.

## Life Runtime

The Life Runtime is the proposed execution environment
for Life Ecosystem.

Its responsibilities include:

- Routine scheduling.
- Routine instantiation.
- Activity orchestration.
- Service resolution.
- Item availability checks.
- Inventory management.
- Resource consumption tracking.
- Maintenance management.
- Replenishment recommendations.
- Notifications.
- Optional reflection and feedback.

```mermaid
flowchart LR
    Plan --> Prepare
    Prepare --> Execute
    Execute --> Observe
    Observe --> Maintain
    Maintain --> Improve
    Improve --> Plan
```

The Life Runtime supports human decision-making.

It does not replace it.

## Resource Lifecycle Management

Items are not merely static inventory entries.

They participate in lifecycles.

| Lifecycle | Example | Management |
| --- | --- | --- |
| Consumable | Toothpaste | Replenishment |
| Degradable | Toothbrush | Replacement |
| Rechargeable | Electric toothbrush | Charging |
| Durable | Coffee machine | Maintenance |
| Reusable | Towel | Cleaning |
| Perishable | Milk | Expiration |
| Digital | Software | Updates |
| Licensed | Subscription | Renewal |

An Item's condition may affect the availability
of a Service.

A Service's availability may affect the execution
of an Activity.

An Activity's availability may affect a Routine.

```mermaid
flowchart TD
    Item["Toothpaste running low"]
    Service["Dental Care at risk"]
    Routine["Morning Routine affected"]
    Recommendation["Replenishment recommended"]
    Shopping["Shopping Activity"]

    Item --> Service
    Service --> Routine
    Routine --> Recommendation
    Recommendation --> Shopping
```

This allows everyday requirements to emerge from
actual dependencies.

For example, a shopping list could be derived from
the resources required by upcoming Routines.

## Supporting Engines

Life Ecosystem may introduce specialized Engines
to support its operation.

| Engine | Responsibility |
| --- | --- |
| Item Extraction Engine | Identifies Items from source material |
| Service Extraction Engine | Identifies capabilities and resources |
| Activity Extraction Engine | Identifies actionable behaviour |
| Routine Extraction Engine | Identifies recurring activity patterns |
| Inventory Engine | Manages resource availability |
| Scheduling Engine | Determines when Routines may run |
| Maintenance Engine | Identifies maintenance requirements |
| Replenishment Engine | Identifies resource shortages |
| Recommendation Engine | Proposes optional improvements |
| Reflection Engine | Supports learning from experience |

Where possible, these Engines should extend or compose
the shared Open Engineering Core Engines.

## Factories

Following the Open Engineering Factory philosophy,
Life Ecosystem may introduce specialized Factories.

| Factory | Produces |
| --- | --- |
| Item Factory | Bricks |
| Service Factory | Capsules |
| Routine Factory | Assemblies |
| Life Factory | Products |

Factories validate, package and publish reusable
definitions and implementations.

Factories are distinct from the Life Runtime.

A Factory produces reusable components.

The Life Runtime uses those components to support
everyday life.

## Ecosystem Architecture

The following repository structure is proposed.

```text
life-ecosystem/
│
├── .github
│
├── life-ontology
├── life-item
├── life-service
├── life-activity
├── life-routine
├── life-product
│
├── life-engine
├── life-factory
├── life-runtime
│
├── life-catalog
├── life-inventory
├── life-scheduler
├── life-dashboard
│
└── life-documentation
```

Each repository should have a clearly defined
responsibility and contract.

Shared functionality should be obtained from
Open Engineering wherever appropriate.

## Relationship with Other Ecosystems

Life Ecosystem is not intended to reinvent the
capabilities of other ecosystems.

Instead, it can integrate their capabilities
into everyday Routines.

| Ecosystem | Contribution |
| --- | --- |
| Open Engineering | Foundational architecture |
| Typing Fluency | Typing and programming practice |
| Card Magic | Magic practice and performance |
| Key Craft | Musical and keyboard interaction |
| PixStars | Creative storytelling and filmmaking |
| Animatronix | Animatronics and creative engineering |

For example, a Learning Routine could make use of
a Typing Fluency Service, while a Creative Routine
could make use of Services provided by PixStars
or Card Magic.

```mermaid
flowchart TD
    OE["Open Engineering"]
    LE["Life Ecosystem"]

    OE -->|foundational architecture| LE

    LE --> Learning["Learning Routine"]
    LE --> Creative["Creative Routine"]
    LE --> Work["Work Routine"]

    Learning --> TF["Typing Fluency"]
    Learning --> KC["Key Craft"]

    Creative --> CM["Card Magic"]
    Creative --> PS["PixStars"]
    Creative --> AX["Animatronix"]

    Work --> SE["Software Engineering"]
```

Life Ecosystem provides a personal context in which
the capabilities of other ecosystems can be used.

## Design Principles

### Assemble Rather Than Reinvent

Reuse existing Items, Services and Routines
wherever possible.

### Separate Definition from Execution

A reusable Routine is independent of any particular
execution of that Routine.

### Prefer Composition over Inheritance

Combine independently manageable capabilities
rather than creating rigid hierarchies.

### Respect Existing Gravity

Understand existing habits, responsibilities,
relationships and dependencies before introducing
changes.

### Human in Control

Recommendations remain recommendations.

The individual determines what to adopt,
change, postpone or ignore.

### Privacy by Design

Personal information should be collected only
when necessary and remain under the individual's
control.

Public repositories should contain reusable
definitions, schemas and implementations rather
than private personal records.

### Sustainability

Encourage maintenance, repair, reuse and responsible
consumption wherever practical.

### Flexibility over Perfection

Life is unpredictable.

Routines should accommodate interruptions,
changing circumstances and spontaneous opportunities.

### Meaning over Productivity

The purpose of Life Ecosystem is not to maximize
the number of completed Activities.

Its purpose is to support a meaningful life.

## Minimal Viable Product

The initial implementation focuses on a single
Morning Routine.

### Phase 1 — Composition

- [ ] Define the Life Ecosystem ontology.
- [ ] Define the Item contract.
- [ ] Define the Service contract.
- [ ] Define the Activity contract.
- [ ] Define the Routine contract.
- [ ] Define the Life Product contract.

### Phase 2 — Morning Routine

- [ ] Create Toothbrush Item.
- [ ] Create Toothpaste Item.
- [ ] Create Dental Care Service.
- [ ] Create Brush Teeth Activity.
- [ ] Create Morning Routine.
- [ ] Create an example Life Product.

### Phase 3 — Execution

- [ ] Implement the Life Runtime.
- [ ] Instantiate a Routine Run.
- [ ] Resolve required Services and Items.
- [ ] Record Activity completion.
- [ ] Persist Routine Run state.

### Phase 4 — Resource Management

- [ ] Track Item availability.
- [ ] Track consumable resources.
- [ ] Identify replenishment requirements.
- [ ] Generate shopping recommendations.
- [ ] Identify maintenance requirements.

### Phase 5 — Ecosystem Integration

- [ ] Integrate Open Engineering Core components.
- [ ] Introduce a reusable Service Catalog.
- [ ] Introduce additional Routines.
- [ ] Integrate complementary ecosystems.
- [ ] Introduce a Life Dashboard.

## Technology

Life Ecosystem intends to build upon open standards
and reusable technologies.

Potential technologies include:

- TypeScript.
- SvelteKit.
- YAML.
- JSON Schema.
- Mermaid.
- LikeC4.
- Model Context Protocol (MCP).
- GitHub Actions.
- Open Engineering Core Bricks.
- Open Engineering Core Capsules.
- Open Engineering Core Assemblies.
- Open Engineering Core Products.
- Open Engineering Core Engines.
- Open Engineering Core Factories.

Technology choices remain subordinate to the needs
of the individual.

## References

### Related Ecosystems

- [Open Engineering](https://github.com/open-engineering)
- [Open Engineering Factory](https://github.com/open-engineering-factory)
- [Typing Fluency](https://github.com/typing-fluency-ecosystem)
- [Card Magic](https://github.com/card-magic-ecosystem)
- [Key Craft](https://github.com/key-craft)
- [PixStars](https://github.com/pixstars)
- [Animatronix](https://github.com/animatronix-ecosystem)

### Architecture and Technology

- [Domain-Driven Design](https://www.domainlanguage.com/)
- [SOLID Principles](https://en.wikipedia.org/wiki/SOLID)
- [Don't Repeat Yourself](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself)
- [Systems Thinking](https://thesystemsthinker.com/)
- [JSON Schema](https://json-schema.org/)
- [YAML](https://yaml.org/)
- [TypeScript](https://www.typescriptlang.org/)
- [SvelteKit](https://svelte.dev/docs/kit)
- [LikeC4](https://likec4.dev/)
- [Mermaid](https://mermaid.js.org/)
- [Model Context Protocol](https://modelcontextprotocol.io/)

### Personal Organization and Development

- [Getting Things Done — David Allen](https://gettingthingsdone.com/)
- [Atomic Habits — James Clear](https://jamesclear.com/atomic-habits)
- [Tiny Habits — BJ Fogg](https://tinyhabits.com/)
- [Designing Your Life](https://designingyour.life/)

## Project Status

Life Ecosystem is currently in its conceptual
and architectural development phase.

Its ontology, contracts, Engines, Factories,
Runtime and reference implementations will evolve
incrementally.

The Morning Routine serves as the initial
reference implementation.

## Our Belief

Life is not something to automate away.

Life is something to experience.

By assembling reusable capabilities, caring for our
resources and reducing unnecessary complexity, we
create more space for curiosity, creativity,
relationships, discovery and joy.

---

**Life Ecosystem**

*Living by Assembly.*

*Assemble the means. Experience the life.*
