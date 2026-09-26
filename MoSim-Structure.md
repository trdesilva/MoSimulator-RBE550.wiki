This page is for describing useful pieces of MoSim's architecture.

# Reefscape Scene (GameObjects)
The Reefscape Scene contains all the Unity GameObjects that our planners may care about. You can explore the tree of GameObjects in the Hierarchy window in the Unity Editor.

## Tags
The most important GameObjects have tags that we can pass to Unity to fetch references to them. These are the tags we care most about:
* "ReefFace": one of the faces of the hexagonal bases of the Reefs.
* "Algae": Algae game pieces.
* "Coral": Coral game pieces.
* "BlueRobot": robots on the Blue Alliance. This is where our robot spawns by default.
* "RedRobot": robots on the Red Alliance.
* "Cage": the Cages that robots climb on during endgame.
* "BlueBargeZone": a protected zone for Blue robots, where contact with a Red robot causes Red Alliance to incur a foul. Also where robots can park for points during endgame.
* "RedBargeZone": same as above, but swap colors.
* "GamePieceWorld": container for game piece objects, see below.

There are tens of thousands of untagged objects in a given scene (the devs didn't consolidate the CAD models at all, so every screw on the robots and every seat in the bleachers is its own separate object); try not to operate on the set of those. We can add tags to things later if we need to, like to group the April tags so we can simulate visual localization.

## GamePieceWorld
The GamePieceWorld object holds references to all Coral and Algae objects that aren't parented to something else. Things that are contained by GamePieceWorld include:
 * The 6 Coral and 6 Algae pieces that start on the floor at the start of the match
 * Coral pieces spawned by the feeder stations
 * Coral pieces placed on the Reef for scoring

Things that are *not* contained by GamePieceWorld include:
 * Coral/Algae that is held by a robot (they have a child object that adopts the game piece while it's held)
 * Algae on the Reef at the start of the match (they belongs to the Reefs until they're removed)
 * Probably Algae that's been scored, but need to confirm

## RobotSpawnController
Can set Robot Override to Autobot to force our robot to be spawned instead of vanilla 2910 when no robot selection comes from the main menu (which is always when running just the scene in the editor). We can probably also put things into the Blue Spawned Robots field, but I haven't tried that yet.

# ReefscapeTimerManager.cs
This script is where the duration of each match phase is set. The regulation values are 150, 135, and 20 for the three fields respectively, but changing them can be handy for debugging purposes.