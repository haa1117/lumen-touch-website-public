# Architecture

Static and server-rendered pages with a small API for the contact form.

![System overview](../assets/diagrams/system-overview.svg)

```mermaid
flowchart TD
    subgraph L0["Pages"]
        N0_0["Landing"]
        N0_1["Privacy"]
        N0_2["Terms"]
        N0_3["Contact"]
    end
    subgraph L1["Server"]
        N1_0["Form and report API"]
    end
    subgraph L2["Data"]
        N2_0["Supabase"]
    end
    L0 --> L1
    L1 --> L2
```

## Layers

| Layer | Parts |
|---|---|
| Pages | Landing, Privacy, Terms, Contact |
| Server | Form and report API |
| Data | Supabase |

## Main flow

1. A visitor lands and previews an effect.
2. They follow the store link or read the legal pages.
3. The contact form is checked and stored.

The labels here are conceptual. They do not reproduce production identifiers.
