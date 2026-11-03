# Estudio FING

> **A collection of interactive study tools built to turn exam preparation into a structured workflow rather than a pile of disconnected resources.**

I built Estudio FING while preparing engineering courses, starting with subject-specific tools for reviewing theory, solving previous exams and tracking progress. Over time it expanded into several study applications and a shared academic schedule.

## How It's Made

**Tech used:** HTML, CSS, Vanilla JavaScript, JSON, LocalStorage, Netlify Functions, Google Drive API, OAuth

The repository contains standalone study interfaces for subjects such as Computer Architecture and Operating Systems, together with material for Databases and Computer Networks. The subject tools bring together topic roadmaps, exercise banks, solutions, mock exams, notes and progress tracking.

I also built a separate semester planner to manage lectures, readings, practical work, deadlines and assessments across courses. It supports filtering, editing tasks and marking work as completed, with LocalStorage keeping the interface usable independently of a network connection.

For the planner, I added Google Drive synchronization through Netlify Functions, using server-side OAuth token handling and a private Drive application-data folder.

## Engineering Approach

The biggest challenge was organizing large amounts of heterogeneous academic content without losing track of what had been studied and what still needed work. Each subject interface focuses on navigating material and recording progress, while the planner combines obligations from multiple courses into a single timeline.

Synchronization introduced another problem: edits made on different devices should not simply overwrite one another. The planner tracks locally modified items and uses conditional Drive updates, conflict-aware merging and recovery copies to reduce lost progress.

## Optimizations

I added validation scripts for the planner's data and interface, refined filtering and navigation, and separated remote synchronization from immediate local updates.

As the repository grew, it also exposed the maintenance cost of embedding large content collections in subject-specific pages. That experience pushed me toward clearer boundaries between academic data, application logic and presentation in later study projects.
