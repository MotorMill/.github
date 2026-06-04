# Contributing to MotorMill

Thank you for contributing to MotorMill.

This document defines the expected workflow for contributing to projects maintained by the organization.

Our goal is to keep development simple, traceable and scalable as the team grows.

---

## Before You Start

Before starting any work:

1. Search existing Issues and Pull Requests.
2. Create an Issue if the work is not already tracked.
3. Discuss major architectural or design changes before implementation.
4. Keep changes focused on a single objective whenever possible.

---

## Development Workflow

### 1. Create an Issue

Every significant change should be associated with an Issue.

Examples:

* Bug fixes
* New features
* Hardware revisions
* Documentation improvements
* Mechanical changes

Use the appropriate Issue template whenever available.

---

### 2. Create a Branch

Create a dedicated branch for each change.

Examples:

feature/add-modbus-support

fix/imu-calibration-error

hardware/rev-b-power-supply

docs/update-installation-guide

Avoid committing directly to the main branch.

---

### 3. Implement the Change

Keep changes focused and scoped.

A Pull Request should ideally:

* Fix one problem
* Add one feature
* Update one subsystem
* Improve one area of documentation

Large unrelated changes should be split into multiple Pull Requests.

---

### 4. Test Your Changes

Before opening a Pull Request:

#### Firmware

* Build successfully
* Verify behavior on hardware or simulation
* Review logs and warnings

#### Hardware

* Review schematics
* Run ERC checks
* Run DRC checks
* Update BOM if required

#### Mechanical

* Review CAD models
* Verify dimensions and tolerances
* Validate assembly constraints

#### Test Documentation

* Verify links
* Review formatting
* Confirm technical accuracy

---

### 5. Commit Guidelines

Write clear commit messages.

Good examples:

fix: correct encoder overflow handling

feature: add Modbus TCP client support

hardware: update buck converter compensation network

docs: update ESP-IDF installation guide

Avoid generic messages such as:

update

fix

changes

test

---

### 6. Open a Pull Request

Every Pull Request should:

* Reference the related Issue
* Describe the problem being solved
* Describe the implemented solution
* Include validation results
* Include screenshots, logs, plots or photos when applicable

Examples:

Closes #15

Fixes #42

Related to #33

---

## Pull Request Review

All Pull Requests should be reviewed before merging.

Reviewers should verify:

* Technical correctness
* Documentation updates
* Test evidence
* Code readability
* Hardware and mechanical impacts

Feedback should remain constructive and objective.

---

## Documentation

Documentation is considered part of the deliverable.

When changing:

* Firmware interfaces
* Hardware interfaces
* Communication protocols
* Mechanical assemblies
* Setup procedures

Update the corresponding documentation whenever necessary.

---

## Engineering Principles

We prioritize:

* Simplicity
* Maintainability
* Reproducibility
* Traceability
* Documentation
* Testability

When multiple solutions exist, prefer the simplest solution that satisfies the requirements.

---

## Questions and Discussions

Use the Question Issue template for:

* Design discussions
* Technology evaluations
* Architecture decisions
* Engineering guidance

Important decisions should be documented in GitHub Issues rather than private conversations whenever practical.

---

## References

This workflow is inspired by contribution practices adopted by major engineering and open-source projects, including:

* Zephyr Project
* PX4 Autopilot
* Home Assistant

While MotorMill is a smaller organization, we follow similar principles scaled to the size of our team.
