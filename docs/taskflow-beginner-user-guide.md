> **PUBLIC PORTFOLIO EXTRACT — SOURCE MANUSCRIPT: VERSION 0.6 (PROJECT OWNER-APPROVED, 11 DECEMBER 2026).**
>
> This file reproduces the reader-facing Sections 1–9 of the approved Version 0.6 manuscript. The internal documentation-governance appendix has been omitted from this public portfolio extract. This extract is not a separately approved revision and does not replace the controlled Version 0.6 source manuscript.

# TaskFlow Beginner User Guide

**FICTIONAL CASE STUDY — NOT DOCUMENTATION FOR A REAL COMMERCIAL PRODUCT.**

## Document control

| Field | Value |
|---|---|
| Document | TaskFlow Beginner User Guide |
| Version | 0.6 — Project Owner-approved manuscript |
| Date | 11 December 2026 |
| Project Owner | B. Quiver Publishing |
| Controlling product source | TaskFlow Product Reference Specification (TFSPEC-001), Version 1.0, approved 18 November 2026 |
| Related approved document | TaskFlow Product Overview, Version 0.2, owner-approved 5 December 2026 |
| Review status | Independent human review and beginner cold-read completed on Version 0.4. Focused QA of Version 0.6 completed; QA-01, QA-02, and QA-03 passed. Project Owner approval recorded 11 December 2026. |

**About this document:** This is the reader-facing manuscript, not a framework or table of contents. It explains the product, its approved concepts, and how to understand the information represented by tasks. It does not fabricate screen names, buttons, fields, permissions, validation rules, or system responses. Operational procedures that depend on unresolved product decisions are identified separately in the Appendix.

## 1. Welcome to TaskFlow

TaskFlow is a fictional, simple, browser-based task-management application designed for small teams that need to create, assign, organise, and track everyday work.

A team often has several pieces of work in progress at the same time. Different people may be responsible for different tasks, and the team may need to keep track of due dates and progress. TaskFlow helps a small team work with a shared view of tasks, responsibility, due dates, and progress.

This guide introduces the TaskFlow concepts approved for this case study. It is written for a beginner who has already been given access to TaskFlow and is viewing the TaskFlow workspace.

**Case-study notice:** TaskFlow is fictional. It is not a deployed application, and this guide does not provide instructions for a real commercial product.

### 1.1 What you will learn

After reading this guide, you will be able to:

- explain what TaskFlow helps a small team do;
- understand what the words task, workspace, and team member mean in this documentation;
- recognise the six capabilities approved for the fictional product;
- understand the difference between a high-level capability and a confirmed step-by-step instruction;
- identify the boundaries of this first documentation release; and
- recognise which operational details have not yet been finalised.

This guide does not assume that you have technical or project-management experience.

## 2. Before you begin

This guide starts from a specific point: you must already have access to TaskFlow and be viewing your team's workspace.

This is a conceptual orientation guide. It introduces what TaskFlow is designed to help a team do and explains its main concepts. It is not yet a hands-on guide for signing in or carrying out tasks in the application. Those instructions can be added when the relevant product details have been confirmed.

How to register, sign in, recover a password, receive an invitation, or join a workspace is outside the scope of this first guide. If you are not already viewing the workspace, this guide does not cover the steps needed to reach it.

### 2.1 What a workspace means

A Workspace is the shared TaskFlow area in which a team's tasks are accessed.

In this guide, the workspace is the shared environment where your team views and manages its work. How a workspace is created or administered has not yet been specified in the product documentation.

### 2.2 Who is a team member?

A team member is a person included in the same Workspace.

The term describes anyone who belongs to that workspace. It is not a formal product role and does not grant a specific permission level. When step-by-step instructions are published in a future update, each instruction will apply only to team members who have permission to perform that action.

## 3. Understanding tasks

A Task is a discrete unit of work tracked in TaskFlow.

A task represents one piece of work that the team needs to keep track of. Breaking work into individual tasks makes responsibility and progress easier to discuss. While TaskFlow supports creating and managing tasks, the exact fields on a task and the rules for editing task details are still being finalised.

### 3.1 A task is not a complete project plan

A task is a single unit of work. Several tasks may contribute to a larger team goal. This guide explains the approved task concepts and capabilities; it does not define a complete project plan or provide project-planning instructions.

### 3.2 Responsibility and assignment

Tasks can be assigned to team members.

Assignment connects a task to a team member associated with that work. Because the product rules for assignment are still open—such as whether a task can have more than one assignee, whether an assignee is required before saving, or how assignees are selected—this guide explains the concept without providing step-by-step selection instructions.

### 3.3 Due dates

Tasks can have due dates.

A due date is a date associated with a task. The approved product capability establishes that a task can have a due date; it does not yet establish the detailed rules for entering or validating that date. Because those rules are still being confirmed—such as whether a due date is optional, whether past dates are allowed, or what date format is used—this guide does not provide instructions for entering or saving dates.

### 3.4 Status and progress

Task progress can be represented by status.

A status shows how far along a task is. Because TaskFlow's exact status labels, starting status, allowed status changes, and rules for reopening finished tasks have not yet been finalised, this guide does not list specific status names or sequences.

## 4. The six approved TaskFlow capabilities

The following six statements are the complete approved high-level capabilities for TaskFlow, reproduced verbatim:

1. TaskFlow supports creating and managing tasks.
2. Tasks can be assigned to team members.
3. Tasks can have due dates.
4. Task progress can be represented by status.
5. Users can view and organise tasks.
6. Users can review task details and progress.

These statements describe what TaskFlow is designed to support at a high level. Detailed fields, screen controls, validation rules, and step-by-step workflows are still being finalised.

