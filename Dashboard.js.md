# Purpose
* Display all students in charge of a teacher.
* Display global student indicators.
* Filter and sort students.
* Choose students to help.

## How it works ?

* At first, it loads all users
* Calculates data that sub components need (such as the number of foreigner student) and send them in their props.
* Send methods to sub components so this component knows when something changed in a sub component.
* When a sub component changed (for exemple there is a new filter) is refreshed.

## Where is this component used ?

On the teacher interface, accessible from the Navbar.

## Which components are in ?

Filtered.js
> Used to display students on the left and right.

Repartition.js
> Used to show global statistics of the 5 indicators.

RadialChart.js
> Used to show the percentage of international / artist / ... student.
