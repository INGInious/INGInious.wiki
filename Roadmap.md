## Project Mission & Summary

INGInious is an intelligent grader that allows secured and automated testing of code made by students.
Using INGInious make teachers gain a lot of time on every assessment and students improve their skills in a complete autonomy.

Want to give us a hand??

 - [Good first issues](https://github.com/UCL-INGI/INGInious/issues?q=is%3Aopen+is%3Aissue+label%3A%22Good+First+Issue%22): This is a good place to start if you're new to the project. 
 - [Bugs](https://github.com/UCL-INGI/INGInious/issues?q=is%3Aopen+is%3Aissue+label%3ABug): Confident about your INGInious skills? Here are some urgent matters.
 - [Discuss](https://github.com/UCL-INGI/INGInious/discussions): Let's talk serious business.
 - [Mailinglist](https://sympa-2.sipr.ucl.ac.be/sympa/info/inginious): Prefer emails? No problemo!

## Short term - what we're working on now! <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f389.png" alt="cake" width="20" height="20"/>

### [*Task testing*](https://github.com/UCL-INGI/INGInious/milestone/6)
The grader of a task should show a consistent behavior over time, even after modifications of the task or the update of its environment.
Such consistency is verified by re-running previous submissions of a task and comparing the previous and current grading. The development of this feature is tracked in its own [milestone](https://github.com/UCL-INGI/INGInious/milestone/6).

### [*Tests*](https://github.com/UCL-INGI/INGInious/tree/tests)
As most of the growing project, INGInious have to develop its tests to make sure that new features don't break the good behavior of the existing code base. To contribute to tests writing, just add content to the dedicated [branch](https://github.com/UCL-INGI/INGInious/tree/tests)

### [*Services deployment*](https://github.com/UCL-INGI/INGInious/issues/875)

Currently, deploying INGInious might be difficult because of, e.g., packages breakage.
To ease its deployment, INGInious should be packaged, distributed, and deployed as a set of microservices.

A WIP implementation of this feature is available [here](https://github.com/UCL-INGI/INGInious/pull/882).

A related issue is discussed [here](https://github.com/UCL-INGI/INGInious/wiki/Roadmap#tasks--courses-storage).

## Medium term - what we're working on next! <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f370.png" width="20" height="20"/>

### [*Tasks / Courses storage*](https://github.com/UCL-INGI/INGInious/discussions/883)

Tasks and courses are currently stored on disk at the Frontend side and must be mounted in each Agent. A better alternative could be a decentralized storage backed by the MongoDB instances already used by INGInious.

This feature is not entirely planned yet and is discussed [here](https://github.com/UCL-INGI/INGInious/discussions/883). Once the required work will be clearly defined, the feature will be tracked in its own milestone.

## Longer term items - working on this soon!  <img src="https://github.githubassets.com/images/icons/emoji/unicode/23e9.png" width="20" height="20"/>

### Investigate appropriate usage of Docker networks instead of sockets copies for `run_student`