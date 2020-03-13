## Acceptance Testing
All High-Level user stories contain an acceptance test that shall pass before closing the issue. The acceptance test contains the functionality that should be made available before closing the high-level story, as well as a summary of the test to be done to validate the functionality of the requested features, pages or etc.

## System Testing
All core features described in the project description shall have some system tests that will cover the normal operation of the feature. System tests shall be composed of many unit tests and structure in a logical way which replicate the actions made by users. System testing will be done automatically using PHPUnit and TravisCI. System tests results are available here: [TRAVISCI](https://travis-ci.org/github/Aeroponz/SOEN341/builds)

## Unit Testing
All core and addon features described in the project description shall have some unit tests that will cover the boundary values of the functions used in the features. Unit testing will be done automatically using PHPUnit and TravisCI. Unit tests results are available here: [TRAVISCI](https://travis-ci.org/github/Aeroponz/SOEN341/builds)