# Pilates App — User Stories
Derived from client/teacher feedback session. Ten stories, one capability each.

---

# User Story 1: Adaptive Session Structure Builder (ABC Format)

## User Story
**As a** Pilates instructor
**I want to** build a session using a flexible structure (assessment apparatus → diagnostic apparatus → targeted exercises), or a single/combined-apparatus format for more advanced clients
**So that** I can adapt the classical ABC teaching method to each client's level without manually reconstructing the session plan every time

## Business Context
**Problem**
Instructors currently plan each 55-minute session from memory, deciding on the fly whether to use the beginner ABC format (Reformer assessment → Mat diagnostic → 2 targeted exercises) or a different structure for intermediate/advanced clients, with no tool to record or reuse that structure.

**Solution**
Give instructors a session template picker: a guided "ABC" flow for beginner/beginner-intermediate clients, and a free-form flow (single apparatus, or a mix of non-Mat/Reformer apparatus) for intermediate/advanced clients, that captures the level and exercises chosen at each stage.

---

## Acceptance Criteria

### Template Selection
- [ ] **Choosing the ABC format**
**Given** an instructor is starting a new session for a client
**When** they select "ABC Format"
**Then** they are guided through three stages: A (Reformer assessment), B (Mat diagnostic), C (2 targeted exercises on 2 apparatus)
**And** each stage lets them record a level (Beginner, Intermediate 1, Intermediate 2, Advanced) and log exercises used

### Free-Form Format
- [ ] **Choosing a free-form session**
**Given** an instructor is planning a session for an intermediate or advanced client
**When** they select "Free-Form Format"
**Then** they can build the session from any combination of apparatus without being required to start with Reformer or Mat
**And** the session must total to their configured class duration (default 55 minutes)

### Session Record
- [ ] **Saving a completed session**
**Given** an instructor has finished building a session using either format
**When** they save it
**Then** the session is stored against that client's history with the format type, level, apparatus, and exercises used

---

## Definition of Done
- [ ] Instructors can create sessions using either the ABC format or free-form format
- [ ] Level and exercise data is captured at each stage of the ABC format
- [ ] Saved sessions appear correctly in a client's session history
- [ ] Deployed and verified in staging

---

# User Story 2: Classical Exercise Reference Library

## User Story
**As a** Pilates instructor
**I want to** upload and browse the official classical exercise manuals and training notes I use in my practice
**So that** I have a reliable, searchable reference for exercise names, cues, and progressions while planning sessions

## Business Context
**Problem**
The instructor's classical exercise references (Real Pilates Teacher Training manuals and supplementary notes) exist only as separate PDFs outside the app, so they can't be searched or linked to session planning.

**Solution**
Allow the instructor to upload these PDF manuals and notes into the app as a reference library that can be searched and browsed, and later linked to exercises used in session plans.

---

## Acceptance Criteria

### Uploading Reference Material
- [ ] **Uploading a manual**
**Given** an instructor has a PDF manual or notes file
**When** they upload it to the Reference Library
**Then** the file is stored and listed with a title, source (e.g. "Real Pilates Teacher Training" or "Heather's Notes"), and upload date

### Browsing and Searching
- [ ] **Searching the library**
**Given** the instructor has uploaded one or more reference documents
**When** they search by exercise name or keyword
**Then** matching documents or sections are returned for viewing

### Linking to Sessions
- [ ] **Referencing an exercise during planning**
**Given** an instructor is building a session
**When** they select an exercise from the reference library
**Then** the exercise is added to the session plan with a link back to its source material

---

## Definition of Done
- [ ] Instructors can upload and organize PDF reference material
- [ ] Uploaded material is searchable by keyword
- [ ] Exercises can be pulled from the library directly into a session plan
- [ ] Deployed and verified in staging

---

# User Story 3: Condition & Movement-Pattern Reference Tool

## User Story
**As a** Pilates instructor
**I want to** select common and client-specific conditions or imbalances from a list, and see educational reference information about them
**So that** I can better understand a client's presentation and choose exercises accordingly, without treating the app as a diagnostic authority

