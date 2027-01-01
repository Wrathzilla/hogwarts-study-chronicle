# HOGWARTS STUDY CHRONICLE
## Master Product Specification & Development Workflow
### Version 2.0

---

# PART 1 — PROJECT OVERVIEW

## 1.1 Objective

Develop a personalised, Harry Potter-inspired, offline-first study productivity application for a single medical student.

The application must combine:

- Gamified studying.
- House selection and progression.
- Candle-based study timers.
- Daily and weekly quests.
- Academic subject and topic management.
- Recommended study planning.
- Customisable magical environments.
- Gold-based economy.
- Collectible magical items.
- Rare artefacts.
- Study statistics and streaks.

The application must be installable on an iPhone through Safari's Add to Home Screen functionality.

## 1.2 Core constraints

- One user.
- Zero recurring operating costs.
- No paid APIs.
- No backend.
- No authentication.
- No cloud database.
- Local persistence of personal data.
- GitHub Pages for application hosting.
- GitHub repository as the academic content management interface.
- Offline functionality after initial installation and caching.

The application is a PWA, not a native iOS application.

---

# PART 2 — TECHNOLOGY ARCHITECTURE

## 2.1 Technology stack

Use:

- React.
- TypeScript.
- Vite.
- Tailwind CSS.
- Zustand.
- Dexie.js for IndexedDB.
- Framer Motion.
- Service Workers.
- PWA manifest.
- GitHub Pages.

Use compatible stable dependencies.

## 2.2 Data architecture

Separate application content from personal user data.

There must be two independent data sources.

### A. REMOTE CONTENT CATALOGUE

Stored in the GitHub repository.

Managed by the developer through GitHub's web interface.

Contains:
- Subjects.
- Topics.
- Topic descriptions.
- Topic categories.
- Default difficulty.
- Suggested study durations.
- Academic metadata.
- Optional recommended prerequisites.

### B. LOCAL USER DATABASE

Stored in the user's browser using IndexedDB.

Contains:
- Selected house.
- Study sessions.
- Completed topics.
- Topic progress.
- Personal deadlines.
- Study plans.
- Daily quests.
- Weekly quests.
- Gold.
- XP.
- House points.
- Inventory.
- Room configuration.
- Achievements.
- Streaks.
- Settings.

The two data sources must never overwrite each other.

---

# PART 3 — GITHUB-BASED ACADEMIC CONTENT MANAGEMENT

## 3.1 Primary requirement

The developer must be able to add, modify and remove subjects and topics directly through the GitHub website.

This must NOT require:
- Editing React components.
- Changing application source code.
- Running Claude Code.
- Rebuilding the application manually.
- Accessing a development environment.

The application must automatically consume the updated catalogue.

## 3.2 Repository structure

Create:

hogwarts-study-chronicle/

- CLAUDE.md
- README.md
- docs/
  - MASTER_SPEC.md
  - WORKFLOW.md
  - DATABASE_SCHEMA.md
  - GAME_MECHANICS.md
  - ACADEMIC_SYSTEM.md
  - TESTING_STRATEGY.md
  - CHANGELOG.md

- public/
  - content/
    - subjects.json
    - topics/
      - anatomy.json
      - physiology.json
      - biochemistry.json
      - pathology.json
      - pharmacology.json
      - microbiology.json
      - forensic-medicine.json
    - catalogue-version.json

- src/
  - features/
  - components/
  - services/
  - database/
  - stores/
  - hooks/
  - utils/
  - types/

## 3.3 Subject data structure

Every subject must have:

- Unique ID.
- Subject name.
- Description.
- Display order.
- Category.
- Active/inactive status.
- Associated topic file.

Example:

{
  "id": "anatomy",
  "name": "Anatomy",
  "description": "Study of human anatomical structures.",
  "category": "medical",
  "topicFile": "topics/anatomy.json",
  "active": true,
  "displayOrder": 1
}

## 3.4 Topic data structure

Every topic must contain:

- Unique topic ID.
- Subject ID.
- Topic name.
- Description.
- Parent topic, if applicable.
- Difficulty.
- Suggested study duration.
- Optional prerequisites.
- Display order.
- Active status.

Support hierarchical topics.

Example:

Subject: Anatomy

- Upper Limb
  - Brachial Plexus
  - Axilla
  - Shoulder Joint
  - Arm Compartments
- Lower Limb
  - Femoral Triangle
  - Gluteal Region
  - Popliteal Fossa
- Neuroanatomy
  - Cranial Nerves
  - Brainstem
  - Spinal Cord

Do not limit the number of topics or nesting levels unnecessarily.

## 3.5 GitHub editing workflow

The developer should be able to:

1. Open the GitHub repository.
2. Navigate to public/content/subjects.json.
3. Select Edit.
4. Add a new subject or modify an existing one.
5. Commit changes.

For adding topics:

1. Open the relevant subject JSON file.
2. Add the topic and its metadata.
3. Commit changes.

For adding an entirely new subject:

1. Add the subject to subjects.json.
2. Create a corresponding topic JSON file.
3. Commit the changes.

The application must recognise new content without source-code modifications.

## 3.6 Catalogue synchronisation

Implement a catalogue synchronisation service.

Requirements:

- Fetch the remote catalogue on application launch when online.
- Check the catalogue version.
- Detect changes.
- Update the local catalogue cache.
- Preserve existing student progress.
- Preserve completed topic status.
- Preserve personal deadlines.
- Handle removed or renamed topics safely.
- Support offline fallback.

Do not overwrite personal topic progress when remote catalogue changes.

Use stable topic IDs rather than topic names to associate progress.

If a topic is removed from the remote catalogue, archive its local progress instead of immediately deleting it.

If a topic is renamed, preserve its history using its unchanged ID.

Allow manual catalogue refresh from Settings.

Show the last successful catalogue synchronisation date.

The application must continue functioning with the last successfully cached catalogue when offline.

Do not make the student wait for remote content synchronisation before accessing the application.

## 3.7 Bulk content management

Because the catalogue may eventually contain hundreds or thousands of topics, support bulk import.

Provide a documented JSON format and optionally CSV-to-JSON conversion instructions.

The developer should be able to:
- Add multiple topics at once.
- Import an entire subject.
- Update topic metadata.
- Validate IDs.
- Detect duplicates.
- Detect invalid subject references.

Create a catalogue validation script that can be run locally or through GitHub Actions.

The validation process should not require a paid GitHub feature.

---

# PART 4 — ACADEMIC STUDY MANAGEMENT

## 4.1 Academic dashboard

Create a dedicated academic section.

Display:

- All available subjects.
- Total topics.
- Completed topics.
- Topics in progress.
- Topics not started.
- Upcoming deadlines.
- Overdue topics.
- Subject-wise progress.
- Recently studied topics.

Allow filtering by:
- Subject.
- Topic status.
- Difficulty.
- Deadline.
- Priority.

## 4.2 Topic status

Every topic must support:

1. Not Started.
2. In Progress.
3. Needs Revision.
4. Completed.

The student can update status manually or through study-session completion.

Do not automatically mark a topic completed merely because the timer has run.

Provide an option to mark a topic as completed after the student has finished studying and reviewing it.

## 4.3 Topic progress

Track:

- Total study sessions.
- Total focused minutes.
- Last studied date.
- Revision count.
- Current status.
- Personal confidence rating.

Allow the student to rate confidence from 1 to 5.

This rating should influence study recommendations.

---

# PART 5 — PERSONAL DEADLINES AND RECOMMENDED STUDY PLAN

## 5.1 Objective

Implement an intelligent but lightweight study planning system.

The student should be able to enter examination dates, topic deadlines and personal study targets.

The application should then generate a recommended study plan.

This is not an AI-dependent feature.

It should operate entirely locally using deterministic scheduling logic.

