!!! In progress !!!

This document describes the summary of discussion(with @michaelandrepearce and @harshach) on ISSUE-166 which is about importing schema and their metadata from Confluent schema registry into this Registry.

Mapping of Confluent Schema Metadata viz Subject to Schema Metadata

Schema Metadata

name            - subject
type            - "avro"
description     - <auto generated>
compatibility   - compatibility
group           - Kafka
id              - <auto generated>
evolve          - true


Schema Version

id            - integer id stored
schemaText    - textual schema from remote registry
version       - sequence no computed
description   - <auto generated>



