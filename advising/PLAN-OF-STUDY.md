# Plan of Study

**Plan version:** 0.1  
**Established:** 2026-12-21  
**Current phase:** Phase 0 — setup and calibration  
**Status:** Provisional; the first diagnostic cycle will refine the detail.

## Purpose

Build a durable, self-directed course of study that develops practical competence, technical understanding, evidence of work, and a path toward employment, while remaining connected to the wider Agada project.

This is not a promise to study every subject at once. The curriculum has a centre of gravity, supporting disciplines, and elective areas. The active workload must remain smaller than the full list of interests.

## Long-range outcomes

1. Develop the practical skills and conceptual understanding expected of a capable junior Linux / systems administrator.
2. Prepare for and pass the RHEL 10 RHCSA (EX200) by the end of 2027, provided the diagnostic evidence supports readiness.
3. Build dependable foundations in networking, operating systems, scripting, programming, and computer science.
4. Complete meaningful programming and web projects that demonstrate implementation, problem-solving, and the ability to finish work.
5. Develop a coherent public record of selected coursework, labs, projects, notes, and learning artifacts.
6. Preserve an ongoing education in computing history, Unix culture, software design, ethics, and the social context of technology.

## Curriculum architecture

### A. Professional spine — Linux and systems administration

**Priority: highest.**

This is the main professional direction and the principal certification path.

Core subject areas include:

- Linux command line, files, text processing, documentation, and shell use
- Users, groups, permissions, ownership, ACLs, and privilege
- Packages, repositories, processes, services, systemd, and logs
- Storage, partitions, filesystems, swap, LVM, and persistent mounts
- Networking, hostname resolution, firewalls, and network services
- SSH and secure administration
- Boot process, targets, recovery, and troubleshooting
- SELinux and system security
- Shell scripting and repeatable administration
- Virtual machines, lab design, and reproducible system practice

Use the official RHEL 10 EX200 objectives as the certification boundary. The exam is performance-based: the goal is to perform tasks independently and leave configurations working, including after reboot. Reading about a task is not sufficient evidence of readiness.

### B. Supporting foundations — networking, systems, and computer science

**Priority: high, integrated with the professional spine.**

Study the concepts behind the systems being administered:

- TCP/IP, addressing, subnetting, routing, DNS, DHCP, ports, and common protocols
- Client/server architecture and the layered nature of network communication
- Operating-system concepts, processes, memory, filesystems, and permissions
- Hardware and architecture fundamentals as useful to troubleshooting
- Data structures, algorithms, logic, and computational thinking
- Security fundamentals and threat-aware administration

Prefer to connect these subjects to the current Linux lab rather than create a second full-time curriculum beside it.

### C. Programming and software development

**Priority: high, but bounded.**

Programming is both an independent interest and a practical systems skill.

Current and potential strands:

- The Odin Project, using the Ruby path as the intended web-development route and applying the work to a real project.
- Python as a general-purpose language for fundamentals, problem-solving, scripting, and automation.
- C as a route into lower-level programming and the relationship between software and the machine.
- BASIC and vintage systems as a historical and exploratory elective.
- Git, testing, debugging, program design, and readable documentation across languages.

The guiding idea is transferable programming knowledge. Do not turn every language into a competing full course. Use a language when it helps answer a question or build something.

### D. Structured university-style courses

**Priority: planned sequence, not an unlimited parallel course load.**

Potential University of Helsinki sequence:

1. Introduction to Programming (Python MOOC)
2. Advanced Course in Programming (Python MOOC)
3. Reassess whether Full Stack Open or another Helsinki course adds something not already learned through The Odin Project and current projects.
4. Consider computing, society, AI, security, or other courses when they support the wider curriculum.

