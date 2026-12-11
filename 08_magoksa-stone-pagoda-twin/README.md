# 08 Magoksa Stone Pagoda: A Per-Stone Condition Twin from Survey Records

[Open the condition-twin explorer](https://magoksa-pagoda-twin.netlify.app/) ([한국어](https://magoksa-pagoda-twin.netlify.app/ko.html)). Desktop browser recommended. Pipeline, data and models: [HBIM_3D_visualization](https://github.com/yeeunlee2062/HBIM_3D_visualization).

## Research overview

Stone-built heritage changes slowly, and the records of that change are scattered:

- measured drawings from one decade;
- laser scans and damage maps from another;
- condition grades, conservation treatments and committee decisions in between.

Each report describes the monument in its own terms and at its own level of detail. A question that crosses them is hard to answer from the reports alone, such as which stones combine heavy loss, exposure to rain and a history of treatment.

This project builds a per-stone condition twin of one monument from its published records. The monument is the five-storey stone pagoda at Magoksa, Gongju (National Treasure, late Goryeo), a granite pagoda with a gilt-bronze finial. The twin has three parts, which share one set of identifiers:

- the survey records, transcribed into a knowledge graph;
- a 3D model with one object per surveyed stone;
- modelled climate exposure for every surface.

Because the identifiers are shared, a query result can be drawn on the model, a stone can be followed through the graph to the report page behind each value, and the twin can be shown as it was known in any given year.

![Condition-twin explorer: the 3D model coloured by element class, nine competency questions and filters on the left, colour legend and inspector on the right, and the time slicer with form, damage and climate lanes below.](media/explorer-3d-twin.jpg)

## From reports to a knowledge graph

Six records were transcribed by hand, value by value, each with the document and page it comes from:

- the 1989 measured survey;
- the 2016 precision survey (terrestrial laser scanning, structured light, UAV imagery and damage mapping of the four faces);
- the 2023 regular condition survey;
- a materials study of the gilt-bronze finial;
- the minutes of the 2020 heritage committee meeting on the finial;
- a survey of conservation materials.

The graph is described with CIDOC CRM, SOSA, PROV-O and SKOS, and damage types follow the ICOMOS-ISCS glossary. It holds 13,419 triples, validated against SHACL shapes:

- 122 stone pieces;
- 976 damage observations;
- 43 dimension records and 8 displacement observations;
- 18 events, from construction to the 2023 survey;
- 13 sensing modalities and 404 surface exposure observations.

Where the sources disagree, as they do on five values such as the height of the upper-base die, the graph keeps both values with their pages and records how each case was handled. It does not choose one silently.

Nine competency questions, answered in SPARQL, cover:

- exposure;
- condition by face;
- the history of the finial;
- conflicting values;
- sensing campaigns.

A rule (R2) flags 23 stones for inspection. It catches stones with half the face missing or spalled, and stones with exfoliation of 20 % or more on surfaces that catch above-median driving rain. In the explorer, each question filters the stones in every view.

![Elevations view filtered by a competency question: the north-face stones more than half covered by biological growth, coloured by its share of the face, with the selected stone in the inspector.](media/elevations-question-filter.jpg)

## A model with one object per stone

The presentation model is built in Blender from the survey dimensions. It has 126 objects, including the finial parts. Each stone listed in the 2016 damage tables becomes one object, named by member, face and piece, so that damage records, exposure surfaces and storey offsets map onto it directly. The same identifiers are graph nodes. Selecting a stone in the 3D view, in the unfolded elevations or in a table row opens the stone in the graph, and the graph view walks on from there:

- to the stone's eight damage observations;
- to the campaign and sensing modality that produced them;
- to the report page.

![Graph view around one stone of the body support: its damage observations, its surface and its member, grouped by property.](media/knowledge-graph-walk.jpg)

## Showing change through time

A time slicer replays the records. At each year, every layer shows the latest record at or before that year, and says so when there is none:

- **Form:** the 1989 widths, then the 2016 scan, with storey offsets from the 2009 and 2016 scans exaggerated for display;
- **Damage:** the 2016 maps;
- **Climate:** the exposure of that year.

The recorded history sets the state of the model:

- the pagoda fell in the great fire of 1782;
- it was re-erected, with the finial, in the 19th century;
- it was dismantled and rebuilt in 1972–1974.

During these periods the affected members appear as ghosts. Events on the track give the date, type, cost and source of each intervention and survey.

![The slicer at 1790: after the 1782 fire the upper members are shown as ghosts and the finial is absent; the state chips state that no measured form, offsets or damage map exist for that year.](media/time-slicer-1790.jpg)

## Exposure of each surface

A separate analysis model is built from the 2016 four-face mean dimensions. Ray casting on this model against itself gives, for every surface:

- its catch of wind-driven rain;
- its sunlit fraction;
- its view of the sky.

These are combined with hourly ERA5 reanalysis for 1991–2025 to give four indicators per surface and year:

- driving rain;
- solar irradiation;
- wet freeze–thaw days;
- damp, shaded days.

Compared with the 2016 damage maps, biological growth is clearly more common on stones that receive less sun (Spearman's ρ = −0.39, n = 122). Because stones of one course share one surface, this is read as descriptive.

The explorer is bilingual. The Korean page uses the same graph and model.

![Korean page, table view: the interventions, analyses and decisions concerning the finial, with their date, cost and source documents.](media/finial-history-table-ko.jpg)

## Contribution and scope

The project shows how the records of a stone monument can become a queryable, per-stone twin without new fieldwork:

- every value stays traceable to a report page;
- disagreements between sources stay visible;
- change through time is shown as records rather than as a single state.

The scope is bounded:

- **Schematic joints.** The joints between stones are schematic (equal widths per course).
- **Interpreted history.** The historical states before 1975 rest on interpretations in the reports.
- **Records, not measured change.** Differences between surveys mix real change with differences of method.
- **Modelled exposure.** Exposure is modelled from 0.25° reanalysis, not measured on site.

Repeat scans registered to the same stone identifiers, together with on-site moisture and temperature sensing, are the natural next step: they would replace recorded states with measured change.

The work presented here covers the transcription of the records, the data model and knowledge graph, the Blender models, the exposure model, and the design and implementation of the explorer. It is an independent case study built on published reports and open data. Project-specific responsibilities are recorded in [CONTRIBUTIONS.md](../CONTRIBUTIONS.md).
