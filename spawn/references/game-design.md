# Game design and playable milestones

## Concepts

Start with the original player fantasy, the action repeated most often, the feedback it gives, and the choice or pressure that makes the next attempt interesting. Describe how a session starts and ends. For a browser prototype, keep the initial controls legible and the state readable at the actual camera distance. Decide what a second player adds and whether each player shares goals, objects, score, or failure with the other. Flag an engine-dependent idea for a focused feasibility check before making it a milestone dependency.

## Design documents and existing games

Read the sections that affect the request. Extract the intended loop, rules, acceptance criteria, target inputs, and constraints that matter now. Check the current game only where the milestone depends on it. Keep intended behaviour, existing behaviour, and proposed changes distinct. Record consequential assumptions or conflicts in the game's existing docs, when useful and authorised. A brief establishes design intent. The user's task establishes what to implement.

## Milestones

Choose the smallest end-to-end slice that answers the current design question. For a first loop, connect a clear player action, visible feedback, an outcome, and a way to try again. For a maintenance milestone, protect the working loop while making the requested change observable.

Describe the outcome in player terms, name the necessary systems and their ownership, and order dependencies by what can be built or verified first. Include a small set of acceptance checks. For example, in a storm-rescue prototype, two players can signal and retrieve one stranded beacon, see the shared rescue count increase once, and start a fresh round with the beacon restored. Put extra biomes, progression, and cosmetic variations after that slice unless the brief makes one essential.
