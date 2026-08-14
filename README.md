# LLM Library & Second Brain

> **An information management system for humans and AI agents.**

LLM Library & Second Brain explores how principles from library and information management can be adapted for personal information systems used by humans and AI agents.

It focuses on source preservation, provenance, relationships, retrieval, verification, and sustainable metadata, while exploring how LLMs and AI agents can reduce the labour required to maintain them.

The project begins in Obsidian, but its information model is intended to remain portable and application-independent.

*Status: Concept and early design. Prior art, criticism, references, suggestions, and contributions are welcome.*

---

## Introduction

Like many people experimenting with personal knowledge management, we began with a simple goal: to build a “second brain” that could help us collect, organise, retrieve, and reuse information.

As the collection grew, however, a different problem emerged.

Information became increasingly fragmented across notes, highlights, web clippings, screenshots, documents, conversations, and AI-generated summaries. A search might retrieve a useful fragment without making it easy to locate the original source, reconstruct its context, or understand how an interpretation was derived.

The problem becomes more significant when LLMs and AI agents enter the system. An AI can retrieve, summarise, reorganise, and generate information at remarkable speed—but if provenance, bibliographic references, relationships, and source materials are poorly recorded or preserved, both humans and AI agents may struggle to answer some very basic questions:

- Where did this information come from?
- What was the original source?
- Can I inspect the source in its original context?
- Is this a quotation, a summary, an interpretation, or AI-generated text?
- What evidence supports this claim?
- Has the information been transformed since it was collected?
- How can another human—or another AI agent—verify it?

At that point, we began to wonder whether the problem was being framed incorrectly.

Perhaps a second brain is not only a **note-taking problem** or a **knowledge-management problem**.

It is also an **information-management problem**.

Libraries have spent centuries dealing with remarkably similar questions: how to describe information resources, preserve their provenance, establish relationships between them, provide reliable access, distinguish versions and editions, maintain references, and help users retrieve not merely *something relevant*, but the source they actually need.

**LLM Library & Second Brain** is an exploratory project that asks what happens when principles from library and information management are applied to personal information systems designed for both humans and AI agents.

The goal is not to turn every personal vault into a traditional library catalogue, nor to impose professional cataloguing standards where they provide no practical value. Instead, this project explores which ideas, standards, workflows, and practices from library and information science can make a modern second brain more traceable, retrievable, interoperable, and verifiable—without making it too burdensome to use.

This repository begins as an open design proposal rather than a finished system.

Prior art, criticism, references, alternative approaches, experiments, and contributions are very welcome.


## The Problem

A second brain can begin very simply. A note is saved. A useful passage is highlighted. A webpage is clipped. A screenshot is kept for later. Over time, these individual acts of collection accumulate into a personal information system.

The difficulty is that **collecting information is not the same as managing it**.

As a collection grows, several problems become increasingly apparent.

### 1. Information becomes fragmented

The same subject may be represented across notes, PDFs, webpages, screenshots, bookmarks, highlights, transcripts, conversations, and AI-generated summaries.

Each fragment may remain useful on its own, but the relationships between fragments are easily lost. A quotation may become separated from the passage in which it originally appeared. A screenshot may survive without information about where it came from. A summary may remain long after the document from which it was derived has been forgotten.

The information has not necessarily disappeared. What has disappeared is the structure required to understand it as part of a larger whole.

### 2. Retrieval does not necessarily restore context

Modern search, semantic retrieval, and LLM-assisted retrieval can be remarkably effective at finding relevant information. Yet retrieving a relevant fragment is not necessarily the same as identifying and accessing the source that a user actually needs.

A familiar experience is:

> *I know I saved this somewhere.*

A more difficult problem follows:

> *I found what I saved—but where did it come from?*

A retrieved note may answer an immediate question while providing insufficient information to reconstruct its original context. This becomes particularly important when the user needs to compare an interpretation with the original text, inspect surrounding material, determine which version was consulted, or cite the source elsewhere.

A system that can retrieve information but cannot reliably lead the user back to its source has solved only part of the retrieval problem.

### 3. Provenance becomes difficult to reconstruct

