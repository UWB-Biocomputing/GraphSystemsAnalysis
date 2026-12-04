# Burst Data Analysis Workflow

Most of the data analysis associated with analysis of neuron spiking starts with an HDF5 file and proceeds through a series of functions, producing intermediate data files and, eventually, plots. The diagram below shows the workflow for the spatiotemporal bursting analysis paper written in 2024–26; it is essentially an update of the thesis, J. Y.-H. Lee, “Machine Learning of Spatiotemporal Bursting Behavior in Developing Neural Networks,” University of Washington, 2018.

Steps 1 and 2 run once for each simulation, with the simulation's name (its HDF5 file path without `.h5`, e.g., `tR_1.0--fE_0.90`) as the argument. Their outputs go in the directory `<name>/`. Step 3's `make*` scripts each combine all four simulations of the paper into a 2 × 2 figure, reading from `data/<name>/`. If the simulation was run with a recent Graphitti release, first add the `spikesProbedNeurons` and `spikesHistory` datasets to its HDF5 file with the converters in [`scripts/python`](../../scripts).

In both diagrams, the cylinder is the simulation's HDF5 file, and the labels on the arrows leaving it name the datasets each function reads. Slanted boxes are intermediate files, blue boxes are MATLAB functions, and green rounded boxes are the paper's figures and tables. The dashed arrow is a step done by hand.

### Steps 1 and 2: extract and measure bursts

`getAllBurstOriginXYN` and `getAllBurstSpeed` call `getBurstOriginXYN` and `getBurstSpeed` for each burst. The paper ran `findMultiBursts` with a 5.0 threshold: `findMultiBursts(name, 5.0)`.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontSize": "20px", "lineColor": "#333333", "primaryTextColor": "#000000", "edgeLabelBackground": "#ffffff"}, "flowchart": {"curve": "linear", "nodeSpacing": 40, "rankSpacing": 50, "padding": 12, "wrappingWidth": 400}, "themeCSS": ".marker { overflow: visible; } .marker path { stroke: #333333; stroke-width: 6px !important; stroke-linejoin: round; }"}}%%
flowchart TD
    H5[("<b>&lt;name&gt;.h5</b><br/>Graphitti output")]

    subgraph EXTRACT["1. Extract bursts"]
        GBBI["getBinnedBurstInfo"]
        BBI[/"allBinnedBurstInfo.csv"/]
        GBBS["getBinnedBurstSpikes"]
        FRAMES[/"allFrames.mat"/]
    end

    subgraph MEASURE["2. Measure bursts"]
        GABO["getAllBurstOriginXYN"]
        ORIG[/"allBurstOrigin.csv"/]
        FMB["findMultiBursts"]
        MULTI[/"multipleBursts.csv"/]
        GABS["getAllBurstSpeed"]
        SPEED[/"allBurstSpeed.csv<br/>allBurstSpeedMean.csv"/]
    end

    THRESH[/"neuronThresh.mat"/]

    H5 -- "spikesHistory,<br/>neuronTypes" --> GBBI
    GBBI --> BBI --> GBBS
    H5 -- "spikesProbedNeurons" --> GBBS
    GBBS --> FRAMES
    FRAMES & BBI --> GABO
    GABO --> ORIG
    FRAMES & ORIG --> FMB
    FMB --> MULTI
    FRAMES & ORIG & MULTI --> GABS
    GABS --> SPEED
    H5 -- "xloc, yloc" --> MEASURE
    H5 -. "neuronThresh<br/>(h5read by hand)" .-> THRESH

    classDef hdf fill:#fff9c4,stroke:#b8a000,stroke-width:2px
    classDef func fill:#dae8fc,stroke:#2f6db5,stroke-width:2px
    classDef data fill:#ffffff,stroke:#333333,stroke-width:2px
    class H5 hdf
    class GBBI,GBBS,GABO,FMB,GABS func
    class BBI,FRAMES,ORIG,MULTI,SPEED,THRESH data
    style EXTRACT fill:#f4f8fd,stroke:#2f6db5,stroke-width:2px
    style MEASURE fill:#f4f8fd,stroke:#2f6db5,stroke-width:2px
    linkStyle default stroke-width:3px
