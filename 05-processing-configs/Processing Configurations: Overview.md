Archivematica **processing configurations** set default values for **decision point** fields and how many are exposed to the archivist, requiring manual intervention (selection of an option). The Archives has three main types of processing configs:
1. [[The Default configuration|Default Processing Configuration]] - used as default when user clicks the `Start transfer` button rather than selecting a specific config.
1. [[Standardized configurations|Standardized Processing Configurations]] - 12 configs that cover various common ingest scenarios.
1. [[Customized configurations|Customized Processing Configurations]] - one-off configs created for specific projects.

For more detail, see [Archivematica's own documentation](https://www.archivematica.org/en/docs/archivematica-1.14/user-manual/administer/dashboard-admin/#dashboard-processing) describing processing configuration fields and their options.

## Comparison
The list below gives the Archives' processing configs, with links to the settings for each. A comparison table showing settings can also be [[downloaded as a spreadsheet here|https://github.com/SFU-Archives/archivematica-manual/blob/main/downloads/processing-configs-compared.xlsx]].
- [[Default|Default Processing Configuration]]: Default config, exposes 10 decisions point for manual intervention
- [[backlog_AM|Processing Config: bcklg-AM]]: Sends transfer to Archivmatica backlog
- [[bcklg_encr|Processing Config: bcklg-encr]]: Full (backlog) AIP, no normalization, send to encrypted storage
- [[prc_opn_nodip|Processing Config: prc-opn-nodip]]: Open storage, no DIP normalization or storage
- [[prc_opn_dipmnl_atm|Processing Config: prc-opn-dipmnl-atm]]: Open storage, DIP created manually outside Archivematica, send DIP to AtoM
- [[prc_opn_dipmnl_str|Processing Config: prc-opn-dipmnl-str]]: Open storage, DIP created manually outside Archivematica, do not send DIP to AtoM
- [[prc_opn_dipam_atm|Processing Config: prc-opn-dipam-atm]]: Open storage, normalize for access, send DIP to AtoM
- [[prc_opn_dipam_str|Processing Config: prc-opn-dipam-str]]: Open storage, normalize for access, do not send DIP to AtoM
- [[prc_encr_nodip|Processing Config: prc-encr-nodip]]: Encrypted storage, no DIP normalization or storage
- [[prc_encr_dipmnl_atm|Processing Config: prc-encr-dipmnl-atm]]: Encrypted storage, DIP (redacted) created manually outside Archivematica, send (redacted) DIP to AtoM
- [[prc_encr_dipmnl_str|Processing Config: prc-encr-dipmnl-str]]: Encrypted storage, DIP (redacted) created manually outside Archivematica, do not send DIP to AtoM
- [[prc_encr_dipam_str|Processing Config: prc-encr-dipmnl-atm]]: Encrypted storage, DIP (redacted) created manually outside Archivematica, send redacted DIP to AtoM

```
Last updated: Jul 21, 2023
```
