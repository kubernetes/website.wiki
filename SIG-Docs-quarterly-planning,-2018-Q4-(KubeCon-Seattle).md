This page contains notes from the Kubernetes SIG quarterly planning meeting at KubeCon Seattle 2018.

### Why this page matters

Quarterly planning meetings are where SIG Docs sets our quarterly priorities.

### When's the next quarterly planning meeting?

28 March 2019 (time and agenda TBD)

## SIG Docs 2019 Q1 quarterly planning session

[Meeting notes](https://docs.google.com/document/d/12lgT9usnk2vEKb9Fvnz2stXBZ35xvx8yEPTJDhwicic/edit#) Below are the notes in Markdown

KubeCon Seattle 2018

SIG Docs planning session

10 December 2018 / 10am-2pm / Kubernetes Contributor Day space

# ATTENDEES

* Steve Perry, Brad Topol, Jared Bhatti, Kaitlyn Barnard, Joe Heck, Shavi Dissinayake, Cody Clark, Dominik Tornow, Jennifer Rondeau, Rajakavitha Kodhandapani, Zach Arnold, Zach Corleissen, Andrew Chen, Tim Fogarty 

# AGENDA

## Introduction [10 minutes, 10:00-10:10am] 

* Hello and thank you!

## Retrospective [20 minutes, 10:10-10:30am]

What did we accomplish in 2018?

* Launched the MVP of User Journeys

* Hugo migration

* Internationalization

    * Support for Chinese, Japanese and Korean

    * Might have a German translation soon!

* Doc sprints at a variety of conferences

* Onboarded 4 new release-meisters

* Onboarded 8+ new approvers

* Formalizing the PR-wrangler process

* New contributor guide!

* Started long term (6+ month) project planning

* Fundamental modeling concepts

* Blog migration (Blogger -> Github)

* New working groups (Tools, API doc generation)

* Site analytics, SEO audits

## Planning, Part 1 [30 minutes, 10:30am-11am]

What do we need to focus on during 2019?

* Onboarding new devs 

    * Setup --> Getting Started 

    * Explaining basic and intermediate concepts better

    * Expanding task documentation

    * Improving/Redoing user journeys

* Improving Docs Process:e

    * Defining/Documenting release docs process

    * Review PR review process

* Better CLI and Admin documentation

* Release Notes Process

* Meta information architecture (scope and strategy)

    * Content freshness

* Security Documentation & Bulletins

* Site UX

* Accessibility 

## Planning, Part 2 [60 minutes, 11am-12pm]

How do we get there from here?

* Q1 (Jan-March)

    * Onboarding new devs / admins

        * Define the content plan (Steve Perry)

            * Deliverable: Github project w/ list of issues detailing new onboarding content. 

        * What is K8s? (overview) (Brad, Andrew)

            * Deliverable: Plan out the concepts and content for a new user understanding k8s, meaningful progress on content.

        * Setup --> Getting Started (Jennifer, Chris, Cody)

            * Deliverable: Formulate a list of milestones for Chris. Define new list of content.

        * Redoing User Journeys (Andrew)

            * Deliverable: Create plan and hand off to another.

        * Admins: set up a cluster, how to secure clusters (Zach A)

            * Deliverable: Define a prioritized list of topics that need to be documented for users. 

    * 1.14 release (Jim Angel)

        * Defining/Documenting release docs process (Jim, Jared, Cody)

        * Deliverable: 1.15 handoff complete doc, create release playbook for 1.15 and ongoing releases, doc generation process is documented and works smoothly, & find a home for the content (sig-release vs contrib guide).

    * Meta information architecture (scope and strategy) (Zach, Steve)

        * Deliverable: Make a decision on Pwittrock's Kubectl Docs, determine integration.

    * Accessibility (Rajakavitha Kodhandapani)

        * Deliverable: Make plan with prioritized list of fundamental accessibility issues that need to be addressed. 

* Q2

    * Release Notes (Jennifer)

    * 1.15 release

        * Content audit? Additions to release playbook

    * Meta information architecture (scope and strategy)

        * Content freshness and Auditing

## Lunch [60 minutes, 12pm-1pm]

## Demos and deep dives [60 minutes, 1pm-2pm]

[Andrew, Dominik] Modeling project overview and updates [[Link](https://docs.google.com/presentation/d/17gXwHa918Su-GADHdcKqeY08L79mDUFK-ueBAc2ZAmM/edit?usp=sharing)]

* Modeling: Can we give new users a consistent MODEL of K8s and how it works?

* Current models/interviews in progress: API Server, Master Components, Nodes

* Inside the Kubernetes Scheduler (case study) [[Link](https://docs.google.com/presentation/d/127XoCS9Kharr6NNcKl8tt5MunNmIKR86LjIE_BRogLw/edit?usp=sharing)]

[Jennifer] Release Notes Process / History

* For 1.14: Check in with the release team (SIG-Release) about the release notes process. There's currently no conversation. 

* For Q2, 1.15: Any changes discussed for 1.14 should be implemented in 1.15.