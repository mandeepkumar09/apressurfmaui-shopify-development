# Functional Shopify Architecture

Conceptual functional view of the website, not a verified internal deployment diagram.

```mermaid
flowchart LR
    M["Client design mockups"] --> T["Customized Shopify theme"]
    V["Website visitor"] --> T
    T --> S["Custom sections and product views"]
    S --> P["Shopify commerce platform"]
    P --> C["Product catalog, gift cards and cart"]
    P --> A["Store administration"]
    P <--> I["Authorized app and API integrations"]
    T --> B["Treatment information and booking entry point"]
```

The booking provider and internal scheduling implementation are not independently verified.

[Return to project overview](../README.md)
