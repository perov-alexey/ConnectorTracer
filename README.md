# Connector Tracer

A web application for routing (tracing) wire links between connectors placed in a row. Each link joins a pin of one connector to a pin of another connector, and it can be routed either through the **top** channel or the **bottom** channel of every connector it passes. Each channel has a limited capacity. The application looks for a set of routes that:

1. does not overload any channel (the *feasible* solution), and
2. optionally has the smallest total wire length (the *best* solution).

This project was developed as my master's thesis.

The backend is a Spring MVC REST service. The frontend is an AngularJS + Angular Material single-page app that generates fields, sends them to be solved, and draws the result.

## Features

- Three solving algorithms that you choose per request:
  - **Brute force** (`BRUTE_FORCE`) tries every top/bottom combination. It works well on "weak" fields (wide channels) and poorly on "strong" (tight) ones.
  - **Branch and bound** (`BRANCH_AND_BOUND`) prunes partial solutions whose rating is already worse than the best one found.
  - **Dynamic programming** (`DYNAMIC_PROGRAMMING`) is suited to strong fields. On weak fields it degenerates into brute force.
- A random field generator with configurable connector, link and pin counts and channel capacities.
- A debug mode that returns every intermediate step of the algorithm, so you can view it step by step.
- Swagger UI for exploring the REST API.

## Tech stack

| Layer    | Technology |
|----------|------------|
| Language | Java 8 |
| Backend  | Spring MVC 4.3, Jackson 2.5, Springfox Swagger 2.5, Log4j 2 |
| Frontend | AngularJS, Angular Material 1.1, HTML canvas drawing |
| Build    | Maven (WAR packaging) |
| Tests    | JUnit 4, Spring Test (MockMvc) |

## Project structure

```
src/main/java/ru/rsreu/
├── controllers/TracerController.java   REST endpoints
├── config/SwaggerConfig.java           Swagger setup
├── factory/                            AlgorithmFactory + AlgorithmTypes enum
└── tracer/
    ├── algorithms/                     Algorithm interface and implementations
    ├── pojo/                           Domain model: Field, Connector, Channel, Pin, Link, Trace
    ├── helpers/                        Field/Channel/Connector helper logic
    └── utils/                          FieldGenerator, FieldDiskStorageManager
src/main/resources/                     Spring context (config.xml), log4j2.xml
src/main/webapp/                        AngularJS SPA (index.html, templates, controllers, drawer)
src/test/java/ru/rsreu/junit/           Unit, controller and performance tests
```

### Domain model

- **Field**: the whole problem. It holds the list of connectors, the links to route and the resulting traces. Its *rating* is the total length of all traces (lower is better).
- **Connector**: a block at position `x`/`y` with a width and height. It has a set of **Pins**, a **top Channel** and a **bottom Channel**.
- **Channel**: has a `maxCapacity` and the current `occupancy`. It is *overloaded* when the occupancy is greater than the capacity.
- **Link**: a pair of pins on two different connectors that have to be connected.
- **Trace**: a routed link, meaning the link plus the list of channels (all top or all bottom) that it occupies.

## Getting started

### Prerequisites

- JDK 8
- Maven 3
- A servlet container that supports Servlet 3.1 (for example Apache Tomcat 8+)

### Build

```bash
mvn clean package
```

This produces `target/SpringMVC.war`.

To build without running the tests (the performance tests are slow, see below):

```bash
mvn clean package -DskipTests
```

### Run

Deploy `target/SpringMVC.war` to your servlet container, for example by copying it into Tomcat's `webapps/` folder. Then open:

- Web UI: `http://localhost:8080/SpringMVC/`
- Swagger UI: `http://localhost:8080/SpringMVC/swagger-ui.html`

You can also run it straight from IntelliJ IDEA with a Tomcat run configuration that points at the exploded WAR artifact.

## Web UI

The SPA has the following routes:

| Route      | Purpose |
|------------|---------|
| `#/inputs` | Default page. A form for entering connectors (width, X position, pin count, top/bottom channel capacity) and links (connector and pin numbers on each end) by hand, and for choosing the algorithm. |
| `#/tracer` | Lightweight generator. Generate a random field from its parameters, pick an algorithm, solve it and see the drawn result. |
| `#/viewer` | A viewer for rendered fields. |

The UI labels are in Russian.

## REST API

### `GET /field`: generate a random field

| Parameter            | Description |
|----------------------|-------------|
| `connectorsAmount`   | Number of connectors |
| `linksAmount`        | Number of links |
| `pinsAmount`         | Pins per connector |
| `columnPinsAmount`   | Pin columns per connector |
| `minChannelCapacity` | Minimum channel capacity |
| `maxChannelCapacity` | Maximum channel capacity |

```bash
curl "http://localhost:8080/SpringMVC/field?connectorsAmount=5&linksAmount=10&pinsAmount=6&columnPinsAmount=2&minChannelCapacity=3&maxChannelCapacity=4"
```

It returns a `Field` as JSON. Connectors are serialized with Jackson identity info (`@id`), so pins and channels refer to their connector by id.

### `POST /traced`: solve a field

The request body is a `Field` JSON, for example one returned by `GET /field`.

| Parameter             | Default | Description |
|-----------------------|---------|-------------|
| `algorithmType`       | none (required) | `BRUTE_FORCE`, `BRANCH_AND_BOUND` or `DYNAMIC_PROGRAMMING` |
| `requireBestSolution` | `true`  | Look for the optimal solution instead of stopping at the first feasible one. This can take a lot of time and memory. |
| `debugEnabled`        | `false` | Return every algorithm step instead of only the solution. Not all algorithms support it, and it uses much more memory. |

```bash
curl -X POST -H "Content-Type: application/json" \
     --data @field.json \
     "http://localhost:8080/SpringMVC/traced?algorithmType=BRANCH_AND_BOUND&requireBestSolution=true"
```

It returns a list of `Field` objects: the solution, or every step when debug mode is on.

## Tests

```bash
mvn test
```

The suites under `src/test/java/ru/rsreu/junit` cover:

- `algorithm/`: the correctness of every algorithm against shared fixtures (`FixtureProvider`, `CommonAlgorithmTestSuit`)
- `controller/`: the REST endpoints through MockMvc
- `factory/`, `pojo/`, `utils/`: the algorithm factory, the domain model, the field generator and disk storage
- `performance/`: `PerformanceTestSuit` runs every algorithm on generated "strong" fields (5–10 connectors, about a 50% chance that a solution exists) and "weak" fields (the same fields with channel capacities ×10)
