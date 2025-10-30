---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

layout: home
title-heading: false
title: A Markdown format for Project Management

---

### Version 1.0

## 1. Overview

The Project Markdown (ProjMD) is a human-readable, text-based format for representing project management data. It uses markdown syntax extended with structured data blocks to capture all essential project information including tasks, resources, schedules, dependencies, and more.

## 2. File Structure

An ProjMD file consists of the following sections in order:

1. **Header** (required) - Project metadata
2. **Configuration** (optional) - Project settings and calendar
3. **Capabilities** (optional) - Available skills and services
4. **Resources** (optional) - Team members and material resources
5. **Tasks** (required) - Work breakdown structure with hierarchical tasks
6. **Milestones** (optional) - Key project milestones
7. **Dependencies** (optional) - Task relationships
8. **Risks** (optional) - Risk register
9. **Issues** (optional) - Issue tracking
10. **Notes** (optional) - Additional project documentation

## 3. Syntax Specification

### 3.1 Header Section

The header must be a YAML front matter block at the beginning of the file:

```yaml
---
project:
  name: string (required)
  id: string (optional)
  version: string (optional)
  description: string (optional)
  start_date: YYYY-MM-DD (required)
  end_date: YYYY-MM-DD (optional)
  status: enum [planning, active, on_hold, completed, cancelled] (required)
  priority: enum [low, medium, high, critical] (optional)
  owner: string (required)
  created: YYYY-MM-DD (optional)
  modified: YYYY-MM-DD (optional)
  tags: [string] (optional)
---
```

### 3.2 Configuration Section

```yaml
## Configuration

hours_per_day: 8  # Explicit hours per working day (required for duration calculations)

default_calendar: project_calendar  # Reference to default calendar (optional, defaults to project_calendar)

calendars:  # Multiple calendar definitions (optional)
  - id: project_calendar
    name: Project Calendar
    working_days: [mon, tue, wed, thu, fri]
    holidays:
      - date: YYYY-MM-DD
        name: string
    working_hours:
      start: HH:MM
      end: HH:MM
  - id: shift_calendar
    name: Shift Calendar
    working_days: [mon, tue, wed, thu, fri, sat]
    working_hours:
      start: HH:MM
      end: HH:MM

# Simplified calendar format (for backward compatibility)
calendar:
  working_days: [mon, tue, wed, thu, fri]  # Default working days
  holidays:
    - date: YYYY-MM-DD
      name: string
  working_hours:
    start: HH:MM
    end: HH:MM

currency: USD  # Three-letter currency code
time_unit: hours  # hours, days, weeks

resource_leveling:
  enabled: boolean (optional, default: false)
  method: automatic|manual (optional, default: manual)
  preserve_constraints: boolean (optional, default: true)
```

**Configuration Fields:**
- `hours_per_day` (required): Explicitly defines hours per working day for duration/effort calculations. Default is 8 hours.
- `default_calendar`: ID of calendar to use when resource/task doesn't specify calendar. Defaults to "project_calendar".
- `calendars`: Array of calendar definitions with IDs for multi-calendar support
- `resource_leveling`: Configuration for resource leveling algorithm



### 3.3 Capabilities Section

Capabilities define the skills, expertise, tools, and services available from resources. They enable matching resources to tasks and identifying capability gaps.

```yaml
## Capabilities

### Capability Definitions

- id: capability_id
  name: string (required)
  category: string (required)
  type: human|material|both (required)
  description: string (optional)
  proficiency_levels: [string] (for type: human or both)
  scaling: [string] (for type: material or both)
```

**Human Capabilities** - Skills and expertise possessed by team members:
- `type: human`
- `proficiency_levels` defines allowed proficiency levels (e.g., [basic, intermediate, advanced, expert])
- Used to match team members to tasks based on required expertise

**Material Capabilities** - Services and tools provided by material resources:
- `type: material`
- `scaling` defines capacity/tier levels (e.g., [basic, standard, premium] or [small, medium, large, enterprise])
- Used to ensure required infrastructure/services are available

**Dual Capabilities** - Can be both human and material:
- `type: both`
- Example: "Database Management" could be a DBA skill or a managed database service

### 3.4 Resources Section

