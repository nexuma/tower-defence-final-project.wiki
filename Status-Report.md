<!-- GENERATED from docs/status-report/status_report.tex by make. Do not edit this copy: edit the source and run make publish-wiki. -->

<div class="center">

**Dynamic Loading with Flutter**  
Jonas Leipner, 2911276L  
Supervisor: Matthew Chalmers  
Status Report, December 2026

</div>

# Proposal

## Motivation

Most user applications are pre-compiled, and changing their logic usually means a new build. Dynamic loading allows new code to be loaded and executed at runtime. The project started by exploring dynamic loading through Flutter’s Hot Reload feature. It has evolved to using `dart_eval`, a sandbox inside a Flutter app that can compile and load new Dart files dynamically. A tower defence game is being developed as a test bed to explore different applications of this feature. The same mechanism can apply to live configuration and A/B tests, plugin and extension ecosystems, server-driven UI, and recommenders that load features. The project asks what the costs of dynamic loading are and where dynamic loading is worth that cost. In the scope of recommenders, the project also explores genetic-like algorithms to create new components, in an effort to find the most-used or most-optimal configuration.

## Aims

The base aim is to be able to swap or add new logic to the app while it runs. The game itself should be a basic tower defence game that follows the requirements described in the functional requirements document. This is met if a new script changes the behaviour of the game during a session without a restart. Faulty Dart files should not cause the game to crash, and the application should always have a fallback. This is met if automated tests show that a script that does not compile, throws an error, returns a malformed result or never returns leaves the game running on the native logic. The project also needs a way to measure the cost of the sandbox against native logic. This is met once the time per call, and the frame rate with an increasing number of enemies, have been measured for both versions, showing the point at which the sandbox can no longer keep the game at 60 frames per second.

The game should also be connected to a server and be able to download and execute new scripts at runtime without a restart. This is met when a script published on the server changes the behaviour of a running game.

Interview participants will shape the design, followed by a play test. The questionnaire asks whether live changes were noticed or disruptive, and whether shared content appeals. The players’ opinions should shape the direction of the game, within what is feasible. This is met when both rounds have been carried out and their anonymised findings summarised.

The extended aims are only pursued if the interviews support them: the ability to share components between players, the ability to fuse two components together and get a new component out using a genetic-like algorithm, a recommender system for optimal components, and a leaderboard for players to compare their scores. Each is met if it works in the version used for the play test.

# Progress

- **Technology choice:** compared Flutter Hot Reload, Shorebird, deferred components, server-driven UI and embedded scripting, and chose `dart_eval` for loading logic during a running session.

- **Prototype:** an October prototype showed that Flame and `dart_eval` can work together. It was then archived and the game rebuilt from scratch.

- **Planning:** functional requirements tracked as GitHub issues, a project plan, decision log, time log and meeting minutes, published to the repository wiki.

- **Playable game:** split into a model, an engine and a view (decisions AD-1 to AD-19), with one level of three waves, a five-tower limit (FR-M1) and a score.

- **Dynamic logic (FR-M2):** tower combat runs as a `dart_eval` script with a native fallback, and the script can be swapped while the game runs; this was demonstrated to the supervisor.

- **Testing:** 76 automated tests, run by GitHub Actions on every push.

- **Ethics:** drafted the consent form, introduction and debrief scripts and an interview guide, and reviewed the questions with the supervisor.

# Problems and Risks

## Problems

The project is very open: it is not yet clear what will be useful and how it will be used in other applications. It could develop in many ways, and not all of them can be done at the same time, which makes it hard to focus. To counteract this, interviews will show what testers would like to see, which should encourage more and better data and focus the initial exploration.

## Risks

- **Backend failure:** make the game run without connecting to the backend.

- **Security risk of loading new code:** make sure the output of the sandbox is sanitised and passes through an interface that catches bad code.

- **A script that never returns freezes the game:** `dart_eval` has no time limit, so add one, or run the scripts in a separate isolate that can be stopped.

- **Not enough participants:** recruit over the holiday and ask for the play test at the same time as the interview. If fewer people take part, rely more on the technical measurements.

- **Shorebird not working for the testers:** check which devices the testers use first, and fall back to sending them a new build directly.

# Plan

| **When**  | **Work**                                                                                                                                                           | **Deliverables**                                                               |
|:----------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------|
| Holiday   | Finish the questions and sign the checklist, recruit participants, and finish the game to a basic playable version capable of receiving updates through Shorebird. | Signed ethics checklist, list of participants, first build sent to the testers |
| Weeks 1–2 | Conduct interviews, compile the data and decide the direction.                                                                                                     | Anonymised interview summary, direction recorded in the decision log           |
| Weeks 3–4 | Connect the game to a server that sends new scripts at runtime, add a time limit for scripts, and measure the cost of the sandbox against native logic.            | Scripts downloaded during play, first measurement results                      |
| Weeks 5–6 | Implement the relevant changes, possibly the incubator or multiplayer capabilities. Start the dissertation: introduction, background and design chapters.          | Play test version of the game                                                  |
| Weeks 7–8 | Play test, possibly organised as a tester meetup for an observational study, and maybe a second round of interviews. Write the implementation chapter.             | Code freeze at the end of Week 8 (7 March)                                     |
| Week 9    | Write the evaluation chapter, and apply and link the findings to other relevant fields.                                                                            | Full draft sent to the supervisor                                              |
| Week 10   | Prepare and give the project presentation, and revise the draft from the supervisor’s feedback.                                                                    | Project presentation                                                           |
| Week 11   | Final edits.                                                                                                                                                       | Dissertation PDF and source code ZIP submitted by 17:00 on 26 March            |
