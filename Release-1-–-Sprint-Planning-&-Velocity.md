# Release 1 — Planned Story Points & Velocity (Sprint 1 & 2)

## Estimation method
We used Fibonacci story points (1, 2, 3, 5, 8). Points reflect relative effort (complexity + integration + testing + uncertainty), not time.

## Rules
- Each task has story points.
- Each user story’s points = sum of its tasks.
- Sprint planned points = sum of user stories (and any planned infra/acceptance testing items).
- Sprint velocity = sum of completed story points only (open items do not count).

---

# Sprint 1 — Setup & Planning

Sprint 1 focused on setting up the project foundation: repository structure, CI, documentation structure, initial architecture, backlog setup, and initial mockups.

## User Story S1.1 — Repository & CI setup (10 SP)
| Task | SP |
|---|---:|
| Initialize repository structure and basic files | 2 |
| Configure frontend CI workflow | 3 |
| Configure backend CI workflow | 3 |
| Add initial setup documentation (readme/setup notes) | 2 |
| **User Story Total** | **10** |

## User Story S1.2 — Architecture diagrams (8 SP)
| Task | SP |
|---|---:|
| Create domain model diagram | 3 |
| Create component diagram | 3 |
| Create ER diagram | 2 |
| **User Story Total** | **8** |

## User Story S1.3 — Backlog & planning setup (7 SP)
| Task | SP |
|---|---:|
| Create initial backlog structure for requirements | 3 |
| Write acceptance criteria format and apply it to the initial backlog | 2 |
| Setup the project planning structure (project board / sprint organization) | 2 |
| **User Story Total** | **7** |

## User Story S1.4 — Initial UI mockups (5 SP)
| Task | SP |
|---|---:|
| Create initial UI mockups for upcoming implementation | 3 |
| Add annotations explaining main UI interactions | 2 |
| **User Story Total** | **5** |

## User Story S1.5 — Sprint documentation (2 SP)
| Task | SP |
|---|---:|
| Setup sprint documentation structure and summary format | 1 |
| Write Sprint 1 retrospective notes | 1 |
| **User Story Total** | **2** |

## User Story S1.6 — Define Personas & Accessibility (5 SP)
| Task | SP |
|---|---:|
| Create 4 detailed personas | 3 |
| Document accessibility considerations (motor impairment, visual impairment) | 2 |
| **User Story Total** | **5** |

## User Story S1.7 — External Libraries & Framework Research (3 SP)
| Task | SP |
|---|---:|
| Identify relevant external libraries/frameworks | 2 |
| Document pros/cons comparison and justification | 1 |
| **User Story Total** | **3** |

### Sprint 1 totals
- **Planned SP**: 10 + 8 + 7 + 5 + 2 + 5 + 3 = **40 SP**
- **Completed SP**: **40 SP**
- **Sprint 1 Velocity**: **40 SP**

---

# Sprint 2 — Outdoor Navigation & Core Features

Sprint 2 focused on implementing the first functional outdoor navigation experience: map view, buildings, current location, route display, transportation modes, cross-campus routing, and shuttle support. It also included documentation/infra tasks.

---

## EPIC — Explore the campus map

### User Story 1.1 — View campus maps (5 SP)
| Task | SP |
|---|---:|
| Initialize map view and campus boundaries | 2 |
| Add campus toggle button | 1 |
| Load campus data | 2 |
| **User Story Total** | **5** |

### User Story 1.2 — Distinguish campus buildings (5 SP)
| Task | SP |
|---|---:|
| Create building polygon dataset and render it | 3 |
| Apply building styles and labels | 2 |
| **User Story Total** | **5** |

### User Story 1.3 — See my current location (8 SP)
| Task | SP |
|---|---:|
| GPS localization and building detection | 3 |
| Show user marker | 2 |
| Highlight current building | 3 |
| **User Story Total** | **8** |

### User Story 1.4 — View building information (5 SP)
| Task | SP |
|---|---:|
| Building tap/hover interaction | 2 |
| Building info card UI | 3 |
| **User Story Total** | **5** |

**Epic subtotal**: 5 + 5 + 8 + 5 = **23 SP**

---

## EPIC — Outdoor navigation & transit

### User Story 2.1 — Select start & end destination (8 SP)
| Task | SP |
|---|---:|
| Start & destination inputs | 3 |
| Autocomplete search | 2 |
| Map click selection | 1 |
| Use my location as default | 1 |
| Show markers on map | 1 |
| **User Story Total** | **8** |