```yaml
## Resources

### Team Resources
- id: resource_id
  name: string
  role: string
  email: string (optional)
  rate: number (optional)
  rate_type: hour|day|week|month (optional)
  availability: percentage (0-100)
  skills: [string] (optional)
  capabilities: (optional)  # Map of capability_id: proficiency_level
    capability_id_1: proficiency_level
    capability_id_2: proficiency_level
  calendar: calendar_id (optional)  # Reference to calendar definition
  cost_account_code: string (optional)  # Financial cost code (e.g., "1.2.3.4")
  can_be_leveled: boolean (optional, default: true)  # Can participate in resource leveling

### Material Resources
- id: material_id
  name: string
  type: material
  unit: string
  cost_per_unit: number
  quantity_available: number (optional)
  cost_account_code: string (optional)  # Financial cost code
  capabilities: [capability_id] (optional)  # List of provided capabilities
```

**Team Resources:**
- `calendar`: Optional reference to calendar ID (from calendars section). Uses default_calendar if not specified.
- `cost_account_code`: Optional financial code for cost rollup (format: organization-specific)
- `can_be_leveled`: Whether resource can be auto-leveled (resource leveling setting)

**Material Resources:**
- `cost_account_code`: Optional financial code for cost tracking
- `capabilities`: List of capability IDs this resource provides

### 3.5 Tasks Section

Tasks use markdown heading levels to indicate hierarchy. Each task can have metadata in YAML format:

```markdown
## Tasks

### 1. Task Level 1
```yaml
id: task_001 (optional)
duration: 5d  # Number followed by h/d/w/m
start: YYYY-MM-DD (optional)
end: YYYY-MM-DD (optional)
progress: 0-100 (optional)
priority: low|medium|high|critical (optional)
assigned_to: [resource_id] (optional)
effort: number + unit (optional)
cost: number (optional)  # Actual/current cost
planned_cost: number (optional)  # Baseline/budgeted cost
baseline_start: YYYY-MM-DD (optional)  # Planned start date
baseline_end: YYYY-MM-DD (optional)  # Planned end date
baseline_duration: duration (optional)  # Planned duration
earned_value: number (optional)  # Budgeted cost of work performed
status: not_started|in_progress|completed|blocked (optional)
calendar: calendar_id (optional)  # Task-specific calendar (overrides resource calendar)
can_level: boolean (optional, default: true)  # Allow resource leveling on this task
leveling_delay: duration (optional)  # Delay imposed by resource leveling
required_capabilities: (optional)  # Map of capability_id: min_proficiency_level
  capability_id_1: proficiency_level
  capability_id_2: proficiency_level
required_material_capabilities: [capability_id] (optional)  # List of required material capabilities
```

**Cost Tracking Fields:**
- `cost`: Actual cost incurred (updates as task progresses)
- `planned_cost`: Baseline/budgeted cost for the task
- `baseline_start`: Original planned start date
- `baseline_end`: Original planned end date
- `baseline_duration`: Original planned duration
- `earned_value`: Budgeted cost of work performed (BCWP) for EV analysis

**Scheduling Fields:**
- `calendar`: Task-specific calendar ID (overrides resource calendars). Uses default_calendar if not specified.
- `can_level`: Whether this task participates in resource leveling
- `leveling_delay`: Delay applied by resource leveling algorithm

**required_capabilities:**
- Specifies human resource capabilities needed to complete the task
- Format: `capability_id: min_proficiency_level`
- Resources assigned to task must have >= proficiency level
- Example: `java-development: advanced` means assigned resources must have at least advanced Java skills

**required_material_capabilities:**
- Specifies material resources/services needed for the task
- Format: simple list of capability IDs
- Used to ensure infrastructure/services are allocated or available
- Example: `[cloud-computing, ssl-certificates]`

**Task level hierarchy:**

Subtasks can be added by specifying lower level markup headings:

```markdown
#### 1.1 Task Level 2
id: task_002
duration: 2d
assigned_to: [john_doe, jane_smith]

##### 1.1.1 Task Level 3
id: task_003
duration: 8h

###### 1.1.1.1 Task Level 4
id: task_004
duration: 4h
```

### 3.6 Milestones Section

```yaml
## Milestones

- name: string
  date: YYYY-MM-DD
  description: string (optional)
  status: pending|achieved|missed
  linked_tasks: [task_id] (optional)
```

### 3.7 Dependencies Section

```markdown
## Dependencies

task_id -> task_id  # Finish-to-Start (default)
task_id -FS-> task_id  # Finish-to-Start (explicit)
task_id -FF-> task_id  # Finish-to-Finish
task_id -SS-> task_id  # Start-to-Start
task_id -SF-> task_id  # Start-to-Finish
task_id -FS:5d-> task_id  # With lag time
task_id -FS:-2d-> task_id  # With lead time
```

### 3.8 Risks Section

```yaml
## Risks

