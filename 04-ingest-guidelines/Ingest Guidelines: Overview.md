This section describes how to process a `transfer package` through the Archivematica `Dashboard`.
- This assumes you have already copied the `transfer package` to the Archivematica `transfer source location`; see [[Upload to the Staging Server]].

There are three main principles:
- [Process all transfers to completion](#process-all-transfers-to-completion)
- [Store all DIPs](#store-all-dips)
- [Use processing configurations whenever possible](#use-processing-configurations-whenever-possible)

## Process all transfers to completion
All transfer packages should be fully processed through Archivematica as AIPs.
- **Exception:** transfers can be sent to Archivematica backlog if you plan in the near term to appraise / arrange materials in Archivematica using the `Appraisal` tab.

Typically the Archives processes (appraises, selects, arranges) transfers outside Archvimatica. Transfers not yet "processed" (contents not yet appraised, selected, arranged) are still sent through Archivematica to completion, but the AIPs are registered in the AIS as `backlog AIPs.`
- When an archivist is ready to arrange and describe a `backlog AIP`, they download it for processing (appraisal, selection, arrangement) outside Archivematica.
- On completion of processing, the archivist ingests the now-processed records as a new Archivematica transfer and deletes the old `backlog AIP.`
- See [[Processing Backlog AIPs]].

Some transfers may sit unprocessed in backlog for many years before they can be arranged and described. Archivematica's `Backlog` tab is not really designed for long-term backlog storage. The Archives **full ingest** approach (implemented in 2021) ensures that all transfers now get a consistent treatment and are stored in one place.

## Store all DIPs
If a DIP is created, it is always stored. This ensures that access copies of all materials are always readily available and can be easily downloaded for offline delivery to researchers. This is useful because many materials cannot be upload directly to AtoM due to access or copyright restrictions or else an [[access and copyright review|Access and Copyright Review]] is still pending (and there may be a long timelag before this occurs).

Not all transfers require DIPs to be created; see [[Ingest Scenarios: Overview]] for different cases.

## Use processing configurations whenever possible
Archivematica `processing configurations` automate ingest by pre-determining how Archivematica will process a given transfer from start to finish. Not all transfers can be handled in the same way, so the Archives has created multiple custom `processing configs` to cover most ingest scenarios.

You should only use the [default processing configuration|Default Processing Configuration]] (which requires manual intervention at a number of `decision points`) when none of the standardized configs applies to your transfer. In some cases (e.g. digitization project), you may want to create a project-specific, one-off [[customized config|Customized Processing Configurations]] to handle all ingests for just that project.
- See the [[processing configurations overview page|Processing Configruations: Overview]] for a description of the standardized configs available.
- See the [[decision points page|Decision Points]] for the prompts that occur with the [[default configuration|Default Processing Configuration]]

## Workflow
- [[Start a transfer|Start a Transfer]]
- [[Select decision points|Decision Points]]
- [[Update the AIS database|Update AIS]]
- [[Handle Archivematica errors|Archivematica Errors]]

```
Last updated: Nov 27, 2023
```