## 5.2 Deadline creation

Allow users to create deadlines for:

- Entire subjects.
- Individual topics.
- Topic groups.
- Examinations.
- Revision sessions.
- Personal academic milestones.

Every deadline must contain:

- Unique ID.
- Associated subject.
- Associated topic, if applicable.
- Deadline date.
- Optional deadline time.
- Priority.
- Estimated study duration.
- Completion status.
- Optional notes.

Priority levels:

- Low.
- Normal.
- High.
- Critical.

Allow deadlines to be edited and deleted.

## 5.3 Study availability configuration

Ask the student to configure:

- Available study days.
- Approximate available hours per day.
- Preferred study times.
- Maximum continuous study duration.
- Preferred break duration.
- Weekly study target.
- Rest days.

Allow changes at any time.

Do not assume the student has identical availability every day.

## 5.4 Recommended study plan

Create a dedicated screen called:

THE STUDY PLAN

The planner should recommend what the student should study each day.

Inputs:

- Upcoming deadlines.
- Topic difficulty.
- Estimated study duration.
- Topic completion status.
- Confidence rating.
- Available study hours.
- Revision requirements.
- Examination dates.

Outputs:

- Recommended subjects.
- Recommended topics.
- Suggested study duration.
- Suggested study date.
- Priority.
- Deadline.
- Revision recommendations.

Example:

MONDAY:
- Anatomy: Brachial Plexus – 60 minutes.
- Physiology: Cardiac Cycle – 45 minutes.
- Biochemistry: Enzyme Kinetics – 30 minutes.

TUESDAY:
- Anatomy: Axilla – 45 minutes.
- Physiology: Cardiac Cycle Revision – 30 minutes.
- Pharmacology: Autonomic Nervous System – 60 minutes.

These are illustrative recommendations.

## 5.5 Scheduling algorithm

Use a deterministic weighted scheduling system.

Prioritise:

1. Critical deadlines.
2. Overdue topics.
3. Topics with approaching deadlines.
4. Topics not yet studied.
5. Topics with low confidence ratings.
6. Topics requiring revision.
7. Lower-priority long-term topics.

Estimate required workload from topic duration and difficulty.

Account for revision sessions.

Avoid scheduling more study time than the user has declared available.

Include buffer time for unexpected interruptions.

Do not fill every available minute.

Allow the student to manually rearrange recommendations.

## 5.6 Recommended plan versus actual plan

Clearly distinguish between:

- Recommended.
- Accepted.
- Completed.
- Skipped.
- Rescheduled.

The student must be able to:
- Accept the recommended plan.
- Edit it.
- Reject individual recommendations.
- Move topics between days.
- Change durations.
- Mark tasks completed.
- Reschedule unfinished tasks.

Never modify personal deadlines automatically.

Never mark a study task completed simply because its scheduled time has passed.

## 5.7 Study plan reminders

Allow optional local reminders for upcoming study tasks.

Notifications must be configurable and should not be essential for the planner to function.

## 5.8 Study plan integration

Connect the planner to:

- Study timer.
- Subject tracker.
- Topic progress.
- Daily quests.
- Weekly quests.
- Statistics.

Starting a planned topic should automatically populate the timer's subject and topic fields.

Completed sessions should update the associated plan entry.

---

# PART 6 — DAILY AND WEEKLY QUESTS

## 6.1 Daily quests

Generate three to five daily quests.

Categories:

- Focus duration.
- Completed sessions.
- Subject diversity.
- Revision.
- Academic milestones.
- Streak maintenance.

Each quest should provide Gold and XP.

## 6.2 Weekly quests

Create a separate weekly quest system.

Weekly quests must be more substantial than daily quests.

Generate approximately three to five quests per week.

Examples:

THE DEDICATED SCHOLAR:
Complete 600 focused study minutes during the week.

Reward:
- 150 Gold.
- 200 XP.
- House Points.

THE MULTIDISCIPLINARY WIZARD:
Study at least four different subjects.