- id: risk_001
  description: string
  probability: low|medium|high
  impact: low|medium|high
  category: technical|schedule|budget|resource|external
  status: identified|analyzing|mitigating|closed
  owner: resource_id
  mitigation: string (optional)
  contingency: string (optional)
```

### 3.9 Issues Section

```yaml
## Issues

- id: issue_001
  title: string
  description: string
  severity: low|medium|high|critical
  status: open|in_progress|resolved|closed
  assigned_to: resource_id
  created_date: YYYY-MM-DD
  due_date: YYYY-MM-DD (optional)
  resolution: string (optional)
```

### 3.10 Notes Section

```markdown
## Notes

### Section Title
Free-form markdown content...
```

## 4. Data Types and Formats

| Type | Format | Example |
|------|--------|---------|
| Date | YYYY-MM-DD | 2024-03-15 |
| Time | HH:MM | 09:30 |
| Duration | number + unit | 5d, 8h, 2w, 1m |
| Percentage | 0-100 | 75 |
| Currency | number | 1500.00 |
| ID | alphanumeric + underscore | task_001, res_john |

### Duration Units:
- h = hours
- d = days  
- w = weeks
- m = months

## 5. Validation Rules

1. Task IDs must be unique within the project
2. Resource IDs must be unique within the project
3. Capability IDs must be unique within the project
4. Dependencies must reference existing task IDs
5. Dates must be in ISO 8601 format (YYYY-MM-DD)
6. Progress values must be between 0 and 100
7. Availability values must be between 0 and 100
8. Duration must be positive numbers
9. Task hierarchy is determined by heading levels (###, ####, etc.)
10. required_capabilities must reference capability IDs defined in Capabilities section
11. required_material_capabilities must reference capability IDs with type: material or both
12. Proficiency levels in resources must match those defined in capability definitions
13. Resource capability proficiency must be >= required capability proficiency for task assignment to be valid

## 6. File Extension

ProjMD files should use the `.proj.md` extension to distinguish them from regular markdown files while maintaining markdown compatibility.

## 7. Parsing Guidelines

1. Preserve heading hierarchy for task structure
2. YAML blocks are optional for tasks but recommended
3. Empty lines between sections are ignored
4. Comments can be added using HTML comment syntax: `<!-- comment -->`
5. Unknown properties in YAML blocks should be preserved
6. Task numbering (1., 1.1, etc.) is optional and for human readability

## 8. Compatibility

ProjMD files are valid markdown files and can be:
- Viewed in any markdown viewer
- Edited in any text editor
- Version controlled with Git
- Converted to HTML for reporting
- Processed by standard markdown parsers

## 9. Capabilities System

### 9.1 Overview

The Capabilities system enables matching resources (human and material) to tasks based on required skills and services. It supports:

1. **Resource Matching**: Match team members to tasks based on their expertise
2. **Cost Estimation**: Calculate project costs using capability-based resource allocation
3. **Gap Analysis**: Identify missing capabilities before project execution
4. **Auto-Assignment**: Support for automated resource allocation based on capability matching

### 9.2 Capability Types

**Human Capabilities:**
- Represent skills and expertise possessed by team members
- Include proficiency levels (basic, intermediate, advanced, expert)
- Examples: Java Development, React Frontend, Project Management
- Team members provide these capabilities

**Material Capabilities:**
- Represent services, tools, and infrastructure provided by material resources
- Include scaling/tier levels (e.g., basic, standard, premium or small, medium, large, enterprise)
- Examples: Cloud Computing, SSL Certificates, APM Monitoring
- Material resources provide these capabilities

**Dual Capabilities:**
- Can be provided by both human and material resources
- Example: "Backhoe Loader" will include both the machinary and operator
- Type marked as `both`

### 9.3 Resource-to-Capability Mapping

**Team Resources:**
```yaml
capabilities:
  java-development: expert        # Capability ID: Proficiency Level
  spring-boot: advanced
  kubernetes: intermediate
```

**Material Resources:**
```yaml
capabilities:
  - cloud-computing              # Simple list of provided capability IDs
  - auto-scaling
  - database-hosting
```

### 9.4 Task-to-Capability Requirements

**Human Capability Requirements:**
```yaml
required_capabilities:
  java-development: advanced      # Minimum proficiency required
  spring-boot: intermediate
