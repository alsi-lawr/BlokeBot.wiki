# Configuration transfer

v0.16 uses configuration format 2. Files from formats 0 and 1 are no longer accepted.

## Upgrade an existing installation

1. Back up the application database and private state before upgrading.
2. Upgrade the application normally. Database migrations run forward. Current calls become stable
   subflow references; converted current nested graphs receive new immutable snapshots. Existing
   snapshots and admitted executions are not rewritten.
3. Open Configuration transfer and make a new format-2 export. Do not edit an old file's version
   number: the automation contract has changed.

Keep old exports for reference only. There is no automatic file converter. If only an old export
remains, use its original application version in an isolated environment to inspect it, then recreate
and validate the configuration in the current application. Do not downgrade a migrated database.

## Subflows

The library exposes only the current definition of each subflow. Saved calls use that definition for
future production runs and isolated tests. Compatible publications need no caller update; incompatible
interfaces flag and block affected calls until repaired. Runs already admitted retain their frozen
execution, including across restart.

Format 2 contains one logical subflow `id`, description, interface and graph. Calls use `subflowId`
bindings, not selectable revision IDs or revision numbers. Repeated and nested calls to the same
subflow use one current definition per operation.

## Transfer configuration

1. Select the source channel and sections. For Automations, select each flow and any generated test
   scenarios to include. Referenced current subflow definitions are included automatically, once per
   subflow. Revision history is not exported.
2. Download the file, select the destination channel and open Import.
3. Choose sections and conflict handling. Resolve every blocking issue, then apply the import.

The destination needs compatible plugin definitions already installed and available; import does not
install packages or transfer plugin settings or secrets. Missing references and invalid schemas block
the whole import. No section is partially applied. Enabled callers require all features used by their
nested subflows. Disabled valid flows can be stored without enabling their features.

Scenario export reconstructs the generated portable recipe and requires an exact fixture match.
Custom, modified or unattested fixtures remain usable locally: recreate a generated scenario or
deselect it for export. Automation values are checked using their declared types, sensitivity and
provenance; unsupported identifying types and nonportable resolved inputs are rejected, not anonymized.
These checks do not detect secrets or real-world identities in arbitrary authored text constants.
Runs, traces, invocation contexts, checkpoints, simulator results and operational diagnostics are not
configuration and do not transfer.

The meanings of non-automation sections are unchanged. Complete Overlay URLs still require explicit
selection, and media-document links require the document to exist on the destination instance.