```

### Step 3: paper figures and tables

Each script on the right reads the files on the left for all four simulations.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontSize": "20px", "lineColor": "#333333", "primaryTextColor": "#000000", "edgeLabelBackground": "#ffffff"}, "flowchart": {"curve": "linear", "nodeSpacing": 40, "rankSpacing": 50, "padding": 12, "wrappingWidth": 400}, "themeCSS": ".marker { overflow: visible; } .marker path { stroke: #333333; stroke-width: 6px !important; stroke-linejoin: round; }"}}%%
flowchart LR
    FRAMES[/"allFrames.mat"/]
    SPEED[/"allBurstSpeed.csv<br/>allBurstSpeedMean.csv"/]
    subgraph OM[" "]
        ORIG[/"allBurstOrigin.csv"/]
        MULTI[/"multipleBursts.csv"/]
    end
    THRESH[/"neuronThresh.mat"/]

    subgraph WAVE["Burst propagation"]
        direction LR
        ME["makeEvolution"] --> F1(["burst-wavefront.pdf"])
        PBS["plotBurstSpeed"] --> MBS["makeBurstspeed"] --> F2(["burstSpeed.pdf"])
        SC["speedcorr"] --> T1(["Spearman table:<br/>speed vs. origin"])
    end

    subgraph ORIGINS["Burst origins"]
        direction LR
        BOM["burstOriginMovement"] --> MOE["makeOrigin_evolution"] --> F3(["origin-evolution.pdf"])
        BOH["burstOriginHistogram"] --> MOH["makeOrigin_histogram"] --> F4(["origin-histogram.pdf"])
        BOMK["burstOriginMarkov"] --> MOM["makeOrigin_markov"] --> F5(["origin-markov.pdf"])
        ODH["originDistHist"] --> MOD["makeOrigin_densities"] --> F7(["origin-densities.pdf"])
    end

    subgraph DRIVE["Network drive"]
        direction LR
        PST["plotStarters"] --> MND["makeNetwork_drive"] --> F6(["network-drive.pdf,<br/>Spearman table"])
    end

    FRAMES --> ME
    SPEED --> PBS
    SPEED --> SC
    OM --> SC
    OM --> ORIGINS
    OM --> PST
    THRESH --> PST

    classDef func fill:#dae8fc,stroke:#2f6db5,stroke-width:2px
    classDef data fill:#ffffff,stroke:#333333,stroke-width:2px
    classDef fig fill:#d5e8d4,stroke:#5a9e4b,stroke-width:2px
    class ME,PBS,MBS,SC,BOM,MOE,BOH,MOH,BOMK,MOM,ODH,MOD,PST,MND func
    class FRAMES,SPEED,ORIG,MULTI,THRESH data
    class F1,F2,F3,F4,F5,F6,F7,T1 fig
    style WAVE fill:#f3f9f2,stroke:#5a9e4b,stroke-width:2px
    style OM fill:#ffffff,stroke:#999999,stroke-width:1px,stroke-dasharray:5 5
    style DRIVE fill:#f3f9f2,stroke:#5a9e4b,stroke-width:2px
    style ORIGINS fill:#f3f9f2,stroke:#5a9e4b,stroke-width:2px
    linkStyle default stroke-width:3px
```

### Other functions

- **Manual checks:** `verifyOrigins`, `verifyMultiBursts`, and `verifyBurstSpeed` display individual bursts so that origin, overlapping-burst, and speed computations can be checked by eye.
- **Movies:** `makeBurstMovie`, `makeAllBurstMovie`, and `makeMovie` make videos of bursts; `showAllBurstOrigins` makes a video of burst origins.
- **Earlier versions:** `showBurstEvolution` is an earlier version of `makeEvolution`. `burstOrigins3D`, `plotSpeedVsLoc`, `removeBadBursts`, and `renameBurstFiles` are from earlier analyses.

## Contributing

Before changing code here, read the [Contributing Guide](../../CONTRIBUTING.md), which covers our coding conventions and style guide.