```

Meaning: This task requires team members with at least "advanced" Java skills and "intermediate" Spring Boot skills.

**Material Capability Requirements:**
```yaml
required_material_capabilities:
  - cloud-computing
  - ssl-certificates
```

Meaning: This task requires material resources providing cloud computing and SSL certificate services.

### 9.5 Capability Matching Logic

1. **Human Resource Matching:**
   - For each required_capability, find resources with that capability ID
   - Verify resource proficiency >= required proficiency level
   - Consider resource availability for task duration

2. **Material Resource Matching:**
   - For each required_material_capability, find material resources providing that capability
   - Verify quantity_available is sufficient
   - Consider material resource allocation timeline

3. **Gap Analysis:**
   - If no resource matches a required capability → capability gap exists
   - Action: Contract external resources, procure services, or train existing resources

### 9.6 Use Cases

**Quotation Preparation:**
1. Define required_capabilities for all tasks
2. Match to available resources and their rates
3. Identify gaps requiring external resources with higher rates
4. Calculate total project cost with capability-based resource allocation

**Project Execution Planning:**
1. At project start, use capability matching to auto-assign resources
2. Flag capability gaps requiring mitigation
3. Plan training or external hires for gaps
4. Verify material resource availability before execution

**Resource Planning & Allocation:**
1. Track team capabilities and availability
2. Identify over/under-utilized capabilities
3. Plan cross-training for critical capabilities
4. Manage material resource contracts/licenses

### 9.7 Capability Definition Best Practices

1. **Consistency:** Use consistent capability IDs across all projects
2. **Granularity:** Break down skills to meaningful levels (not too broad, not too specific)
3. **Categories:** Organize capabilities into logical categories (Backend, Frontend, DevOps, etc.)
4. **Descriptions:** Provide clear descriptions for each capability
5. **Proficiency Levels:** Define consistent proficiency scales across human capabilities
6. **Scaling:** Define meaningful scaling/tier options for material capabilities

## 10. Enhanced Project Tracking Features

### 10.1 Baseline & Planned Cost Tracking

ProjMD introduces comprehensive baseline and planned cost tracking to enable variance analysis and project performance monitoring.

**Cost Fields:**
```yaml
# At project level
project:
  baseline_budget: number  # Total budgeted project cost
  planned_cost: number     # Planned cost (updates as plan changes)

# At task level
tasks:
  planned_cost: number          # Budgeted cost for this task
  baseline_start: YYYY-MM-DD    # Original planned start
  baseline_end: YYYY-MM-DD      # Original planned end
  baseline_duration: duration   # Original planned duration
  cost: number                  # Actual/current cost (as work progresses)
```

**Use Cases:**
1. **Variance Analysis**: Compare actual cost vs. planned cost
2. **Earned Value Management**: Calculate BCWP (Budgeted Cost of Work Performed)
3. **Schedule Variance**: Compare actual schedule vs. baseline
4. **Forecasting**: Project final costs based on current progress

**Calculation Rules:**
- `Planned Cost = baseline value at project start`
- `Actual Cost = costs incurred to date + remaining estimated cost`
- `Cost Variance = Actual Cost - Planned Cost`
- `Schedule Variance = Earned Value - Actual Cost`

### 10.2 Earned Value Management

Earned Value (EV) is the budgeted cost of work performed, enabling performance analysis.

```yaml
tasks:
  earned_value: number  # BCWP for this task
```

**Earned Value Calculations:**
- **BCWS (Budgeted Cost of Work Scheduled)**: Planned cost × Planned % Complete
- **BCWP (Budgeted Cost of Work Performed)**: Planned cost × Actual % Complete
- **ACWP (Actual Cost of Work Performed)**: Actual cost incurred
- **Schedule Performance Index (SPI)**: BCWP / BCWS
- **Cost Performance Index (CPI)**: BCWP / ACWP
- **Estimate at Completion (EAC)**: (Baseline Budget) / CPI
- **Variance at Completion (VAC)**: Baseline Budget - EAC

**Project-Level EV:**
```yaml
project:
  baseline_budget: 100000
  # System calculates:
  # - total_bcws: sum of all task BCWS
  # - total_bcwp: sum of all task BCWP
  # - total_acwp: sum of all task ACWP
  # - schedule_variance: total_bcwp - total_bcws
  # - cost_variance: total_bcwp - total_acwp