The University of Helsinki's current English-language 2026–27 listing shows Introduction to Programming (Python, 5 ECTS) as free and open for independent study, with a June 5, 2027 deadline to complete the course and exam for credit. The Advanced Course in Programming is listed as a separate 5 ECTS follow-on. The course material site and implementation listings can display different availability dates, so check the live course and MOOC pages before committing. Passing the required exercises and exam, then completing the Open University registration process, is required for an official credit record. See the [Introduction to Programming listing](https://opin.fi/en/study-options/HY/introduction-to-programming/56317c20-91b7-432c-8135-d50cc0c40aed), [Advanced Course listing](https://opin.fi/en/study-options/HY/advanced-course-in-programming/be77bc01-06f3-4802-af61-f207b6b97404/implementations/356511b6-a425-44c3-bc6c-fa5334ae1f94), and [MOOC material and exam information](https://programming-26.mooc.fi/).

### E. Computing history, culture, design, and society

**Priority: continuous secondary strand.**

Subjects include Unix and operating-system history, the history of programming languages, software engineering, internet culture, open-source communities, vintage computing, computing and society, technology ethics, and the social consequences of technical systems.

These subjects are not distractions from technical education. They provide context and help develop judgment. Their workload should remain proportionate to the current professional and practical priorities.

### F. Agada projects and independent work

**Priority: applied integration.**

Projects can serve as laboratories for combining skills. Relevant outputs may include websites, small programs, system documentation, self-hosted services, experiments, essays, and other creative work.

A project is useful educational evidence when the repository records what was attempted, what was learned, what failed, and what can now be done independently.

## Active-load rule

At any given time, aim for:

- **One primary professional track:** currently Linux / RHEL / RHCSA preparation.
- **One substantial structured secondary track:** currently The Odin Project, with work tied to an actual project.
- **One or two supporting books or references:** selected because they support current topics.
- **A small amount of elective exploration:** C, BASIC, vintage systems, history, or other interests, preferably attached to a concrete experiment.

Helsinki programming courses are planned candidates. They should be sequenced deliberately rather than added automatically on top of every active commitment.

## Workload model

The ordinary planning baseline is 20–30 hours, but this is a flexible allocation model, not a timetable.

| Area | Busy week (10–20h) | Typical week (20–30h) | High-capacity week (40–60h) |
|---|---:|---:|---:|
| Linux / RHEL / systems labs | 6–9h | 9–13h | 12–18h |
| Programming / The Odin Project / CS | 2–4h | 5–7h | 7–12h |
| Networking and supporting foundations | 1–2h | 2–3h | 3–5h |
| Reading, history, and elective work | 0–2h | 2–4h | 4–8h |
| Review, documentation, and diagnostics | 1h | 2–3h | 2–4h |
| Additional project or deep-work time | — | — | 5–13h |

The ranges are deliberately approximate and do not all need to be filled to their maximum. The busy-week model protects the primary thread. The high-capacity model adds depth, not a larger permanent list of obligations.

## How work should be learned and evidenced

For important topics, use a cycle like this:

1. **Orient:** read a chapter, course section, man page, or reliable reference.
2. **Explain:** describe the concept in your own words, including what problem it solves.
3. **Implement:** perform the task in a real or virtual lab.
4. **Vary:** change an assumption, introduce a failure, or solve a related task.
5. **Retrieve:** return later and perform or explain it without simply copying the instructions.
6. **Record:** save useful notes, commands, scripts, screenshots where appropriate, test results, and a short reflection.

Not every study session requires all six steps. The cycle describes what meaningful learning should eventually produce.

## What counts as progress

- A lab completed independently, with a record of the task and result.
- A concept explained accurately without reading a prepared answer.
- A fault diagnosed and corrected.
- A program or feature implemented and tested.
- A course assignment passed or reviewed by its provider.
- A useful technical note, diagram, script, or reproducible example.
- A previous skill retrieved after a delay and used in a new situation.

Hours and pages read can be recorded when useful, but they are supporting measures rather than the primary evidence.

## Review and revision

This plan is version 0.1. We should revise it after initial diagnostics and after meaningful changes in available time, goals, or demonstrated competency. Significant changes belong in [DECISIONS.md](DECISIONS.md).