Personal information systems increasingly contain materials produced through different processes: original sources, quotations, personal notes, paraphrases, OCR output, translations, summaries, annotations, and AI-generated or AI-assisted text.

Without sufficient provenance, these categories can gradually become difficult to distinguish.

Months later, a user—or an AI agent—may encounter a statement without knowing whether it is:

- a direct quotation from a source;
- a paraphrase written by the user;
- an interpretation or conclusion;
- text extracted through OCR;
- a summary generated by an AI system; or
- information transformed through several of these stages.

The problem is therefore not merely whether a piece of information can be found, but whether its **origin and transformation history can be understood well enough to evaluate and verify it**.

### 4. AI can amplify both retrieval and uncertainty

LLMs and AI agents make it possible to search, summarise, reorganise, transform, and connect large collections of information with very little effort.

This greatly increases what a personal information system can do.

It can also magnify weaknesses that were previously easier to ignore.

If source relationships are unclear, an AI can reproduce that ambiguity at scale. If a summary has become detached from its source, an agent may retrieve and summarise the summary again. If quotations, interpretations, and generated text are insufficiently distinguished, subsequent outputs may inherit those distinctions poorly—or lose them altogether.

The result can be a system in which information becomes easier to retrieve and reuse while becoming harder to trace and verify.

### 5. More structure is not automatically the answer

Many of these problems can be reduced by recording more metadata, maintaining clearer relationships, preserving source materials, distinguishing versions, and applying more consistent organisational practices.

But structure has a cost.

A personal information system cannot reasonably require its user to perform professional-level descriptive work for every webpage, screenshot, quotation, or passing thought. If adding an item requires extensive manual cataloguing, the system may become theoretically well organised but practically unusable.

This creates a central tension:

> **Too little structure makes information difficult to trace, relate, and verify. Too much structure makes the system difficult to maintain.**

The challenge is therefore not to maximise structure, but to determine **how much structure is useful, where it is useful, and how much of the associated work can be performed or assisted by machines without sacrificing human judgement and control**.

This is where the combination of library and information management practices with LLMs and AI agents becomes particularly interesting.

Practices that were once too labour-intensive for a personal information system may become practical when parts of description, linking, checking, and routine maintenance can be assisted by machines. At the same time, the principles developed for managing information remain valuable precisely because machines can now transform information at a scale and speed that make provenance, identification, and verification more—not less—important.


## What Libraries Already Know

The technologies involved may be new, but many of the underlying information-management problems are not.

Libraries, archives, and other information services have long had to manage collections in which resources must remain identifiable, discoverable, accessible, and understandable over time. They have developed principles, standards, and practices for describing resources, recording relationships, distinguishing versions, preserving provenance, providing access, and supporting users in finding and evaluating information.

Not all of these practices belong in a personal information system. Many were developed for institutions, professional workflows, shared catalogues, or collections operating at a scale and level of formality very different from an individual second brain.

The underlying questions, however, remain remarkably relevant.

### Description

An information resource needs enough description to be identified and found.

In a library catalogue, this may involve structured descriptive metadata. In a personal information system, the appropriate description may be much lighter. The principle remains useful: a resource should not depend entirely on its contents—or on the user's memory—for its future identification.

A filename such as `IMG_20260814_153421.jpg` may preserve a file perfectly while telling a future user very little about what it represents.

### Relationships

Information resources rarely exist in isolation.

A translation relates to an original text. An OCR transcript derives from an image or scan. A quotation occurs within a larger work. A summary describes another resource. An annotation comments upon something else. A revised document succeeds an earlier version.

Recording these relationships can be as important as describing the individual resources themselves.

For a human user, relationships help reconstruct context. For an AI agent, they can provide explicit paths through a collection instead of requiring every relationship to be inferred anew from textual similarity.

### Provenance

Knowing **where information came from and what has happened to it** is essential when information must be evaluated, cited, corrected, or verified.

This does not require an elaborate provenance record for every personal note. It does require recognising that an original source, an extracted passage, an OCR transcription, a translation, a summary, and an interpretation are not interchangeable information objects.