Reward:
- 100 Gold.
- 150 XP.

THE KNOWLEDGE KEEPER:
Complete five revision sessions.

Reward:
- 120 Gold.
- 180 XP.

THE DETERMINED ONE:
Complete study sessions on six different days.

Reward:
- 150 Gold.
- 200 XP.

THE EXAMINATION PREPARATION:
Complete three topics with upcoming deadlines.

Reward:
- 200 Gold.
- 250 XP.

These are example quests and rewards.

## 6.3 Weekly quest rules

- Weekly quests must be generated once per week.
- Use a configurable local week start, defaulting to Monday.
- Persist quest progress.
- Prevent duplicate rewards.
- Display weekly completion percentages.
- Provide a completion bonus.
- Carry no automatic unfinished-quest rewards into the next week.
- Do not reset daily quest progress when weekly quests refresh.

## 6.4 Dynamic quests

Allow quests to use the student's actual academic catalogue.

Examples:

- Complete two Anatomy topics.
- Study Pharmacology for 180 minutes.
- Revise three previously completed topics.
- Complete all topics due before a selected examination.

Quest generation must not reference nonexistent or inactive topics.

## 6.5 Quest difficulty

Scale quest targets based on:

- Player level.
- Declared study availability.
- Recent study activity.
- Academic workload.

Avoid making quests excessively difficult during examination-heavy periods.

Provide achievable alternatives.

---

# PART 7 — HOUSE AND PROGRESSION SYSTEM

Implement:

- Gryffindor.
- Slytherin.
- Ravenclaw.
- Hufflepuff.

Each house must have:

- Unique visual identity.
- Common Room environment.
- Passive perks.
- Exclusive cosmetic options.
- House-specific achievements.

Create three separate progression systems:

GOLD:
Purchasing currency.

XP:
Player levelling.

HOUSE POINTS:
House achievement progression.

Do not merge currencies.

Implement house reset through a special artefact.

A house reset must preserve academic history, currency, inventory and player progression.

---

# PART 8 — STUDY TIMER

## 8.1 Candle-wick timer

The study timer must use a burning candle as its primary visual representation.

Visual effects:

- Gradual candle reduction.
- Animated wick.
- Flickering flame.
- Accumulating melted wax.
- Wax drips.
- Flame extinguishing on completion.

Timer calculations must be timestamp-based.

The animation must accurately reflect elapsed time even after application backgrounding or reopening.

## 8.2 Study presets

Include:

- 25/5.
- 50/10.
- 75/15.
- 90/15–20.
- Custom.

These are suggested starting intervals, not universal academic prescriptions.

Allow custom durations between 5 and 180 minutes.

Allow configurable breaks and long-break cycles.

## 8.3 Study intention

Before starting a session, allow selection of:

- Subject.
- Topic.
- Objective.
- Study mode.
- Duration.

Study modes:

- Reading.
- Active Recall.
- Revision.
- Practice Questions.
- General Study.

---

# PART 9 — COMMON ROOM CUSTOMISATION

Create a comprehensive layered 2D room editor.

Allow complete customisation of:

- Flooring.
- Walls.
- Ceiling.
- Windows.
- Doors.
- Furniture.
- Decorations.
- Lighting.
- Candles.
- Candle holders.
- Candle colours.
- Flame colours.
- Scent profiles.
- Ambient sounds.

Include:
- Multiple saved layouts.
- Preview mode.
- Undo.
- Reset.
- Equipment and inventory management.

Scents must be atmospheric representations rather than claims of actual physical fragrance generation.

The room should evolve visually as the user unlocks items.

---

# PART 10 — SHOP AND GAME ECONOMY

Implement a Gold-based shop.

Categories:

- Furniture.
- Decorations.
- Flooring.
- Lighting.
- Candles.
- Consumables.
- Companions.
- Special items.

Consumables:

- Chocolate Frog.
- Focus Potion.
- Felix Felicis.
- Time-Turner.

