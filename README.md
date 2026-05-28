# Timetable Management System

Source of truth for school timetable project.

**Purpose:**
- Maintain Excel timetable consistency
- Reduce token usage during generation
- Preserve validation rules
- Track teacher constraints and overlaps

**Structure:**
- `rules/` - Master rules and school policies
- `teachers/` - Teacher profiles and constraints
- `validation/` - Overlap and balance rules
- `prompts/` - Build instructions for timetable generation
- `timetable/` - Generated timetables

**Workflow:**
1. Review rules and teacher constraints
2. Generate timetable using build prompts
3. Validate against overlap and balance rules
4. Export to Excel format
