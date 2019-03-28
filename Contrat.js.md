# Purpose
* Display any information in relation with the contract and enable the student to realize any action he needs to.

## How it works ?

* Gets the student data
* Displays the right subcomponent depending on the dropdown value
* Send methods to sub components so this component knows when something changed in a sub component.
* When a sub component changed (for exemple there is a new filter) is refreshed.

## Where is this component used ?

On the student interface, it can be reached by clicking on "contrat" in the top navbar

## Which components are in ?

Advice.js
> Used to display the advice of the teacher.

UEs.js
> Used to display the the list of the UEs the student may pick.

Feedbacks.js
> Used to enable the student to declare Feedbacks.

Engagements.js
> Used to display and add meeting reports.
