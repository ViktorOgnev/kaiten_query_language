# Kaiten Query Language (KQL) Specification v2.0 - JQL Style

**Version:** 2.0 (JQL Style)
**Date:** 2025-12-16
**Status:** Draft
**Style:** Infix operators with parentheses (JQL-like)

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Design Philosophy](#design-philosophy)
3. [Formal Grammar (EBNF)](#formal-grammar-ebnf)
4. [Field Reference](#field-reference)
5. [Operator Reference](#operator-reference)
6. [Logical Operators and Precedence](#logical-operators-and-precedence)
7. [Custom Field Types](#custom-field-types)
8. [Syntax Examples](#syntax-examples)
9. [Date and Time Specification](#date-and-time-specification)
10. [Reserved Keywords](#reserved-keywords)
11. [Language Features](#language-features)
12. [Validation Rules](#validation-rules)
13. [Comparison: JQL Style vs Block Style](#comparison-jql-style-vs-block-style)
14. [Extension Points](#extension-points)
15. [Implementation Notes](#implementation-notes)

---

## Executive Summary

This is an alternative syntax specification for Kaiten Query Language (KQL) that uses **infix operators** and **parentheses for grouping**, similar to Jira Query Language (JQL) and SQL WHERE clauses.

### Key Features

- **Infix logical operators:** `AND`, `OR`, `NOT` between conditions
- **Parentheses for grouping:** `(A OR B) AND C` instead of nested blocks
- **Compact syntax:** More concise for simple queries
- **SQL-like familiar:** Easier for users familiar with SQL or JQL
- **Operator precedence:** `NOT` > `AND` > `OR` (standard precedence)

### Comparison with Block Style (v1.0)

**Block Style (v1.0):**
```kql
group AND {
  card_type = "Bug",
  responsible = "john@company.com"
}
```

**JQL Style (v2.0 - This Document):**
```kql
card_type = "Bug" AND responsible = "john@company.com"
```

### Design Goals

1. **Compactness:** Shorter syntax for simple queries
2. **Familiarity:** Similar to SQL, JQL, and other query languages
3. **Flexibility:** Easy to add/remove conditions
4. **Completeness:** Support all 30+ filter types from Kaiten

---

## Design Philosophy

### 1. Infix Notation

Logical operators appear **between** operands:

```kql
# Infix style (this document)
A AND B AND C

# vs Block style
group AND { A, B, C }
```

### 2. Parentheses for Grouping

Use parentheses to control evaluation order:

```kql
# Explicit grouping
(A OR B) AND C

# Without parentheses (operator precedence applies)
A OR B AND C  # Equivalent to: A OR (B AND C)
```

### 3. Operator Precedence

Standard precedence rules (same as most languages):

1. **NOT** (highest precedence)
2. **AND**
3. **OR** (lowest precedence)

```kql
# These are equivalent:
A OR B AND C
A OR (B AND C)

# To change order, use parentheses:
(A OR B) AND C
```

### 4. Backwards Compatible Concepts

Everything else remains the same as Block Style (v1.0):
- All 30+ fields
- All field operators (=, >, contains, etc.)
- Natural date expressions ("7 days ago")
- Custom fields (field.*)
- Scope modifiers (adapted syntax)

---

## Formal Grammar (EBNF)

### Top-Level Structure

```ebnf
(* Query is the root element *)
query = logical_expression [order_clause] [save_clause] ;

(* Logical expressions with infix operators *)
logical_expression = logical_or_expression ;

logical_or_expression = logical_and_expression ("OR" logical_and_expression)* ;

logical_and_expression = logical_not_expression ("AND" logical_not_expression)* ;

logical_not_expression = ["NOT"] logical_primary ;

logical_primary = comparison_expression
                | "(" logical_expression ")" ;

(* Comparison expressions *)
comparison_expression = [scope_modifier] field_name operator value ;
```

### Operators and Values

```ebnf
(* Field names *)
field_name = standard_field | custom_field ;
standard_field = identifier ;
custom_field = "field" "." identifier ;

(* Comparison operators *)
operator = "=" | "!=" | ">" | "<" | ">=" | "<=" | "between"
         | "contains" | "not_contains" | "starts_with"
         | "in" | "not_in"
         | "is" | "is_not"
         | "exceeded" | "not_exceeded" ;

(* Values *)
value = literal | date_expression | list_value | range_value | special_value ;

literal = string_literal | number_literal | boolean_literal ;

string_literal = '"' ([^"\\] | escape_sequence)* '"'
               | "'" ([^'\\] | escape_sequence)* "'" ;

number_literal = ["-"] digit+ ["." digit+] ;

boolean_literal = "true" | "false" | "yes" | "no" ;

special_value = "null" | "empty" | "any" ;

(* Date expressions *)
date_expression = absolute_date | relative_date | special_date ;

absolute_date = iso_date | quoted_date_string ;

iso_date = digit{4} "-" digit{2} "-" digit{2} ["T" time_part [timezone]] ;

relative_date = number time_unit direction ;
time_unit = "day" | "days" | "week" | "weeks" | "month" | "months" | "year" | "years" ;
direction = "ago" | "from_now" ;

special_date = "today" | "yesterday" | "tomorrow" | "now" | "overdue" ;

(* Lists and ranges *)
list_value = "[" [value ("," value)*] "]" ;
range_value = value ".." value ;

(* Scope modifiers *)
scope_modifier = "@" scope_name ":" ;
scope_name = "general" | "lane" | "column" | "board" ;

(* Optional clauses *)
order_clause = "ORDER" "BY" field_name ["ASC" | "DESC"] ;
save_clause = "SAVE" "AS" string_literal ;

(* Primitives *)
identifier = letter (letter | digit | "_")* ;
letter = "a".."z" | "A".."Z" ;
digit = "0".."9" ;
```

### Grammar Notes

1. **Operator precedence** is encoded in the grammar structure
2. **Left-to-right** evaluation for operators of same precedence
3. **Parentheses** can override precedence
4. **Whitespace** is flexible (same as Block Style)

---

## Field Reference

All fields are identical to Block Style (v1.0). See full documentation there.

### Quick Reference

| Category | Fields |
|----------|--------|
| **User** | title, customer, service_desk_customer, member, responsible |
| **ID** | key, id |
| **Status** | urgency, block_status, tag, status, card_type |
| **Hierarchy** | parent_card, child_card |
| **Numeric** | size |
| **Date** | completed, created, last_moved, updated, started, planned_start, planned_end, due_date, comment_added |
| **Service Desk** | service, organization |
| **Location** | path, column, board, lane |
| **Custom** | field.* |
| **Source** | source |

---

## Operator Reference

All operators are identical to Block Style (v1.0).

### Quick Reference

| Category | Operators |
|----------|-----------|
| **Comparison** | `=`, `!=`, `>`, `<`, `>=`, `<=`, `between` |
| **String** | `contains`, `not_contains`, `starts_with` |
| **List** | `in`, `not_in` |
| **Presence** | `is`, `is_not` (with `empty`, `any`) |
| **Special** | `exceeded`, `not_exceeded` |

---

## Logical Operators and Precedence

### Logical Operators

| Operator | Description | Example |
|----------|-------------|---------|
| `AND` | All conditions must be true | `A AND B AND C` |
| `OR` | At least one condition must be true | `A OR B OR C` |
| `NOT` | Negates a condition | `NOT A` |

### Precedence Rules

**Precedence order** (highest to lowest):

1. **Parentheses** `( )`
2. **NOT**
3. **AND**
4. **OR**

### Precedence Examples

```kql
# Example 1: OR has lowest precedence
A OR B AND C
# Equivalent to:
A OR (B AND C)

# Example 2: NOT has highest precedence
NOT A AND B
# Equivalent to:
(NOT A) AND B

# Example 3: Use parentheses to override
(A OR B) AND C
# Forces OR to evaluate first

# Example 4: Multiple operators
A AND B OR C AND D
# Equivalent to:
(A AND B) OR (C AND D)

# Example 5: Complex nesting
(A OR B) AND (C OR D) AND NOT E
# Equivalent to:
(A OR B) AND (C OR D) AND (NOT E)
```

### Associativity

All logical operators are **left-associative**:

```kql
A AND B AND C
# Equivalent to:
(A AND B) AND C

A OR B OR C
# Equivalent to:
(A OR B) OR C
```

### Best Practices

1. **Use parentheses** for clarity, even when not required
2. **Avoid deep nesting** - break into multiple queries if needed
3. **Group related conditions** - put OR conditions in parentheses
4. **NOT with care** - double negatives are confusing

**Good:**
```kql
(card_type = "Bug" OR tag = "critical") AND responsible = "john@company.com"
```

**Less clear:**
```kql
card_type = "Bug" OR tag = "critical" AND responsible = "john@company.com"
# Means: card_type = "Bug" OR (tag = "critical" AND responsible = "john@company.com")
```

---

## Custom Field Types

Custom field types are identical to Block Style (v1.0). All 12 types supported:

- text, number, date
- email, phone
- select, multiselect, catalog
- checkbox, user
- formula, vote

Syntax:
```kql
field.<name> <operator> <value>
```

---

## Syntax Examples

### Basic Single Conditions

```kql
# Simple equality
title = "Bug fix"

# String matching
title contains "bug"

# User assignment
responsible = "john@company.com"

# Date comparison
created > "7 days ago"

# Numeric comparison
size > 5

# Boolean
urgency is true

# Empty check
parent_card is empty
```

### AND Combinations

```kql
# Two conditions
card_type = "Bug" AND responsible = "john@company.com"

# Three conditions
card_type = "Bug" AND responsible = "john@company.com" AND status != "done"

# Multiple fields
card_type = "Bug" AND field.priority = "High" AND created > "1 week ago"

# With dates
status = "in_progress" AND updated < "7 days ago" AND due_date exceeded

# Complex types
tag in ["urgent", "critical"] AND responsible is_not empty AND size > 3
```

### OR Combinations

```kql
# Two conditions
card_type = "Bug" OR tag = "critical"

# Multiple users
responsible = "john@company.com" OR responsible = "jane@company.com" OR responsible = "bob@company.com"

# Alternative: use IN operator
responsible in ["john@company.com", "jane@company.com", "bob@company.com"]

# Multiple statuses
status = "queue" OR status = "in_progress"

# Date alternatives
due_date = "today" OR due_date = "tomorrow"
```

### NOT Operator

```kql
# Simple negation
NOT card_type = "Epic"

# Equivalent to:
card_type != "Epic"

# Negating compound expressions
NOT (card_type = "Bug" AND status = "done")

# With other operators
card_type = "Bug" AND NOT status in ["done", "archived"]

# Multiple NOTs (avoid this - confusing!)
NOT (NOT urgency is true)  # Just use: urgency is true
```

### Parentheses for Grouping (2 Levels)

```kql
# (Bug OR Critical) AND assigned to John
(card_type = "Bug" OR tag = "critical") AND responsible = "john@company.com"

# High-value leads in specific stages
(column = "Negotiations" OR column = "Decision Making") AND field.deal_amount > 100000

# Cards needing attention
status != "done" AND (due_date exceeded OR updated < "7 days ago")

# Multiple conditions with grouping
(card_type in ["Bug", "Issue"] OR tag contains "defect") AND responsible is_not empty

# Date range conditions
created > "1 month ago" AND (completed is empty OR completed < "1 week ago")
```

### Complex Nested Conditions (3+ Levels)

```kql
# Complex bug tracking
(card_type in ["Bug", "Issue"] OR tag contains "defect")
  AND (created > "1 month ago" AND (responsible = "john@company.com" OR member = "jane@company.com"))
  AND status != "done"

# Sales pipeline quality
board = "Sales Pipeline"
  AND ((column = "Negotiation" AND field.deal_amount > 100000)
       OR (column = "Decision Making" AND field.probability >= 70))
  AND field.last_contact > "14 days ago"

# Multi-level nesting
(A OR B) AND (C OR D) AND (E OR F)

# With NOT
(card_type = "Bug" OR tag = "critical") AND NOT (status = "done" OR status = "archived")
```

### Scope-Specific Filters

Scope modifiers use colon syntax:

```kql
# General scope (space-wide)
@general: title contains "project"

# Lane-specific
@lane: lane = "Team A" AND status = "in_progress"

# Column-specific
@column: column = "Code Review" AND created > "3 days ago"

# Board-specific
@board: board = "Sprint Board" AND card_type = "Task"

# Mixed scope (complex)
@general: ((@column: column = "In Progress") OR (@column: column = "Code Review"))
         AND (@lane: lane in ["Team A", "Team B"])
         AND size > 3
```

### Date and Time Filters

```kql
# Absolute dates
created = "2025-12-01"
created = "2025-12-01T14:30:00"

# Relative dates - past
created > "7 days ago"
created > "1 week ago"
updated > "yesterday"

# Relative dates - future
due_date < "1 week from_now"
planned_start = "tomorrow"

# Date ranges
created between "2025-12-01".."2025-12-31"
completed between "7 days ago".."today"

# Special keywords
completed = "today"
created = "yesterday"
due_date = "tomorrow"

# Overdue
due_date exceeded

# Complex date logic
created > "30 days ago" AND updated < "7 days ago" AND due_date < "tomorrow" AND completed is empty
```

### Custom Field Filters

```kql
# Text fields
field.comment contains "urgent" AND field.description not_contains "test"

# Numeric fields
field.budget > 100000 AND field.deal_amount between 50000..150000

# Date fields
field.deadline < "2025-12-31" AND field.next_contact = "tomorrow"

# Select fields
field.priority = "High" AND field.status in ["New", "In Progress"]

# Multiselect
field.tags contains "important" AND field.categories in ["sales", "support"]

# Checkbox
field.approved = true AND field.requires_review is true

# User fields
field.curator = "john@company.com" AND field.reviewer is_not empty

# Complex combination
field.priority = "High"
  AND field.budget > 100000
  AND field.approved = true
  AND field.deadline < "1 month from_now"
  AND field.assigned_team is_not empty
```

### Real-World Scenarios

#### Scenario 1: Overdue High-Priority Bugs

```kql
card_type = "Bug"
  AND field.priority in ["High", "Critical"]
  AND due_date exceeded
  AND status != "done"
SAVE AS "Overdue Critical Bugs"
```

#### Scenario 2: Sales Pipeline - Hot Leads

```kql
board = "Sales Pipeline"
  AND (column = "Negotiations" OR column = "Contract Signing")
  AND field.deal_amount > 500000
  AND field.probability >= 70
  AND (field.last_contact < "14 days ago" OR due_date < "1 week from_now")
SAVE AS "High-Value Hot Leads"
```

#### Scenario 3: Stale Cards Needing Attention

```kql
status in ["queue", "in_progress"]
  AND updated < "14 days ago"
  AND responsible is_not empty
  AND (tag is empty OR field.priority is empty)
SAVE AS "Stale Cards"
```

#### Scenario 4: Team Performance Review

```kql
completed between "1 month ago".."today"
  AND (responsible = "john@company.com" OR responsible = "jane@company.com")
  AND card_type in ["Task", "Story"]
  AND field.story_points > 0
SAVE AS "Team Completed Work This Month"
```

#### Scenario 5: Service Desk Urgent Tickets

```kql
service = "Technical Support"
  AND (urgency is true OR tag = "critical" OR field.sla_deadline exceeded)
  AND status != "done"
  AND created > "24 hours ago"
SAVE AS "Urgent Support Tickets"
```

#### Scenario 6: Sprint Planning - Ready Stories

```kql
@board: board = "Backlog"
  AND parent_card is empty
  AND field.estimate is_not empty
  AND field.priority in ["High", "Medium"]
  AND (tag = "ready" OR field.refinement_complete = true)
  AND status = "queue"
SAVE AS "Sprint Ready Stories"
```

#### Scenario 7: Blocked Cards Analysis

```kql
block_status in ["blocked", "blocking"]
  AND created > "30 days ago"
  AND (responsible is empty OR updated < "7 days ago")
SAVE AS "Long-Standing Blockers"
```

### Order By (Extension)

```kql
# Simple ordering
card_type = "Bug" AND status != "done"
ORDER BY created DESC

# Multiple sort
responsible = "john@company.com"
ORDER BY due_date ASC, created DESC

# With custom fields
field.priority = "High"
ORDER BY field.deadline ASC
```

### Saved Filters

```kql
# Save simple query
title contains "bug"
SAVE AS "All Bugs"

# Save complex query
card_type = "Bug" AND field.priority = "High" AND status != "done"
SAVE AS "Active High-Priority Bugs"

# Save with order
responsible = "john@company.com" AND status in ["queue", "in_progress"]
ORDER BY due_date ASC
SAVE AS "John's Active Work"
```

### Comments

```kql
# Find all bugs - for daily standup
card_type = "Bug"
  AND status != "done"  # Exclude completed
  AND created > "7 days ago"  # Last week only

# Multi-line query with comments
# Purpose: High-value opportunities needing attention
# Owner: Sales team
# Updated: 2025-12-16
board = "Sales Pipeline"
  AND field.deal_amount > 100000  # Large deals only
  AND (field.last_contact < "14 days ago"  # Need follow-up
       OR due_date < "1 week from_now")  # Urgent deadline
SAVE AS "High-Value Opportunities Alert"
```

---

## Date and Time Specification

Identical to Block Style (v1.0). See full documentation there.

### Quick Reference

```kql
# Absolute dates
"2025-12-16"
"2025-12-16T14:30:00"
"2025-12-16T14:30:00Z"

# Relative dates (past)
"7 days ago"
"1 week ago"
"yesterday"
"last month"

# Relative dates (future)
"7 days from_now"
"1 week from_now"
"tomorrow"
"next month"

# Special keywords
"today"
"now"
"overdue"
"empty"
"any"

# Ranges
"2025-12-01".."2025-12-31"
"7 days ago".."today"
```

---

## Reserved Keywords

### Logical Operators
```
AND        # Logical AND
OR         # Logical OR
NOT        # Logical NOT
```

### Comparison Operators
```
=          # Equals
!=         # Not equals
>          # Greater than
<          # Less than
>=         # Greater or equal
<=         # Less or equal
between    # Range

contains       # String contains
not_contains   # String not contains
starts_with    # String starts with

in         # In list
not_in     # Not in list

is         # Is (with special values)
is_not     # Is not

exceeded       # Time exceeded
not_exceeded   # Time not exceeded
```

### Structural Keywords
```
SAVE       # Save filter
AS         # Save as (name)
ORDER      # Order by
BY         # Order by (field)
ASC        # Ascending sort
DESC       # Descending sort

field      # Custom field prefix
```

### Scope Modifiers
```
@general   # General scope
@lane      # Lane scope
@column    # Column scope
@board     # Board scope
```

### Boolean Values
```
true       # Boolean true
false      # Boolean false
yes        # Synonym for true
no         # Synonym for false
```

### Special Values
```
null       # Null value
empty      # No value
any        # Any value
```

### Date/Time Keywords
```
today      # Current date
yesterday  # Previous day
tomorrow   # Next day
now        # Current date/time
overdue    # Past due date

ago            # Past direction
from_now       # Future direction
last           # Previous period
next           # Next period

day, days
week, weeks
month, months
year, years
hour, hours
minute, minutes
```

### Standard Field Names

(Same 30+ fields as Block Style - see Field Reference section)

---

## Language Features

### 1. Case Sensitivity

**Keywords:** Case-insensitive

```kql
# All equivalent
A AND B
a and b
A And B
```

**Field names:** Case-insensitive

```kql
# All equivalent
title = "Bug"
Title = "Bug"
TITLE = "Bug"
```

**String values:** Case-sensitive

```kql
# These are different
card_type = "Bug"  # Exact match
card_type = "bug"  # Won't match "Bug"
```

### 2. Whitespace

Flexible whitespace:

```kql
# Compact
A AND B AND C

# Readable (recommended)
card_type = "Bug"
  AND responsible = "john@company.com"
  AND status != "done"

# Line breaks in logical expressions
card_type = "Bug"
  AND (field.priority = "High"
       OR tag = "critical")
  AND responsible is_not empty
```

### 3. Comments

Single-line comments with `#`:

```kql
# This is a comment
title contains "bug"  # Inline comment

# Multi-line explanation
# can span multiple lines
# by using # on each line
card_type = "Bug" AND status != "done"
```

### 4. String Escaping

Same as Block Style:

```kql
# Double or single quotes
title = "Bug fix"
title = 'Bug fix'

# Quotes inside strings
title = "Card with \"quotes\""
title = 'Card with "quotes"'

# Escape sequences
title contains "Line 1\nLine 2"
```

### 5. Parentheses

Always allowed, sometimes required:

```kql
# Optional (clarity)
(card_type = "Bug") AND (responsible = "john@company.com")

# Required (override precedence)
(A OR B) AND C

# Nested
((A OR B) AND (C OR D)) OR E
```

### 6. Operator Chaining

```kql
# Multiple ANDs
A AND B AND C AND D

# Multiple ORs
A OR B OR C OR D

# Mixed (precedence applies)
A AND B OR C AND D
# Means: (A AND B) OR (C AND D)
```

---

## Validation Rules

### Syntax Validation

```kql
# ✓ Valid: Balanced parentheses
(A OR B) AND C

# ✗ Invalid: Unbalanced parentheses
(A OR B AND C

# ✓ Valid: Proper operator usage
A AND B

# ✗ Invalid: Missing operand
A AND

# ✗ Invalid: Double operators
A AND AND B
```

### Logical Validation

```kql
# ✓ Valid: Parentheses for clarity
(A OR B) AND C

# ⚠ Warning: Implicit precedence (may be confusing)
A OR B AND C  # Means: A OR (B AND C)

# ✓ Valid: Explicit grouping
(card_type = "Bug" OR tag = "critical") AND responsible is_not empty

# ⚠ Warning: Deep nesting (hard to read)
((A OR B) AND (C OR D)) OR ((E OR F) AND (G OR H))
```

### Operator Precedence Validation

```kql
# ✓ Valid: Clear precedence
NOT A AND B
# Means: (NOT A) AND B

# ⚠ Warning: May be confusing without parens
A OR B AND NOT C
# Means: A OR (B AND (NOT C))

# ✓ Better: Use parentheses
A OR (B AND (NOT C))
```

---

## Comparison: JQL Style vs Block Style

### Syntax Comparison

| Feature | Block Style (v1.0) | JQL Style (v2.0) |
|---------|-------------------|------------------|
| **Simple AND** | `group AND { A, B }` | `A AND B` |
| **Simple OR** | `group OR { A, B }` | `A OR B` |
| **Negation** | N/A (use !=) | `NOT A` |
| **Grouping** | Nested blocks | Parentheses `(A OR B) AND C` |
| **Precedence** | Explicit (blocks) | Implicit (precedence rules) |
| **Compactness** | Verbose | Compact |
| **Learning Curve** | Gentle | Steep (precedence rules) |

### Example Comparison

**Simple AND:**

```kql
# Block Style
group AND {
  card_type = "Bug",
  responsible = "john@company.com"
}

# JQL Style
card_type = "Bug" AND responsible = "john@company.com"
```

**Nested Logic:**

```kql
# Block Style
group AND {
  group OR {
    card_type = "Bug",
    tag = "critical"
  },
  responsible = "john@company.com"
}

# JQL Style
(card_type = "Bug" OR tag = "critical") AND responsible = "john@company.com"
```

**Complex Query:**

```kql
# Block Style
group AND {
  group OR {
    card_type in ["Bug", "Issue"],
    tag contains "defect"
  },
  group AND {
    created > "1 month ago",
    group OR {
      responsible = "john@company.com",
      member = "jane@company.com"
    }
  },
  status != "done"
}

# JQL Style
(card_type in ["Bug", "Issue"] OR tag contains "defect")
  AND created > "1 month ago"
  AND (responsible = "john@company.com" OR member = "jane@company.com")
  AND status != "done"
```

### When to Use Each Style

**Use Block Style (v1.0) when:**
- Users are not familiar with SQL/JQL
- Complex nested conditions are common
- Visual hierarchy is important
- IDE/editor has good block folding

**Use JQL Style (v2.0) when:**
- Users are familiar with SQL/JQL/programming
- Queries are mostly simple (1-3 conditions)
- Typing in a single-line search box
- Compactness is valued

---

## Extension Points

Same extension points as Block Style (v1.0):

1. **Functions:** `dateAdd()`, `currentUser()`, etc.
2. **Variables:** `$high_priority`, `$team`
3. **Macros:** Reusable query fragments
4. **Subqueries:** Nested queries
5. **Regular Expressions:** Advanced pattern matching

### Example Extensions

```kql
# Functions
created > dateAdd(today(), -7, "days")
responsible = currentUser()

# Variables
$team = ["john@company.com", "jane@company.com"]
$high_priority = field.priority in ["High", "Critical"]

responsible in $team AND $high_priority

# Subqueries
parent_card in (SELECT id FROM cards WHERE card_type = "Epic")

# Regular expressions
title matches /^(BUG|FEAT):.+/
```

---

## Implementation Notes

### 1. Parser Complexity

**JQL Style requires:**
- Operator precedence handling
- Parentheses matching and validation
- Left-to-right evaluation
- More complex error recovery

**Recommended approach:**
- Use **precedence climbing** or **Pratt parsing**
- Or use parser generator (ANTLR, PEG, etc.)

### 2. Error Messages

For precedence-related errors:

```
Warning at line 3:
  A OR B AND C

  Implicit precedence may be confusing.
  This is equivalent to: A OR (B AND C)

  Consider using parentheses: (A OR B) AND C
```

### 3. Autocomplete

Autocomplete should be context-aware:

```kql
# After typing "card_type = "Bug" A"
# Suggest: AND, OR

# After typing "("
# Suggest: field names

# After typing "field."
# Suggest: custom field names
```

### 4. Syntax Highlighting

Additional highlighting for JQL Style:

- **AND, OR, NOT:** Bold blue
- **Parentheses:** Gray (subtle)
- **Precedence warning:** Underline mixed precedence without parens

---

## Appendix A: Complete Grammar (EBNF)

```ebnf
(* ============================================ *)
(* KAITEN QUERY LANGUAGE (KQL) - JQL STYLE *)
(* Version: 2.0 *)
(* ============================================ *)

(* --- TOP LEVEL --- *)
query = logical_expression [order_clause] [save_clause] [comment] ;

(* --- LOGICAL EXPRESSIONS --- *)
(* Precedence: OR (lowest) < AND < NOT (highest) *)

logical_expression = logical_or_expression ;

logical_or_expression = logical_and_expression ("OR" logical_and_expression)* ;

logical_and_expression = logical_not_expression ("AND" logical_not_expression)* ;

logical_not_expression = ["NOT"] logical_primary ;

logical_primary = comparison_expression | "(" logical_expression ")" ;

(* --- COMPARISON EXPRESSIONS --- *)
comparison_expression = [scope_modifier] field_name operator value ;

(* --- SCOPE --- *)
scope_modifier = "@" scope_name ":" ;
scope_name = "general" | "lane" | "column" | "board" ;

(* --- FIELD NAMES --- *)
field_name = standard_field | custom_field ;
standard_field = identifier ;
custom_field = "field" "." identifier ;

(* --- OPERATORS --- *)
operator = comparison_op | string_op | list_op | presence_op | special_op ;

comparison_op = "=" | "!=" | ">" | "<" | ">=" | "<=" | "between" ;
string_op = "contains" | "not_contains" | "starts_with" ;
list_op = "in" | "not_in" ;
presence_op = "is" | "is_not" ;
special_op = "exceeded" | "not_exceeded" ;

(* --- VALUES --- *)
value = literal | date_expression | list_value | range_value | special_value ;

literal = string_literal | number_literal | boolean_literal ;

string_literal = '"' ([^"\\] | escape_sequence)* '"'
               | "'" ([^'\\] | escape_sequence)* "'" ;

number_literal = ["-"] digit+ ["." digit+] ;

boolean_literal = "true" | "false" | "yes" | "no" ;

special_value = "null" | "empty" | "any" ;

(* --- DATE EXPRESSIONS --- *)
date_expression = absolute_date | relative_date | special_date ;

absolute_date = iso_date | quoted_date_string ;

iso_date = digit{4} "-" digit{2} "-" digit{2} ["T" time_part [timezone]] ;

time_part = digit{2} ":" digit{2} [":" digit{2} ["." digit+]] ;

timezone = "Z" | (("+" | "-") digit{2} ":" digit{2}) ;

relative_date = number time_unit direction ;

time_unit = "day" | "days" | "week" | "weeks" | "month" | "months" | "year" | "years" ;

direction = "ago" | "from_now" ;

special_date = "today" | "yesterday" | "tomorrow" | "now" | "overdue" ;

(* --- LISTS AND RANGES --- *)
list_value = "[" [value ("," value)* [","]] "]" ;

range_value = value ".." value ;

(* --- CLAUSES --- *)
order_clause = "ORDER" "BY" field_name ["ASC" | "DESC"] ("," field_name ["ASC" | "DESC"])* ;

save_clause = "SAVE" "AS" string_literal ;

comment = "#" [^\n]* ;

(* --- PRIMITIVES --- *)
identifier = letter (letter | digit | "_")* ;

letter = "a".."z" | "A".."Z" ;

digit = "0".."9" ;

escape_sequence = "\\" ( "n" | "t" | "r" | "\\" | '"' | "'" ) ;
```

---

## Appendix B: Quick Reference Card

### Logical Operators
```
A AND B          # Both must be true
A OR B           # At least one must be true
NOT A            # Negation
(A OR B) AND C   # Grouping with parentheses
```

### Precedence (high to low)
```
1. ( )           # Parentheses
2. NOT           # Negation
3. AND           # Conjunction
4. OR            # Disjunction
```

### Common Patterns
```kql
# Simple AND
A AND B AND C

# Simple OR
A OR B OR C

# Grouped OR with AND
(A OR B) AND C

# NOT with AND
NOT A AND B  # Means: (NOT A) AND B

# Complex nesting
(A OR B) AND (C OR D) AND NOT E
```

---

## Appendix C: Migration Guide

### From Block Style to JQL Style

**Rule 1: Remove `group` keyword**

```kql
# Before
group AND { A, B }

# After
A AND B
```

**Rule 2: Replace commas with operators**

```kql
# Before
group AND { A, B, C }

# After
A AND B AND C
```

**Rule 3: Convert nested blocks to parentheses**

```kql
# Before
group AND {
  group OR { A, B },
  C
}

# After
(A OR B) AND C
```

**Rule 4: Apply precedence rules or use parentheses**

```kql
# Before (explicit blocks)
group OR {
  A,
  group AND { B, C }
}

# After (implicit precedence)
A OR B AND C  # Means: A OR (B AND C)

# After (explicit parentheses - recommended)
A OR (B AND C)
```

---

## Document Metadata

**Version:** 2.0 (JQL Style)
**Date:** 2025-12-16
**Author:** Claude (Anthropic)
**Status:** Draft Specification
**Style:** Infix operators with parentheses
**Compared to:** v1.0 (Block Style)

**Change Log:**
- 2025-12-16: Initial JQL-style specification (v2.0)

---

**End of Specification**
