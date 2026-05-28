# Primary Timetable Build Prompt (Grade I-IV)

## Instructions

Generate a complete timetable for Grades I, II, III, and IV following these requirements:

### Timing Structure
- Start: 8:00 AM
- Recess: 10:30 AM - 11:00 AM
- End: 2:00 PM
- Period duration: 30 minutes each

### Mandatory Rules
1. Class teacher takes first lecture of the day
2. No teacher overlaps - validate shared teachers across all four grades
3. Snehal: Only after 10:00 AM
4. Shweta: Only till 11:30 AM
5. Vinayak: Handles all PT and MPT (Monday)
6. Karate: Friday only, staggered timing, class teacher present
7. Teacher free period before and after recess
8. No free/unattended classes

### Subject Balance
- Max 2 English per day
- Max 2 Math per day
- Mix activity periods: PT, GK, Library, Reading, Art, Computer
- Avoid same subject repetition in one day
- Spread subjects across the week

### Validation Process
1. Generate timetable for all four grades simultaneously
2. Compare schedules to identify shared teacher conflicts
3. Validate against overlap rules
4. Check subject balance
5. Resolve conflicts before finalizing

### Output Format
Create Excel-compatible table with:
- Rows: Periods (1-8)
- Columns: Days (Monday-Saturday)
- Cells: Subject + Teacher name

**Important:** Build all four grades together, not separately. Validate overlaps before finalizing.
