# Status

## 17 March 2026

- Release 2.2.5-SNAPSHOT
- Release 3.0.0-SNAPSHOT

## 05 March 2025

- Release 2.2.4 which fixes some problems in KeePassXC with parsing XML generated in the Jackson module.

## 05 January 2025

- I have released 2.2.3 which has the memory protection features described below. Also fixes parsing problems relating to KeePass file format and handling of Custom Data.

## 14 September 2024

Time flies. In the last few days:

- I have released 2.2.2 which adds Jackson XML parsing to the list of XML parsing techniques, with a view to withdrawing the other KDBX parsers. It also fixes KeyFile processing which was incomplete. Thanks Giuseppe Valente.

- [Working on 2.2.3](https://github.com/jorabin/KeePassJava2/discussions/60) which is on `develop` and which is available via Sonatype snapshot repo. This provides some answers to storing passwords in plain text and as Strings. 

- [Working on 3.0.0](https://github.com/jorabin/KeePassJava2/discussions/62) which is on `v3` which breaks backwards compatibility but simplifies the interfaces (by removing generics). Also removes the old KDBX parsers and makes other breaking changes to the API, which are in the interests of simplification. Also available in the snapshot repo.

## Contributions and Issues

I very much welcome contributions, please contribute by making a pull request to branch `develop`. Please make sure that you accompany any changes with unit tests.

I'm not always brilliant at responding in a timely way. Sorry.

