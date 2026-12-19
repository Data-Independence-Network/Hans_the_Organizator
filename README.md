# Hans the Organizator

Hans the Organizator was the first implemented DIN App. Humorously named it is intended to be a family organizer (that was was "going to be [Huge](https://github.com/Data-Independence-Network/trunk-core/blob/main/docs/History_Drivers_and_Overview.md)!" - I didn't "sell out" on the imagined monetary potential,  the necessity of the [AIRport technology](https://github.com/beyond-decentralized) for the App and the associated "cool off" came later, and decided to share my overenthusiastic idea with as many friends as possible trying to get them involved). 

The original idea in it is "gravity balls" - color and size coded (Eithnhower Matrix based) circles that gravitationally fall together, with biggest tasks coming in first in the middle.

## Use in NLNM Simulation

No thoughts of it's NLNM sifmulation use could have been present.  It's UI interface is imagined to be an intuitive AR heads up display that re-assembles every time there is a change in task composition, importance or urgency.  Likely as with other apps, it's [initial use](https://github.com/Past-The-War-Earth/NLNM-combat-simulation/issues/1) will naturally define the features that are really needed.

## Seriousness and Gravity

When I originally showed Hans to a close friend he considered its only real contribution to be the Gravity Balls representation of the Eisenhower Matrix.  With different size balls dropping in Urgency priority on the screen and converging in a semi-random manner towards the gravitational center in the middle.

Recently I made a realization that there is an additional factor besides Urgency and Importance - Seriousness.  It is a different measure - a given situation may not be very Urgent or Important but may be very Serious in the effects associated with it.

This third factor also changes the display to be three-dimentional.  And with that it makes sense to increase the discrete value scale from 5 to 10 allowing for more precise estimation of the values.

Also the display can be animated in time, showing how the values change over time, and the tasks can be distinctly labeled.  This becomes more useful with the introduction of overtime decay of the values assigned to dimentions of a given task, as suggested in the [Delovoy](https://data-independence-network.github.io/presentations/viewer.html?doc=shared_docs%2Fwhitepapers%2F10_gogetter_whitepaper.md) white paper - one of the 3 platform building applications of Turbase, the idea for which evolved from Hans.

The idea for the user interface representing the three dimentions is to display the positive (X, Y, Z) space with X being Urgency, Y being Importance, and Z being Seriousness, thus placing most serious issues closer to the view point of the user.

One way to represent this visually is by using an outer space analogy, which in turn could give additional motivation.  The tasks would rotate at different orbits around the center of the (X, Y, Z) cell for the their Urgency, Importance and Seriousnes, like planets around a star, allowing the user to see all of them as they rotate.  These "star systems" are traveling past a black hole and with time slowly move towards it - to (0, 0, 0) coordinates.  If nothing is done the star systems fall into it.  The star systems with the truly Serious and Important or Urgent tasks (the ones that have life on them) are "moved past" the black hole by the user completing one of the associated tasks.  When task is completed the star system changes to a different one - the previous star system is saved, the new one has a new planet composition at different orbits.  Thus with every task a user completes they save a star system.  And when you get it all done don't get [cocky](https://youtu.be/5CPh4CXdTB8?si=AvCpS-HPlAdRnWIS), be a [team player](https://youtu.be/j-An0Fc7zOY?si=25zRKh8NIuASaFEX) and help get done truly monumental deeds.

The idea or representing tasks as planets (with orbiting label-icons around them) was present from the start but was never implemented.  And it wouldn't have made much sense because in the original version the tasks bounce against each other until a random equilibrium is achieved.  With the new interface (and the ability of the users to zoom in) a slow rotation of the task planets around their star and a faster rotation of the moon labels around the task planets does fit since the user can zoom in on a star system and subsequently zoom in on a task planet.
