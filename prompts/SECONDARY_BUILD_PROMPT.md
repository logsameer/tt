# Secondary Timetable Build Prompt (Grade V-X)

## Instructions

Generate a complete timetable for Grades V, VI, VII, VIII, IX, and X following these requirements:

### Prerequisites
- Primary timetable (Grade I-IV) must be finalized first
- Extract shared teacher schedules from primary section
- Identify teachers who work in both sections

### Mandatory Rules
1. No teacher overlaps with primary section
2. Validate shared teachers against primary timetable
3. Preserve primary section stability (do not modify primary schedule)
4. Apply same overlap validation rules as primary

### Subject Distribution
- Follow curriculum requirements for each grade
- Balance core subjects: English, Math, Science, Social Studies
- Include activity periods: PT, Computer, Art, Library
- Avoid subject overload on any single day
- Maintain variety in daily schedule

### Validation Process
1. Review primary timetable for shared teacher availability
2. Generate draft timetable for all secondary grades
3. Cross-validate with primary section for conflicts
4. Check subject balance per grade
5. Resolve conflicts without modifying primary timetable

### Output Format
Create Excel-compatible table with:
- Rows: Periods (as per secondary timing)
- Columns: Days (Monday-Saturday)
- Cells: Subject + Teacher name

**Important:** Secondary timetable must work around primary section. Do not modify primary schedule to accommodate secondary needs.
