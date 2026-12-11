<!-- GENERATED from docs/meetings/meeting_07_minutes.tex by make. Do not edit this copy: edit the source and run make publish-wiki. -->

# Achieved in Previous Weeks

*Previous weeks: 3–17 November 2026 (no meeting was held on 10 November)*

- Rebuilt the game from scratch on the main branch; the prototype is kept for archival purposes only.

- Separated the game into a model, an engine and a view, so that Flame only draws the game and passes on player input.

- Implemented tower placement with the limit of five towers (FR-M1) and the score for defeated enemies (FR-S1).

- Moved the combat logic into a `dart_eval` script, with the native implementation as a fallback when a script fails (FR-M2).

- Made it possible to swap the combat script while the game is running, without restarting the application.

- Recorded the architecture decisions in the decision log and set up automated tests that run on every push.

# Issues Discussed & Solutions Agreed

- **Demonstration:** The working game was demonstrated, including swapping the combat script during play so that towers change from targeting the leading enemy to the strongest enemy.

  - **Solution:** The current base is suitable to build the research on.

- **Limitations:** The current limitations were discussed: `dart_eval` has no time limit, so a script that never returns freezes the game; compiling a script can briefly stall the game; and the scripts are still bundled with the application rather than downloaded.

  - **Solution:** These are recorded and do not block the next steps.

- **Project direction:** Four directions were compared: the technical cost of the sandbox (A), the safety of dynamically loaded logic (B), shared content between players (C), and live balancing (D).

  - **Solution:** A and B are more standard and less interesting as research, and can be done at any point. The project will concentrate on C and D.

- **Participants:** It is not yet known who is available to interview and to play test the game, and whether they would be developers willing to write custom code or players who would only play.

  - **Solution:** Find out who is available and which group they belong to, as this decides which features are worth building.

- **Incubator for non-developers:** The incubator was discussed as a way for players who do not write code to still create new towers.

  - **Solution:** Research games that already use genetic or evolving mechanics, such as Skylanders, the Game of Life, and games where species or worlds mutate and evolve, and use them as examples to build on.

- **Interviews and ethics:** Early interviews are planned to guide the game and the research. After a short, non-technical explanation of dynamic loading and of the incubator, participants will be asked which aesthetic they prefer (cute or more intense and edgy), whether the incubator sounds appealing, and what they would find fun.

  - **Solution:** Obtain the ethics checklist, to be signed by the student and supervisor, and obtain consent from participants before the interviews.

# Objectives for This Week

*Upcoming week: 17–24 November 2026*

- Find out who is available to interview and play test, and whether they are developers or players.

- Research games with genetic, mutating or evolving mechanics as examples for the incubator.

- Obtain the ethics checklist.

- Prepare the interview questions and a simple explanation of dynamic loading and the incubator for non-developers.

# AI-use Disclaimer

The meeting content and source notes for these minutes are genuine. Artificial intelligence was used only to organise and summarise the notes and transcript into a more digestible format; it was not used to invent the meeting content or decisions.