### User Story 2.2 — View route on map (8 SP)
| Task | SP |
|---|---:|
| Walking directions routing integration | 3 |
| Connect Google Directions API | 3 |
| Draw route polyline | 2 |
| **User Story Total** | **8** |

### User Story 2.3 — Choose transportation method (5 SP)
| Task | SP |
|---|---:|
| Transportation mode selection | 2 |
| Refresh route | 1 |
| Display ETA | 2 |
| **User Story Total** | **5** |

### User Story 2.4 — Navigate between campuses (5 SP)
| Task | SP |
|---|---:|
| Support routes from/to both campuses | 5 |
| **User Story Total** | **5** |

### User Story 2.5 — Support Concordia shuttle service (8 SP)
| Task | SP |
|---|---:|
| Shuttle bus schedule and transit logic | 3 |
| Shuttle selection option in routing | 3 |
| Display message when shuttle unavailable | 2 |
| **User Story Total** | **8** |

**Epic subtotal**: 8 + 8 + 5 + 5 + 8 = **34 SP**

---
## Testing
### User Story 2.6 — Unit Testing (8 SP)
| Task | SP |
|---|---:|
| Set up testing framework | 2 |
| Write unit tests for campus map features | 2 |
| Write unit tests for navigation features | 2 |
| Integrate tests into CI workflow | 2 |
| **User Story Total** | **8** |

### User Story 2.7 — Automated System/ E2E Testing (5 SP)
| Task | SP |
|---|---:|
| Research E2E testing approach | 2 |
| Implement one E2E test for completed feature | 2 |
| Document test setup | 1 |
| **User Story Total** | **5** |

### User Story 2.8 — SonarQube Analysis (3 SP)
| Task | SP |
|---|---:|
| Install & configure SonarQube | 2 |
| Summarize issues and improvement plan | 1 |
| **User Story Total** | **3** |
---
## Pull Requests & Code Review Process

### User Story 2.9 — Code Review & PR (3 SP)
| Task | SP |
|---|---:|
| Submit structured PRs for implemented features | 1 |
| Conduct peer code reviews | 1 |
| Address review feedback | 1 |
| **User Story Total** | **3** |
---

## Sprint 2 infrastructure / documentation

### Infra planned and completed (12 SP)
| Task | SP |
|---|---:|
| Class diagrams and design patterns documentation | 3 |
| Presentation preparation | 2 |
| Structure Wiki pages | 2 |
| Redesign mockups based on feedback | 3 |
| Update personas | 2 |
| **Infra Total** | **12** |

### Infra planned but still open (4 SP)
- Prepare Sprint retrospective documentation — **2 SP**  
- Plan Sprint 3 — **2 SP**  

---

## Sprint 2 acceptance testing (planned but still open)

The following acceptance testing items are still open and therefore not included in Sprint 2 velocity:

- Campus map view — **1 SP**
- Distinguish campus buildings — **1 SP**
- See current location — **1 SP**
- View building information — **1 SP**
- Start & end destination inputs — **1 SP**
- View route on map — **1 SP**
- Transportation methods — **1 SP**
- Navigation between campuses — **1 SP**
- Concordia shuttle services — **1 SP**

**Acceptance testing open subtotal**: **9 SP**

---

### Sprint 2 totals
**Planned SP**
- Campus map epic: 23
- Outdoor navigation epic: 34
- Testing: 16
- PR & Review: 3
- Infra completed: 12
- Infra still open: 4
- Acceptance testing open: 9

Total planned = 23 + 34 + 16 + 3 + 12 + 4 + 9 = **101 SP**

**Completed SP (Velocity)**
- Campus map epic completed: 23
- Outdoor navigation epic completed: 34
- Testing Completed: 11
- PR & Review Completed: 3
- Infra completed: 12

Total completed = 23 + 34 + 11 + 3 + 12 = **83 SP**

**Sprint 2 Velocity**: **83 SP**

---

# Release 1 summary
| Sprint | Planned SP | Completed SP | Velocity |
|---|---:|---:|---:|
| Sprint 1 | 32 | 32 | 32 |
| Sprint 2 | 101 | 83 | 83 |

## What is still missing after Sprint 2
- Sprint retrospective documentation (planned in Sprint 2, still open)
- Sprint 3 planning (planned in Sprint 2, still open)
- Acceptance testing sign-off items for the implemented features (still open)
