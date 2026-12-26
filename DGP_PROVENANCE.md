# DATA-GENERATING PROCESS AND PROVENANCE

```mermaid
flowchart TD
A["Underlying gamma-ray source population"]
B["Source emission and physical properties"]
C["Gamma-ray observations"]
D["LHAASO detector systems: WCDA and KM2A"]
E["Detector response, background and reconstruction"]
F["Detection and catalog selection"]
G["Published catalog: 90 source entries"]
H["Data acquisition and file preparation"]
I["Data cleaning and quality audit"]
J["Descriptive statistical analysis"]
A --> B
B --> C
C --> D
D --> E
E --> F
F --> G
G --> H
H --> I
I --> J
K["Selection effects: exposure, sensitivity, significance and source extension"]
K -.-> F
```

## Explanation

This conceptual diagram shows how gamma-ray sources are observed by LHAASO, selected for the published catalog, and processed for this project.

It does not reconstruct every internal step of the LHAASO scientific analysis pipeline.