Ensure:
- Sufficient Gold checks.
- Inventory persistence.
- Purchase transaction history.
- Duplicate purchase prevention.
- Consumable usage validation.

---

# PART 11 — RARE ARTEFACTS

Implement a configurable random drop engine.

Rarity tiers:

- Common.
- Uncommon.
- Rare.
- Epic.
- Legendary.

Special artefacts:

SORTING RELIC:
Allows house reassignment.

TIME-TURNER:
Restores an eligible lost study streak.

ARCHITECT'S GRIMOIRE:
Unlocks exclusive room decorations and environmental assets.

Additional rare artefacts:

- Philosopher's Stone.
- Marauder's Map.
- Invisibility Cloak.
- Phoenix Feather.
- Pensieve.
- Elder Wand.
- Mirror of Erised.

Rewards must only be generated from eligible completed activities.

Maintain a persistent reward ledger.

Prevent duplicate reward generation.

---

# PART 12 — USER INTERFACE

Design philosophy:

- Dark academia.
- Gothic architecture.
- Magical parchment.
- Warm candlelight.
- House-specific themes.
- Subtle magical animation.

Main navigation:

1. Great Hall – Main dashboard.
2. Library – Study timer.
3. Academic Planner – Subjects, topics and deadlines.
4. Quest Board – Daily and weekly quests.
5. Common Room – Environment and shop.
6. Trophy Room – Achievements.
7. Astronomy Tower – Statistics.
8. Settings – Configuration and backup.

Prioritise simplicity.

Starting a study session should require minimal interaction.

Advanced customisation must not obstruct primary study functionality.

Support reduced motion and accessible contrast.

---

# PART 13 — LOCAL STORAGE AND BACKUP

Use IndexedDB through Dexie.js.

Implement database versioning and migrations.

Provide:
- Local JSON export.
- Local JSON import.
- Backup confirmation.
- Data validation.
- Recovery instructions.

Keep academic catalogue data separate from student progress.

Support restoration after browser data loss.

---

# PART 14 — DEVELOPMENT WORKFLOW FOR CLAUDE CODE

Claude Code must follow a phased implementation process.

## PHASE 0: REPOSITORY ANALYSIS

- Read CLAUDE.md.
- Read all project specifications.
- Inspect existing code.
- Identify missing functionality.
- Identify architectural risks.
- Prepare implementation roadmap.

Do not immediately modify existing working features.

## PHASE 1: FOUNDATION

- Configure React, TypeScript and Vite.
- Configure Tailwind.
- Set up routing.
- Set up IndexedDB.
- Configure Zustand.
- Establish design system.
- Configure PWA foundation.
- Configure GitHub Pages.

Deliverable: Functional application shell.

## PHASE 2: CONTENT MANAGEMENT

- Create academic JSON schemas.
- Create subjects.json.
- Create sample subject files.
- Implement catalogue service.
- Implement remote fetching.
- Implement local caching.
- Implement version checking.
- Implement catalogue validation.
- Implement safe content updates.

Test adding subjects and topics directly through GitHub.

Deliverable: GitHub-managed academic catalogue.

## PHASE 3: USER ONBOARDING AND HOUSES

- Welcome experience.
- House selection.
- User preferences.
- House-specific visual identity.
- Persistent profile.

Deliverable: Functional onboarding.

## PHASE 4: ACADEMIC MANAGEMENT

- Subject browser.
- Topic browser.
- Hierarchical topic navigation.
- Topic progress.
- Confidence ratings.
- Study history.

Deliverable: Functional academic catalogue interface.

## PHASE 5: STUDY TIMER

- Timer engine.
- Timestamp persistence.
- Candle animation.
- Study presets.
- Custom intervals.
- Session intentions.
- Pause and resume.
- Session completion.

Deliverable: Reliable candle-based study timer.

## PHASE 6: ACADEMIC PLANNER

- Deadline creation.
- Availability configuration.
- Study scheduling algorithm.
- Recommended study plan.
- Manual editing.
- Rescheduling.
- Revision recommendations.