## Business Context
**Problem**
Instructors currently track client imbalances (e.g. weak glute rotators, weak hamstrings, weak fascial slings) informally, and have no way to look up unfamiliar or rare conditions specific to a client without leaving the app.

**Solution**
Provide a searchable, editable dropdown of common conditions/imbalances, with the ability to add custom entries for unique client cases, and surface general educational reference information for each — clearly labeled as informational only, not a medical diagnosis.

---

## Acceptance Criteria

### Selecting Conditions
- [ ] **Choosing a common condition**
**Given** an instructor is updating a client's profile
**When** they open the conditions dropdown
**Then** they see a list of common conditions/imbalances (e.g. weak glute rotators, weak hamstrings, weak fascial slings) and can select one or more

- [ ] **Adding a custom condition**
**Given** a client has a rare or unique condition not in the standard list
**When** the instructor selects "Add custom condition" and enters a name
**Then** it is saved to that client's profile and available for future reuse in the dropdown

### Reference Information
- [ ] **Viewing reference information**
**Given** a condition is selected on a client's profile
**When** the instructor opens it for more detail
**Then** general educational information about the condition is displayed
**And** the information is clearly labeled as informational reference material, not a medical diagnosis, with a prompt to consult a qualified medical professional for diagnosis or treatment

---

## Definition of Done
- [ ] Instructors can select from a standard condition list or add custom entries
- [ ] Custom conditions persist and appear in future dropdown searches
- [ ] Reference information displays with a clear non-diagnostic disclaimer
- [ ] Deployed and verified in staging

---

# User Story 4: Rolling 3-Month Apparatus-Based Program Plan

## User Story
**As a** Pilates instructor
**I want to** build a continuous 3-month plan for a client that draws on the full range of apparatus, not just Reformer and Mat
**So that** I can progress a client's program deliberately over time instead of planning session-by-session

## Business Context
**Problem**
Long-term client programming currently isn't tracked; instructors plan one session at a time, which makes it hard to ensure balanced apparatus exposure and progression across months.

**Solution**
Let instructors create a rolling 3-month plan per client that schedules a mix of apparatus and goals over time, which individual sessions can then be built from.

---

## Acceptance Criteria

### Creating a Plan
- [ ] **Starting a 3-month plan**
**Given** an instructor is viewing a client's profile
**When** they create a new 3-month plan
**Then** they can outline a sequence of apparatus and focus areas across the plan's weeks

### Drawing from the Full Apparatus List
- [ ] **Including varied apparatus**
**Given** an instructor is building the plan
**When** they add apparatus to a given week
**Then** they can choose from the full apparatus list (not limited to Reformer and Mat)

### Rolling Forward
- [ ] **Extending the plan**
**Given** a 3-month plan is nearing its end date
**When** the instructor opens the plan
**Then** they are prompted to extend or create the next 3-month plan, carrying forward relevant notes from the previous one

### Linking Sessions to the Plan
- [ ] **Building a session from the plan**
**Given** a client has an active 3-month plan
**When** the instructor starts a new session for that client
**Then** the plan's apparatus/focus for that week is suggested as a starting point

---

## Definition of Done
- [ ] Instructors can create and view a 3-month plan per client
- [ ] Plans support the full apparatus list, not just Reformer/Mat
- [ ] Plans can be rolled forward into a new 3-month cycle
- [ ] Session creation can pull suggestions from the active plan
- [ ] Deployed and verified in staging

---

# User Story 5: Optional Mobility Warm-Up Toggle

## User Story
**As a** Pilates instructor
**I want to** optionally add a non-Pilates mobility warm-up to a session
**So that** I can prepare a client's body for apparatus work without it being a required part of every session

## Business Context
**Problem**
Instructors sometimes use general mobility work as a warm-up before apparatus exercises, but the app currently has no way to log this since it isn't classical Pilates.

**Solution**
Add an optional toggle when building a session that lets the instructor include a mobility warm-up segment, separate from the apparatus-based portion of the session.

---

## Acceptance Criteria

### Enabling the Toggle
- [ ] **Adding a mobility warm-up**
**Given** an instructor is building a session
**When** they enable the "Mobility Warm-Up" toggle
**Then** a warm-up segment is added to the session where they can log mobility exercises and duration