```

### 10.3 Cost Account Codes (Optional)

For organizations using financial cost tracking, optional cost account codes enable cost rollup and financial reporting.

```yaml
resources:
  cost_account_code: "1.2.3.4"  # Hierarchical cost code

material_resources:
  cost_account_code: "1.2.4.1"

tasks:
  # Costs roll up to resource cost codes
```

**Cost Account Code Format:**
- Organization-specific hierarchical structure (e.g., "Department.Project.Phase.Activity")
- Used for cost rollup and financial reporting
- Optional (only for organizations requiring it)
- Can be specified at resource or task level

**Cost Rollup:**
- Task costs aggregate by assigned resource cost code
- Resource costs aggregate by cost code hierarchy
- Enables financial reporting by organizational unit

### 10.4 Multiple Calendars

ProjMD supports multiple project calendars for organizations with different shift patterns, regional offices, or specialized teams.

```yaml
configuration:
  hours_per_day: 8              # Standard working hours

  default_calendar: project_calendar

  calendars:
    - id: project_calendar
      name: Standard Project Calendar
      working_days: [mon, tue, wed, thu, fri]
      holidays:
        - date: 2024-12-25
          name: Christmas
      working_hours:
        start: 09:00
        end: 17:00

    - id: shift_calendar
      name: 24/7 Operations
      working_days: [mon, tue, wed, thu, fri, sat, sun]
      working_hours:
        start: 00:00
        end: 24:00

    - id: support_calendar
      name: Support Team Calendar
      working_days: [mon, tue, wed, thu, fri, sat]
      working_hours:
        start: 08:00
        end: 20:00
```

**Calendar Assignment:**
```yaml
resources:
  - id: john_d
    calendar: project_calendar    # Uses standard calendar

  - id: support_team
    calendar: support_calendar    # Uses 6-day calendar

tasks:
  - id: task_001
    calendar: shift_calendar      # Overrides resource calendar
```

**Calendar Precedence:**
1. Task-specific calendar (if specified)
2. Resource-specific calendar (if specified)
3. Default calendar (from configuration)
4. Project calendar (fallback)

**Date Calculations:**
- Task duration calculated using assigned calendar
- Resource availability calculated using assigned calendar
- Holidays excluded from working day counts
- Shift hours used for effort-to-duration conversions

### 10.5 Explicit Hours Per Day

ProjMD requires explicit `hours_per_day` definition to eliminate ambiguity in duration/effort calculations.

```yaml
configuration:
  hours_per_day: 8  # Standard 8-hour working day (required)
```

**Impact on Calculations:**
```
Duration (days) = Effort (hours) / hours_per_day
Example: 40 hours / 8 hours_per_day = 5 days
```

**Why Required:**
- Different organizations use 6, 8, 9, 10-hour days
- Affects all duration calculations
- Impacts cost calculations (hourly rates)
- Must be explicit for tool conversions

**Default:** 8 hours (if not specified in v1.2+)

### 10.6 Resource Leveling

Resource leveling prevents resource overallocation by delaying tasks to smooth resource usage.

```yaml
configuration:
  resource_leveling:
    enabled: false                    # Enable/disable leveling
    method: automatic|manual          # automatic or manual
    preserve_constraints: true        # Keep hard constraints
    max_iterations: 1000              # For automatic leveling

resources:
  - id: john_d
    can_be_leveled: true              # Can be leveled (default)

tasks:
  - id: task_001
    can_level: true                   # Participates in leveling
    leveling_delay: 2d                # Delay from leveling algorithm
```

**Resource Leveling Algorithm:**
1. Identify over-allocated resources (usage > availability)
2. Delay tasks (respecting dependencies and constraints)
3. Reduce resource over-allocation
4. Preserve task relationships and hard constraints

**Leveling Settings:**
- `enabled`: Activate/deactivate leveling
- `method`:
  - `automatic`: Algorithm applies leveling (read-only delay output)
  - `manual`: User specifies delays explicitly
- `preserve_constraints`: If true, hard constraints (must start on X) preserved
- `max_iterations`: Max iterations for automatic leveling

**Output:**
```yaml
tasks:
  - id: task_001
    leveling_delay: 3d                # Delay applied by leveling
```

**Considerations:**
- Leveling may extend project end date
- Respects critical path constraints
- May impact resource utilization
- Can be disabled per task/resource

---

## 11. Extensions

Custom properties can be added to any YAML block. Parsers should preserve unknown properties for round-trip compatibility.

## 12. Change Log

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2024-10-30 | Initial specification |