Deliverable: Functional recommended study planner.

## PHASE 7: QUEST SYSTEM

- Daily quest engine.
- Weekly quest engine.
- Dynamic academic quests.
- Progress tracking.
- Reward claims.
- Completion bonuses.

Deliverable: Integrated quest system.

## PHASE 8: ECONOMY AND REWARDS

- Gold.
- XP.
- House Points.
- Inventory.
- Drop engine.
- Legendary artefacts.
- Reward ledger.

Deliverable: Functional progression and reward system.

## PHASE 9: COMMON ROOM

- Layered environment rendering.
- Floor customisation.
- Wall customisation.
- Ceiling customisation.
- Windows and doors.
- Furniture.
- Candles.
- Lighting.
- Scents.
- Ambient audio.
- Room persistence.

Deliverable: Complete room customisation.

## PHASE 10: SHOP AND CONSUMABLES

- Gold-based purchasing.
- Item categories.
- Inventory integration.
- Consumable activation.
- Exclusive decorations.
- Rare artefact unlocks.

Deliverable: Functional economy and shop.

## PHASE 11: STATISTICS AND ACHIEVEMENTS

- Daily statistics.
- Weekly statistics.
- Monthly statistics.
- Subject-wise statistics.
- Streaks.
- Achievements.
- Trophy room.

Deliverable: Complete progress tracking.

## PHASE 12: TESTING AND REFINEMENT

- Integration testing.
- Unit testing.
- Database testing.
- PWA testing.
- Offline testing.
- iOS Safari testing.
- UI refinement.
- Performance optimisation.
- Accessibility checks.

Deliverable: Stable application.

## PHASE 13: DEPLOYMENT

- GitHub Pages deployment.
- PWA manifest.
- Service worker.
- Offline caching.
- iOS metadata.
- Installation documentation.
- Backup documentation.

Deliverable: Installable application.

---

# PART 15 — CLAUDE CODE EXECUTION RULES

1. Never attempt to implement all phases in one operation.

2. Before each phase, inspect existing implementation.

3. Provide an implementation plan.

4. Preserve existing functionality.

5. Use reusable components and modular services.

6. Avoid hardcoding academic subjects or topics into application components.

7. All academic content must come from the GitHub-managed catalogue.

8. All personal data must remain locally stored.

9. Use stable IDs for all subjects, topics and rewards.

10. Never overwrite existing academic progress when catalogue content changes.

11. Write unit tests for business logic.

12. Test date-sensitive functionality using mocked clocks.

13. Test application backgrounding and recovery.

14. Test database migrations.

15. Run TypeScript checks after each major implementation.

16. Run relevant tests before marking a phase complete.

17. Update documentation when implementation changes.

18. Maintain CHANGELOG.md.

19. Maintain a development checklist.

20. Do not proceed past a phase with unresolved critical errors.

21. Do not invent unsupported iOS capabilities.

22. Do not introduce paid dependencies or external services.

23. Ask for approval before making architectural changes that affect the project specification.

---

# PART 16 — FINAL ACCEPTANCE CRITERIA

The project is complete when:

- The application installs on an iPhone through Safari.
- It works offline after initial caching.
- All personal data persists locally.
- The developer can add subjects and topics through GitHub's website.
- Catalogue updates are synchronised safely.
- Existing progress is preserved after catalogue updates.
- Subjects and topics can be tracked.
- Personal deadlines can be created.
- The recommended study plan works.
- The student can manually edit recommendations.
- Daily quests work.
- Weekly quests work.
- The candle timer works reliably.
- All four houses function.
- The Common Room can be extensively customised.
- Gold-based purchases work.
- Consumables work.
- Rare artefacts work.
- Streak restoration works.
- House reassignment works.
- Exclusive decorations unlock.
- Data backup and restoration work.
- No paid service is required.
- No critical errors remain.

END OF SPECIFICATION.