Their relationships and transformation histories matter.

### Identification and access

Finding something relevant is only one part of successful information retrieval.

A useful system should also help a user determine what has been found, distinguish it from similar or related resources, and obtain access to the appropriate source when it is available.

For a personal information system, this may mean preserving enough information to move from:

"This note appears relevant."

to:

"This note was derived from this source, from this version, at this location, and I can inspect it."

The difference becomes especially important when information is used for research, writing, decision-making, or any task in which the source must be checked rather than merely recalled.

### Authority and consistency

Collections become more difficult to navigate when the same person, organisation, work, subject, or concept is represented inconsistently.

Libraries address this problem through forms of authority control and controlled access. A personal system does not necessarily need a traditional authority file, but the underlying principle can still be useful.

`OpenAI`, `Open AI`, and an accidentally duplicated entity should not silently become three unrelated concepts merely because they entered the collection through different workflows.

The same principle applies to names, subjects, titles, identifiers, and other recurring entities.

### Preservation of context

Preserving a file is not necessarily the same as preserving the information required to understand it.

A quotation without its source, a screenshot without its origin, a dataset without documentation, or an AI-generated summary without information about what was summarised may remain technically accessible while losing part of its informational value.

For a second brain, preservation therefore concerns not only whether an object continues to exist, but whether enough context survives for that object to remain intelligible and useful.

---

The purpose of applying these ideas is not to reproduce a library management system inside a personal vault.

It is to ask a more practical question:

> **Which principles from library and information management remain useful when the collection belongs to an individual, much of the routine work can be assisted by machines, and both humans and AI agents need to use the resulting information?**

Some professional practices will be unnecessary. Some can be simplified. Some may become unexpectedly useful when automation reduces their cost. Others may need to be reconsidered because an AI agent interacts with information differently from a human catalogue user.

The aim is therefore not to import library practice wholesale, but to identify what is worth preserving, what can be adapted, and what can now be made practical.


## What We Are Building

**LLM Library & Second Brain** is an experimental information-management environment for personal collections used by both humans and AI agents.

The project currently uses **Obsidian** as its primary working environment, but the underlying model is not intended to depend on a single application. Markdown files, open or widely used metadata formats, persistent source materials, and explicit relationships are preferred where practical so that information remains portable and understandable outside a particular interface.

Rather than treating the second brain as a collection of notes alone, the project treats it as a collection of **information resources and the relationships between them**.

These may include books, articles, webpages, photographs, screenshots, videos, transcripts, notes, quotations, bibliographic records, OCR output, translations, summaries, annotations, datasets, conversations, and other materials.

### A source layer

Original or source materials should be retained where practical.

Derived information—such as an OCR transcription, quotation, translation, annotation, or summary—should remain connected to the resource from which it was derived. The aim is to make it possible to move backwards from a derived fragment to its source rather than allowing useful information to become permanently detached from its context.

### A descriptive layer

Resources need enough metadata to support identification, retrieval, relationships, and later management.

The amount and type of description should depend on the resource and its intended use. A book, a personal photograph, a webpage, and a temporary note do not require identical treatment.

Where established standards or practices provide useful solutions, the project should adapt them rather than invent incompatible alternatives without reason.

### A relationship layer

Explicit relationships connect resources that belong together.

These relationships may describe derivation, quotation, translation, annotation, version, part–whole relationships, references, authorship, subjects, or other meaningful associations.

Links should serve not merely as navigation, but where useful as statements about **how two resources are related**.

### A human layer

The system remains a personal information environment.

Humans should be able to collect information quickly, understand how it has been organised, inspect original sources, correct machine-generated descriptions, and override automated decisions.

Uncertainty should be exposed rather than silently resolved where human judgement is required.

### An agent layer

LLMs and AI agents can assist with work that would otherwise make structured information management impractical at a personal scale.

Potential tasks include:

- extracting and proposing metadata;
- assisting with OCR and transcription;
- identifying possible duplicates and related resources;
- suggesting links and relationships;
- normalising recurring names and entities;
- checking required fields and structural consistency;
- generating summaries while retaining links to their sources; and
- assisting with routine maintenance and retrieval.