### Leaving it Off
- [ ] **Session without a warm-up**
**Given** an instructor does not enable the toggle
**When** they save the session
**Then** the session consists only of apparatus-based work, as today

---

## Definition of Done
- [ ] Instructors can optionally add a mobility warm-up segment to any session
- [ ] Sessions without the toggle enabled behave exactly as before
- [ ] Warm-up data is saved and visible in session history
- [ ] Deployed and verified in staging

---

# User Story 6: Full Apparatus List Support

## User Story
**As a** Pilates instructor
**I want to** choose from the complete range of classical Pilates apparatus when building sessions and plans
**So that** I'm not limited to Reformer and Mat when the client's program calls for other equipment

## Business Context
**Problem**
The app's apparatus options don't yet cover the full range of equipment used in classical Pilates training, limiting how sessions and plans can be built.

**Solution**
Expand the apparatus list to include all equipment currently used in practice, and structure it so new apparatus can be added later without a rebuild.

---

## Acceptance Criteria

### Apparatus Coverage
- [ ] **Full list available**
**Given** an instructor is selecting apparatus anywhere in the app (session building, plans, condition-linked suggestions)
**When** they open the apparatus selector
**Then** the following are available: Reformer, Mat, High Chair, Wunda Chair, Pedi Pull, Foot Corrector, Cadillac, Tower Mat, Spine Corrector, Small Barrel, Ladder Barrel, Wall/Ladder Wall, Dumbbells, Guillotine, Baby Arm Chair, Magic Circle

### Extensibility
- [ ] **Adding new apparatus later**
**Given** the instructor needs to add a new apparatus type not currently listed
**When** they add it via apparatus management settings
**Then** it becomes available everywhere apparatus is selected, without requiring an app update

---

## Definition of Done
- [ ] All listed apparatus types are selectable throughout the app
- [ ] New apparatus can be added by the instructor without a code change
- [ ] Deployed and verified in staging

---

# User Story 7: New Client Assessment Form

## User Story
**As a** Pilates instructor
**I want to** complete a structured intake form for a client's first session
**So that** I have a consistent record of their goals, lifestyle, experience, and contraindications before I start programming for them

## Business Context
**Problem**
First-session intake is currently done informally with no standard record, making it hard to reference later or hand off to another instructor.

**Solution**
Add a structured assessment form completed at intake that captures goals, lifestyle, Pilates experience, and contraindications, and is saved permanently to the client's profile.

---

## Acceptance Criteria

### Completing the Form
- [ ] **First-time client intake**
**Given** an instructor is creating a profile for a new client
**When** they open the Assessment Form
**Then** they can record client goals, lifestyle information, Pilates experience level, and contraindications
**And** the form can be saved as a draft and completed across multiple sittings

### Viewing Past Assessments
- [ ] **Reviewing intake later**
**Given** a client has a completed assessment form
**When** the instructor opens the client's profile
**Then** the assessment form is accessible and viewable at any time
**And** can be updated if the client's circumstances change

---

## Definition of Done
- [ ] Instructors can create and save an assessment form for new clients
- [ ] Assessment data is stored on the client's profile and viewable later
- [ ] Form fields match the categories confirmed with the instructor (goals, lifestyle, experience, contraindications)
- [ ] Deployed and verified in staging

---

# User Story 8: Client At-a-Glance Summary & Substitute Handoff

## User Story
**As a** Pilates instructor
**I want to** view an at-a-glance summary of a client's current focus and recent session history, and share it with a substitute instructor
**So that** a client can have a consistent experience with a different teacher when their regular instructor is away

## Business Context
**Problem**
When an instructor goes on leave, there's no quick way to brief a substitute teacher on what a client is working on and what recent sessions looked like.

**Solution**
Provide a summary view per client showing current goals, recent sessions, and active conditions/plan, which can be shared or exported for a substitute instructor.

---

## Acceptance Criteria

### Viewing the Summary
- [ ] **At-a-glance client view**
**Given** an instructor opens a client's profile
**When** they view the summary tab
**Then** they see the client's current goals, active conditions, most recent sessions, and current 3-month plan stage at a glance

