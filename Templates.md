## Children Suspect Warning

* Checks whether requirement that triggered pre-set automation has children
* If it has children it posts a discussion in each child requirement indicating that the parent has been updated. 
* The discussion includes the identity of the user who edited the requirement, thus triggering the automation.

## New Task

* Posts a new task assigned to the user who triggered it.

## Requirement Stats

* Builds overall requirement stats for a single project on the deployment.
* Patches pre-created Valis with results.

## Specification Generation

* Takes a Word file as a Template, from a given deployment, and returns, as an output, generated files, as many as there are specifications, placed in the deployment's Files Management (see [Specification export based on Microsoft Word Template](https://docs.valispace.com/vhd/specification-export-based-on-microsoft-word-templ) for more details).

## Test Dashboard

* Returns a string, placed on predefined Dashboard text blocks, with calculated test run statistics. 
* It can take input from an automation or it can be triggered manually.