### 4.1 Creating and managing tasks

For this first release, managing a task covers four core actions once their product rules are approved: initial assignment, changing assignment, setting or changing a due date, and updating status. Changing a task's title or written details after creating it is excluded from this first release.

### 4.2 Viewing and organising tasks

TaskFlow supports viewing and organising tasks, though features such as sorting, filtering, labels, categories, saved views, and bulk actions are outside this first release. How a user navigates to a task list and which tasks each team member can view remain to be finalised.

### 4.3 Reviewing task details and progress

TaskFlow supports reviewing task details and progress. Which specific task fields and progress indicators appear to each team member depends on content and visibility rules that are still awaiting product approval.

## 5. Thinking about everyday work

The following examples illustrate how TaskFlow concepts apply to everyday team work. They are general learning examples, not descriptions of confirmed screens or step-by-step workflows.

### Example 1: A piece of work needs an owner

A small team agrees that someone must prepare a weekly sales summary. That piece of work is a task, and linking it to the person responsible illustrates assignment. (How many people can be assigned or how a person is selected in the app is not yet finalised.)

### Example 2: Work has an expected date

The team expects the weekly sales summary to be ready by Friday. Associating a date with the task illustrates the due-date capability. (Whether a due date is required or how dates are formatted is not yet finalised.)

### Example 3: The team wants to understand progress

The team wants a clear way to understand how far along the weekly sales summary is, from the beginning of the work through to its completion. Tracking that state illustrates status. (The exact status names used in TaskFlow are not yet finalised.)

## 6. Understanding what is known and what is not

Reliable product documentation clearly separates confirmed facts from assumptions and open questions so readers are never given inaccurate instructions.

For TaskFlow:

- **Confirmed product facts:** The overall product definition, its browser-based design, and the six high-level capabilities in Section 4.
- **Approved documentation assumptions:** The three core terms (Task, Workspace, and Team member) and the eight-step conceptual interaction sequence described below, as approved in TFSPEC-001. The sequence is conceptual only; it is not an approved operational procedure.
- **Open product decisions:** Detailed fields, workflow steps, screen labels, user permissions, and system messages.

The approved conceptual interaction sequence is:

1. The reader begins in the TaskFlow workspace, having already been given access.
2. The reader opens the task list. This is a conceptual step only; exact navigation remains unspecified under OD-001.
3. The reader chooses the action to create a task. This is a generic action description, not a literal control label.
4. The reader enters the task information defined by approved field rules. Only fields approved for a documented procedure may be included.
5. The reader saves the task. The save action is conceptual; the exact system response remains unspecified.
6. The saved task is conceptually available in the task list, subject to visibility rules under OD-008. OD-011 remains open for any additional user-visible result; no confirmation message, status indicator, navigation change, or other system response is implied.
7. The reader opens a task to review its details. This is a conceptual review step; which details and progress are visible remains governed by OD-008, and the exact navigation for opening an existing task remains unspecified.
8. The reader changes assignment, due date, or status on an existing task only when the relevant action is included in an approved procedure and its dependencies have passed the procedure-drafting gate.

The owner-approved sequence establishes the high-level order and generic action descriptions only. It does not approve literal interface labels, specific field rules, product permission rules, validation, or detailed system responses. The conditional final step does not establish that every action is available to every reader.

### 6.1 Information not specified in the product reference

The approved product reference does not establish:

- where or how TaskFlow is hosted or deployed;
- which browsers or devices are supported;
- pricing or commercial terms;
- authentication and account-security behaviour;
- privacy, data protection, or encryption arrangements;
- availability, backups, or recovery behaviour;
- performance, capacity, or team-size limits;
- accessibility conformance;
- supported languages or regions; or
- what happens when a connection or server fails.

This guide makes no claims about these subjects.

### 6.2 Why this guide does not guess

An instruction such as "select the blue button" would be misleading if the product specification has not approved that button, its label, or its appearance. Similarly, promising a confirmation message would be inaccurate if the system response has not been defined.

For this reason, this guide uses only approved terminology and capability statements, without invented screen descriptions, button names, menu names, field names, error messages, or screenshots.

## 7. Scope of the first documentation release

The following areas are not covered in this first documentation release:

- email or push notifications;
- file attachments;
- third-party integrations;
- billing and subscriptions;
- a native mobile application;
- advanced analytics and reporting;
- task deletion, archiving, duplication, and bulk actions;
- sorting, filtering, labels, categories, and saved views;
- account registration, authentication, and workspace membership administration; and
- changing a task's title or written details after a task has been created.

These are boundaries of the first documentation release rather than claims about whether TaskFlow will support these features in the future.

## 8. Using this guide responsibly

Use the definitions and approved capability statements in this guide to understand the fictional product. Do not treat a general learning example as a literal instruction for interacting with an application.

When step-by-step instructions are approved and added in a future revision, follow the specific procedure for the action you need to perform and check any stated conditions. Do not assume that every team member has permission to perform every action, and do not substitute workflows from other task-management tools when a detail is not covered here.

## 9. Glossary

| Term | Definition |
|---|---|
| Task | A discrete unit of work tracked in TaskFlow. |
| Workspace | The shared TaskFlow area in which a team's tasks are accessed. |
| Team member | A person included in the same Workspace. This definition does not establish roles or permissions. |

**Terminology note:** Assignment, due dates, and status are introduced in Section 3 as important TaskFlow concepts. The related detailed terminology remains proposed in the product reference and is not presented here as approved glossary definitions. Formal glossary entries may be added after the relevant terminology and product rules have been approved.