Automation should reduce information-management labour without obscuring provenance or removing meaningful human control.

### A reference and retrieval layer

The system should support more than finding a relevant passage.

Where the available information permits, a human or agent should be able to follow a result back through its relationships to identify the resource from which it came, inspect the appropriate source, and determine what supports a statement or interpretation.

The intended direction is therefore:

> **find → identify → access → inspect → verify → reuse**

rather than simply:

> **search → answer**

---

This is not intended to be a single monolithic application.

The repository is expected to develop as a collection of interoperable conventions, schemas, workflows, agent instructions, skills, validation tools, and reference implementations. Some components may be useful independently; others may form part of a larger personal library and second-brain workflow.

Obsidian is where the experiment begins. The information model should be able to outlive it.


## Design Principles

The project is guided by a small set of principles. They are intended to provide practical criteria for evaluating future schemas, workflows, tools, and automation rather than prescribing a single implementation.

### 1. Preserve the source

Where practical, derived information should remain traceable to the source from which it originated.

A summary should not replace its source. An OCR transcription should not silently replace the image from which it was extracted. An annotation should remain distinguishable from the material being annotated.

Transformation should add to the information environment rather than erase the path back to its origin.

### 2. Information is not knowledge

This project deliberately describes itself as an **information-management system**.

Recorded text, metadata, documents, notes, and retrieved passages are information resources. Their presence in a system does not by itself constitute human knowledge or understanding.

LLMs can assist with organising, transforming, retrieving, and interpreting information, but the ability to generate a plausible answer should not be confused with evidence that the underlying information has been understood, evaluated, or verified.

### 3. Relationships should be explicit where they matter

Not every connection requires formal description. Important relationships, however, should not depend entirely on textual similarity or machine inference.

Where useful, the system should record whether one resource quotes, translates, summarises, annotates, derives from, revises, or forms part of another.

A link should be capable of expressing meaning, not merely location.

### 4. Use enough structure, but no more than necessary

Structure should serve retrieval, identification, context, management, and verification.

Metadata or procedures that provide little practical benefit should not be added merely because a professional standard makes them possible.

Different resources and workflows may require different levels of description.

> **The objective is not maximum structure, but sufficient structure at a sustainable cost.**

### 5. Prefer established practice to unnecessary reinvention

Where library and information science, archives, digital preservation, or related fields already provide an appropriate concept, vocabulary, standard, or practice, the project should examine and adapt that work before inventing a new alternative.

Standards should not be adopted merely for the sake of compliance. Neither should established solutions be discarded merely because they pre-date LLMs.

### 6. Automation should reduce labour, not hide decisions

LLMs and AI agents should be used where they can reduce repetitive information-management work.

Machine-generated metadata, relationships, corrections, and transformations should remain inspectable where their accuracy or interpretation matters. Where meaningful uncertainty exists, the system should preserve or expose that uncertainty rather than silently presenting an inference as fact.

Human judgement remains particularly important when a decision affects meaning, provenance, identity, or the interpretation of a source.

### 7. Design for both human and machine use

Information should remain understandable and manageable by humans while also being sufficiently structured for AI agents and other tools to work with it reliably.

A system optimised exclusively for machine processing risks becoming opaque to its owner. A system dependent entirely on implicit human understanding may be difficult for agents to use consistently.

Neither the human nor the agent should be treated as an afterthought.

### 8. Preserve portability and reversibility

The information collection should not become unnecessarily dependent on a particular application, model provider, agent framework, or proprietary interface.

Open, documented, and widely supported formats should be preferred where practical. Automated transformations should be reversible or traceable where loss of the previous state would matter.

Tools will change. The information should be able to survive them.


## Scope and Non-goals

**LLM Library & Second Brain** is concerned primarily with the **information-management layer** of a personal library and second-brain environment.

Its focus is on how information is described, related, traced, retrieved, verified, transformed, and maintained when both humans and AI agents participate in the system.

The project may develop or document:

- information models and metadata conventions;
- relationships between source and derived resources;
- workflows for collection, description, OCR, transcription, annotation, translation, summarisation, and verification;
- conventions for provenance and references;
- agent instructions and reusable skills;
- validation rules and quality-control checks;
- mappings or adaptations of relevant library and information science standards;
- workflows for personal and small-library collections;
- integrations with existing tools and services; and
- small reference implementations where they are useful for demonstrating or testing an approach.

The scope may evolve as the project develops. The following, however, are not current goals.

### Not a replacement for existing tools

The project does not intend to recreate software that already solves a problem adequately.

It is not intended to become a replacement for Obsidian, a reference manager, an integrated library system, an OCR engine, a database management system, an LLM, or an agent framework.

Where suitable tools already exist, **integration, adaptation, and interoperability are preferred to reinvention**.

### Not a complete professional cataloguing system

Professional cataloguing standards contain considerably more detail than most personal collections require.

This project may borrow concepts, structures, vocabularies, or practices from professional cataloguing where they provide practical value. It does not assume that every personal resource requires a complete bibliographic record or that institutional workflows should be reproduced unchanged.

The appropriate level of description should depend on the resource, the use case, and the cost of maintaining it.

### Not an attempt to automate human judgement away

Automation is intended to reduce repetitive labour, not to make every information-management decision without human involvement.

Some tasks can be automated safely. Others can be proposed by a machine and reviewed by a human. Some decisions may remain primarily human because they depend on interpretation, context, uncertainty, or individual preference.

The project should distinguish between these cases rather than treating maximum automation as an objective in itself.

### Not tied permanently to Obsidian

Obsidian is the current working environment and an important reference implementation for the project.

It is not the conceptual boundary of the system.

Where practical, information and metadata should remain usable through ordinary files, documented structures, or interoperable formats so that the collection can migrate to other tools in the future.

### Not a universal second brain

Different people have different collections, purposes, tolerances for structure, and ways of thinking.

This project does not attempt to prescribe one correct method of personal knowledge management.

Instead, it aims to develop **modular and adaptable information-management practices** that can be adopted selectively. A user should be able to use a useful convention, workflow, skill, or validation rule without adopting the entire system.

### Not a finished specification

This repository begins as an experiment and an open design proposal.

Some ideas will change. Some will prove unnecessary. Existing standards or projects may already provide better solutions to problems identified here. Implementations may reveal assumptions that need to be reconsidered.

That is part of the purpose of making the work public.

Prior art, corrections, criticism, references, alternative designs, experiments, Issues, and pull requests are welcome.

The aim is not to defend an original design at all costs, but to arrive at a system that works.


## Current Status and Roadmap

### Current status

**Stage: Concept and early design**

LLM Library & Second Brain is currently at an early exploratory stage.

The repository is being made public before the system is fully specified or implemented. The immediate purpose is to document the problem, establish initial design principles, identify relevant prior work and standards, and provide a place where the proposed approach can be examined and improved openly.

At this stage:

- the overall concept and problem space are being defined;
- existing personal workflows and information structures are being examined;
- relevant practices and standards from library and information science are being identified;
- possible metadata, provenance, relationship, and validation models are being explored; and
- implementation choices remain deliberately open.

Nothing in the current design should be regarded as a final specification.

### Roadmap

Development is expected to proceed incrementally rather than towards a single large release.

#### 1. Document the existing environment

Examine the structures, conventions, resource types, and workflows already present in the working collection.

The aim is to identify what already works, where information is being lost or duplicated, and which practices should be formalised rather than replaced.

#### 2. Develop the information model

Define the principal types of resources and relationships that the system needs to represent.

This includes questions such as how sources and derived resources relate, how provenance should be recorded, how versions and transformations should be distinguished, and which distinctions are useful enough to justify maintaining them.

#### 3. Develop practical metadata conventions

Identify a minimum useful level of description for different resource types and use cases.

Where appropriate, existing LIS standards, vocabularies, and practices will be mapped, adapted, or simplified rather than recreated.

The objective is not universal metadata completeness, but metadata that provides sufficient value for identification, retrieval, management, and verification.

#### 4. Formalise workflows

Document repeatable workflows for activities such as:

- collecting and describing resources;
- web clipping and source preservation;
- OCR and transcription;
- quotation and annotation;
- translation and summarisation;
- personal and small-library cataloguing;
- source verification and reference checking; and
- maintenance, correction, and migration.

#### 5. Develop reusable agent skills and instructions

Where a workflow is sufficiently stable, encode appropriate parts of it as reusable instructions, skills, or agent-assisted procedures.

These components should make routine work easier without concealing uncertainty, provenance, or decisions that require human judgement.

#### 6. Add validation and quality control

Develop lightweight checks for structural consistency, missing or malformed metadata, broken relationships, uncertain machine-generated content, and other conditions that may reduce reliability.

Validation should assist maintenance without turning ordinary information collection into a burdensome compliance exercise.

#### 7. Build and test reference implementations

Use small implementations and real collections to test whether the proposed conventions work in practice.

Obsidian will serve as the initial working environment, but implementations should help test the information model rather than define its limits.

#### 8. Refine through use and contribution

Revise the design in response to practical experience, prior art, standards, research, Issues, pull requests, and contributions from others.

Useful components may eventually develop into independent schemas, skills, workflows, templates, validators, mappings, or tools.

---

This roadmap is directional rather than contractual.

Priorities may change when a simpler solution is discovered, an existing project already solves a problem, or practical use demonstrates that an idea is more expensive to maintain than the value it provides.

**Finding that something does not need to be built is also progress.**


## Terminology and References

Clear terminology is particularly important in a project that brings together library and information science, personal information management, knowledge management, LLMs, and AI agents. Different communities may use the same word differently—or use different words for substantially similar concepts.

### Terminology policy

Where an established library and information science term adequately describes a concept, this project prefers to begin with the established terminology rather than introduce a new term unnecessarily.

The **Online Dictionary for Library and Information Science (ODLIS)** is used as a principal reference for general LIS terminology. More specialised concepts should be checked against the relevant authoritative standards, vocabularies, documentation, or professional sources where appropriate.

Terminology from AI, software, personal knowledge management, and other fields will be used where it describes concepts specific to those domains or where no suitable LIS term exists.

The purpose is not to force every concept into library terminology, but to avoid unnecessary reinvention and conceptual ambiguity.

### Information and knowledge

Unless a particular context requires otherwise, this project does not use *information* and *knowledge* as interchangeable terms.

The system manages recorded information and information resources. How that information contributes to human knowledge, understanding, interpretation, or decision-making is a related but distinct question.

This distinction is one reason the project describes itself as an **information-management system for humans and AI agents** rather than simply as a knowledge base.

### Initial reference

**ODLIS — Online Dictionary for Library and Information Science**  
ABC-CLIO / Libraries Unlimited  
https://odlis.abc-clio.com/

Additional standards, research, projects, and references will be added as the relevant parts of the system are developed.

References are expected to grow with the project rather than being assembled merely to create an appearance of completeness.


## Contributing

Contributions are welcome, particularly while the project is still at an early design stage.

Contributions do not need to involve code. Useful contributions may include:

- identifying relevant prior art, research, standards, or existing projects;
- correcting misuse or misunderstanding of LIS concepts and terminology;
- proposing simpler or more maintainable approaches;
- identifying use cases or failure modes that the current design overlooks;
- testing proposed approaches against real personal or small-library collections;
- suggesting mappings to existing standards or vocabularies;
- improving documentation, schemas, workflows, agent instructions, or validation rules; and
- contributing reference implementations or integrations.

Issues, pull requests, references, criticism, and suggestions are welcome.

If an existing standard, project, tool, or practice already solves a problem better than something proposed here, please point to it.

**The objective is not to build everything ourselves. It is to build only what is useful, reuse what already works, and make the pieces work together.**

---

## Licence

Unless otherwise stated, the documentation and other non-software content in this repository are licensed under the [Creative Commons Attribution-NonCommercial 4.0 International Licence (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/).

For commercial use, please contact the project maintainer to discuss separate licensing.

Software added to this repository may be distributed under a separate software licence, as specified with the relevant files.
