This wiki has just started... we will add information over the next weeks. 

For further information check our documentation at: http://www.kimai.org/en/documentation/

# FAQs

## How are fees calculated?

Here is the order in which is checked if a rate exists. The first one found is then used:

*  my rate of the activity
*     my rate of the project
*     my rate set via preferences
*     rate of the activity
*     rate set for the project

See function ``get_best_fitting_rate`` in Database class.

## What is an internal project?

An internal project is (as the name describes) only meant for intrernal tasks and visible to user and admins but NOT to customers.