### Sharing with a Substitute
- [ ] **Handing off to another instructor**
**Given** the regular instructor needs a substitute to cover a session
**When** they generate a handoff summary for that client
**Then** a shareable summary (in-app or exportable) is produced containing the client's goals, contraindications, recent sessions, and current plan focus

---

## Definition of Done
- [ ] Instructors can view a summarized snapshot of any client
- [ ] A shareable/exportable handoff summary can be generated for a substitute instructor
- [ ] Summary reflects up-to-date session and plan data
- [ ] Deployed and verified in staging

---

# User Story 9: Theme-Based Group & Barre Class Builder

## User Story
**As a** Pilates instructor
**I want to** build a group or barre class plan based on a theme or goal (e.g. full body connection, stretch and strength, lateral focus)
**So that** I can quickly assemble a class for multiple participants instead of designing it from scratch each time

## Business Context
**Problem**
Group and barre classes are currently planned manually with no theme-based starting point, making class prep slower and less consistent than individual session planning.

**Solution**
Add a separate class-building interface where an instructor selects a theme or goal and receives a suggested class structure and exercise set to adapt.

---

## Acceptance Criteria

### Selecting a Theme
- [ ] **Starting a themed class**
**Given** an instructor is creating a new group or barre class
**When** they select a theme (e.g. Full Body Connection, Stretch and Strength, Lateral Focus)
**Then** a suggested class structure and exercise sequence is generated for that theme

### Customizing the Suggested Class
- [ ] **Adjusting the generated class**
**Given** a themed class has been generated
**When** the instructor edits, reorders, or swaps exercises
**Then** the changes are saved as that class's final plan

### Saving for Reuse
- [ ] **Reusing a class plan**
**Given** an instructor has finalized a themed class
**When** they save it
**Then** it's stored in a class library and can be reused or duplicated for future sessions

---

## Definition of Done
- [ ] Instructors can generate a class plan from a selected theme
- [ ] Generated plans are editable before finalizing
- [ ] Finalized class plans are saved and reusable from a class library
- [ ] Deployed and verified in staging

---

# User Story 10: Goal-Based Session Framing with Movement-Pattern Insights (4 S's)

## User Story
**As a** Pilates instructor
**I want to** tag a session or plan with one or more of the four classical goals (Strengthen, Stretch, Stamina, Stability), and see educational movement-pattern insights based on a client's reported symptoms
**So that** I can form an evidence-informed approach to programming, without the app making a medical diagnosis

## Business Context
**Problem**
Instructors currently reason informally from client-reported pain and movement clues (e.g. tight hip, radiating pain, can't deadlift) toward a working hypothesis about what to address — a process the app doesn't support today.

**Solution**
Let instructors tag sessions/plans with the relevant "4 S" goal(s), and log symptom/movement observations that surface general educational information on related movement patterns and apparatus commonly used for them — clearly framed as informational and not a diagnosis, always recommending professional medical evaluation for anything beyond typical training soreness.

---

## Acceptance Criteria

### Tagging Goals
- [ ] **Setting session goals**
**Given** an instructor is building a session or plan
**When** they tag it with one or more goals (Strengthen, Stretch, Stamina, Stability)
**Then** the goal tags are saved with that session/plan and visible in the client's history

### Logging Symptoms & Observations
- [ ] **Recording client-reported symptoms**
**Given** a client reports pain, tightness, or a functional limitation (e.g. "tight left hip, radiating pain, can't deadlift")
**When** the instructor logs these as structured observations
**Then** the observations are saved to the client's profile and session record

### Educational Insight Surface
- [ ] **Viewing related movement-pattern information**
**Given** an instructor has logged symptom/movement observations for a client
**When** they request related information
**Then** the app surfaces general educational information on movement patterns and apparatus commonly associated with those observations
**And** the output is clearly labeled as general reference information, not a diagnosis
**And** includes a prompt to seek evaluation from a qualified medical professional for any persistent, radiating, or worsening symptoms

---

## Definition of Done
- [ ] Sessions and plans can be tagged with one or more of the 4 S goals
- [ ] Symptom/movement observations can be logged per client per session
- [ ] Related educational information is surfaced with a clear non-diagnostic disclaimer
- [ ] Deployed and verified in staging
