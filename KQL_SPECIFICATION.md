# Kaiten Query Language (KQL) Specification v1.0

**Version:** 1.0
**Date:** 2025-12-16
**Status:** Draft

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Design Philosophy](#design-philosophy)
3. [Formal Grammar (EBNF)](#formal-grammar-ebnf)
4. [Field Reference](#field-reference)
5. [Operator Reference](#operator-reference)
6. [Custom Field Types](#custom-field-types)
7. [Syntax Examples](#syntax-examples)
8. [Date and Time Specification](#date-and-time-specification)
9. [Reserved Keywords](#reserved-keywords)
10. [Language Features](#language-features)
11. [Validation Rules](#validation-rules)
12. [Comparison with Other Query Languages](#comparison-with-other-query-languages)
13. [Extension Points](#extension-points)
14. [Implementation Notes](#implementation-notes)

---

## Executive Summary

Kaiten Query Language (KQL) is a human-readable, hierarchical Domain-Specific Language (DSL) for filtering and searching Kaiten cards. Designed for clarity and ease of use, KQL provides a structured alternative to complex visual filter builders.

### Key Features

- **Hierarchical block syntax** (nginx/terraform style) instead of SQL-like queries
- **Natural language date expressions** ("7 days ago" vs functions)
- **Native nesting support** through block structures
- **Explicit scope modifiers** (@general, @lane, @column, @board)
- **Type-safe operators** with clear compatibility rules
- **Extensible design** for future enhancements

### Design Goals

1. **Readability:** Humans should be able to read and understand queries quickly
2. **Writability:** Queries should be easy to write without extensive documentation
3. **Maintainability:** Complex filters should be easier to modify than in visual editors
4. **Independence:** Language design is independent of API implementation details
5. **Completeness:** Support all 30+ filter types from Kaiten documentation

---

## Design Philosophy

KQL is built on several core principles:

### 1. User-Facing Concepts

KQL uses terminology from Kaiten's user documentation, not internal technical terms. For example:
- ✓ `title` (user-facing concept)
- ✗ `card_title_field_id` (internal implementation)

### 2. Independence from Implementation

The language specification does not depend on:
- Kaiten API structure
- Internal database schemas
- Existing automation DSL syntax

This allows KQL to evolve independently and be implemented in multiple ways.

### 3. Natural Language Where Possible

Dates and time periods use natural expressions:
- ✓ `created > "7 days ago"`
- ✗ `created > dateSubtract(now(), 7, "days")`

### 4. Block Structure for Hierarchy

Complex nested conditions use block syntax rather than parentheses:

```kql
group AND {
  group OR {
    card_type = "Bug",
    tag = "critical"
  },
  responsible = "john@company.com"
}
```

Instead of: `(card_type = "Bug" OR tag = "critical") AND responsible = "john@company.com"`

---

## Formal Grammar (EBNF)

### Top-Level Structure

```ebnf
(* Query is the root element *)
query = filter_expression | group_expression ;

(* Filter expression - single condition *)
filter_expression = [scope_modifier] field_name operator value [save_modifier] [comment] ;

(* Group expression - multiple conditions with logical operators *)
group_expression = "group" clause_type "{" filter_list "}" [save_modifier] [comment] ;

filter_list = filter_item ("," filter_item)* [","] ;
filter_item = filter_expression | group_expression ;
```

### Scope and Modifiers

```ebnf
(* Scope modifiers for board hierarchy *)
scope_modifier = "@general" | "@lane" | "@column" | "@board" ;

(* Clause types for logical operators *)
clause_type = "AND" | "OR" ;

(* Save modifier for named filters *)
save_modifier = "save_as" string_literal ;

(* Comments *)
comment = "#" [^\n]* ;
```

### Field Names and Operators

```ebnf
(* Field names *)
field_name = standard_field | custom_field ;
standard_field = identifier ;
custom_field = "field" "." identifier ;

identifier = letter (letter | digit | "_")* ;
letter = "a".."z" | "A".."Z" ;
digit = "0".."9" ;

(* Operators *)
operator = comparison_op | string_op | list_op | presence_op | special_op ;

comparison_op = "=" | "!=" | ">" | "<" | ">=" | "<=" | "between" ;
string_op = "contains" | "not_contains" | "starts_with" ;
list_op = "in" | "not_in" ;
presence_op = "is" | "is_not" ;
special_op = "exceeded" | "not_exceeded" ;
```

### Values and Literals

```ebnf
(* Values *)
value = literal | date_expression | list_value | range_value | special_value ;

literal = string_literal | number_literal | boolean_literal ;

string_literal = '"' ([^"\\] | escape_sequence)* '"'
               | "'" ([^'\\] | escape_sequence)* "'" ;

escape_sequence = "\\" ( "n" | "t" | "r" | "\\" | '"' | "'" ) ;

number_literal = ["-"] digit+ ["." digit+] ;

boolean_literal = "true" | "false" | "yes" | "no" ;

special_value = "null" | "empty" | "any" ;

(* Date expressions *)
date_expression = absolute_date | relative_date | special_date ;

absolute_date = iso_date | quoted_date_string ;
iso_date = digit{4} "-" digit{2} "-" digit{2} ["T" time_part ["Z" | timezone]] ;
time_part = digit{2} ":" digit{2} [":" digit{2} ["." digit+]] ;
timezone = ("+" | "-") digit{2} ":" digit{2} ;

relative_date = number time_unit direction ;
time_unit = "day" | "days" | "week" | "weeks" | "month" | "months" | "year" | "years"
          | "hour" | "hours" | "minute" | "minutes" ;
direction = "ago" | "from_now" ;

special_date = "today" | "yesterday" | "tomorrow" | "now" | "overdue" ;

(* List and range values *)
list_value = "[" [value ("," value)*] "]" ;
range_value = value ".." value ;
```

### Complete Grammar Example

A complete query might look like:

```ebnf
query = "@general" "group" "AND" "{"
          filter_expression ","
          group_expression
        "}" "save_as" string_literal ;
```

---

## Field Reference

This section documents all filterable fields in Kaiten, based on the [official Kaiten documentation](https://faq-ru.kaiten.site).

### User and Role Fields

| Field Name | Russian Name | Data Type | Operators | Examples |
|------------|--------------|-----------|-----------|----------|
| `title` | Название | string | `=`, `!=`, `contains`, `not_contains`, `starts_with` | `"Bug fix"`, `"Feature: "*` |
| `customer` | Заказчик | user | `=`, `!=`, `in`, `not_in`, `is`, `is_not` | `"user@example.com"`, `empty`, `any` |
| `service_desk_customer` | Заказчик заявки службы поддержки | user | `=`, `!=`, `in`, `not_in`, `is`, `is_not` | `"customer@company.com"` |
| `member` | Участник | user | `=`, `!=`, `in`, `not_in`, `is`, `is_not` | `["user1@example.com", "user2@example.com"]` |
| `responsible` | Ответственный | user | `=`, `!=`, `in`, `not_in`, `is`, `is_not` | `"john@company.com"`, `empty` |

**Notes:**
- User fields can match specific email addresses or names
- Special values: `empty` (no user assigned), `any` (any user assigned)
- Multiple users can be specified with the `in` operator

### ID Fields

| Field Name | Russian Name | Data Type | Operators | Examples |
|------------|--------------|-----------|-----------|----------|
| `key` | Ключ | string | `=`, `!=`, `in`, `not_in` | `"PRJ-123"`, `["PRJ-100", "PRJ-200"]` |
| `id` | ID | integer | `=`, `!=`, `in`, `not_in`, `>`, `<`, `>=`, `<=` | `12345`, `[100, 200, 300]`, `> 1000` |

**Notes:**
- `key` is the user-defined card key (if configured)
- `id` is the internal numeric card ID
- Both support list matching with `in` operator

### Status and Type Fields

| Field Name | Russian Name | Data Type | Operators | Examples |
|------------|--------------|-----------|-----------|----------|
| `urgency` | Срочность | boolean | `is`, `is_not`, `=`, `!=` | `true`, `false` |
| `block_status` | Статус блокировки | enum | `=`, `!=`, `in`, `not_in`, `is`, `is_not` | `"blocked"`, `"blocking"`, `empty` |
| `tag` | Метка | string/list | `=`, `!=`, `in`, `not_in`, `contains`, `is`, `is_not` | `"urgent"`, `["bug", "critical"]`, `any` |
| `status` | Статус | enum | `=`, `!=`, `in`, `not_in` | `"queue"`, `"in_progress"`, `"done"` |
| `card_type` | Тип карточки | string | `=`, `!=`, `in`, `not_in`, `is`, `is_not` | `"Task"`, `"Bug"`, `["Task", "Story"]`, `any` |

**Notes:**
- `urgency` indicates the "fire" icon on cards
- `block_status` can be: `"blocked"` (card is blocked), `"blocking"` (card blocks others), or `empty`
- `status` refers to column type: `"queue"` (planned), `"in_progress"` (in work), `"done"` (completed)
- `tag` supports matching multiple tags

### Hierarchy Fields

| Field Name | Russian Name | Data Type | Operators | Examples |
|------------|--------------|-----------|-----------|----------|
| `parent_card` | Родительская карточка | card_ref | `=`, `!=`, `is`, `is_not` | `"PRJ-100"`, `empty`, `any` |
| `child_card` | Дочерняя карточка | card_ref | `=`, `!=`, `is`, `is_not` | `"PRJ-200"`, `empty`, `any` |

**Notes:**
- Match specific cards by key or ID
- Use `is empty` to find cards without parent/children
- Use `is any` to find cards with any parent/children

### Numeric Fields

| Field Name | Russian Name | Data Type | Operators | Examples |
|------------|--------------|-----------|-----------|----------|
| `size` | Размер | number | `=`, `!=`, `>`, `<`, `>=`, `<=`, `between`, `is`, `is_not` | `5`, `> 3`, `between 1..10`, `empty` |

**Notes:**
- Size is typically used for story points or complexity estimation
- Supports relative comparisons and ranges
- Use `is empty` for cards without size

### Date and Time Fields

| Field Name | Russian Name | Data Type | Operators | Examples |
|------------|--------------|-----------|-----------|----------|
| `completed` | Завершена | datetime | `=`, `!=`, `>`, `<`, `>=`, `<=`, `between`, `is`, `is_not` | `"2025-12-01"`, `"7 days ago"`, `"today"` |
| `created` | Создана | datetime | `=`, `!=`, `>`, `<`, `>=`, `<=`, `between` | `"2025-12-01"`, `"yesterday"`, `"1 week ago"` |
| `last_moved` | Последнее перемещение | datetime | `=`, `!=`, `>`, `<`, `>=`, `<=`, `between` | `"2 hours ago"`, `"today"` |
| `updated` | Обновлена | datetime | `=`, `!=`, `>`, `<`, `>=`, `<=`, `between` | `"today"`, `"last week"` |
| `started` | Взята в работу | datetime | `=`, `!=`, `>`, `<`, `>=`, `<=`, `between`, `is`, `is_not` | `"2025-12-10"`, `empty` |
| `planned_start` | Планируемое начало | date | `=`, `!=`, `>`, `<`, `>=`, `<=`, `between`, `is`, `is_not` | `"2025-12-20"`, `"next week"`, `empty` |
| `planned_end` | Запланированный конец | date | `=`, `!=`, `>`, `<`, `>=`, `<=`, `between`, `is`, `is_not` | `"2025-12-31"`, `"1 month from_now"` |
| `due_date` | Срок | date | `=`, `!=`, `>`, `<`, `>=`, `<=`, `between`, `is`, `is_not`, `exceeded`, `not_exceeded` | `"2025-12-25"`, `overdue`, `empty` |
| `comment_added` | Новый комментарий был добавлен | datetime | `=`, `!=`, `>`, `<`, `>=`, `<=`, `between` | `"today"`, `"3 days ago"` |

**Notes:**
- All date fields support both absolute dates (ISO 8601) and relative expressions
- `updated` field does not count: comments, checklists, tags, links, attachments, member changes
- `due_date` has special operators: `exceeded` (overdue) and `not_exceeded` (not overdue)
- See [Date and Time Specification](#date-and-time-specification) for full details

### Service Desk Fields

| Field Name | Russian Name | Data Type | Operators | Examples |
|------------|--------------|-----------|-----------|----------|
| `service` | Сервис | string | `=`, `!=`, `in`, `not_in`, `is`, `is_not` | `"Technical Support"`, `"Sales"`, `any` |
| `organization` | Организация | string | `=`, `!=`, `in`, `not_in`, `is`, `is_not` | `"ACME Corp"`, `empty` |

**Notes:**
- Only applicable for Service Desk workspaces
- Can match by service/organization name
- Use `is empty` for cards without service desk assignment

### Location Fields

| Field Name | Russian Name | Data Type | Operators | Examples |
|------------|--------------|-----------|-----------|----------|
| `path` | Путь | location | `=`, `!=`, `in`, `not_in`, `contains` | `"Board/Column"`, `"Board/Lane/Column"` |
| `column` | Колонка | string | `=`, `!=`, `in`, `not_in` | `"In Progress"`, `"Done"`, `["Backlog", "Ready"]` |
| `board` | Доска | string | `=`, `!=`, `in`, `not_in` | `"Sprint Board"`, `"Backlog"` |
| `lane` | Дорожка | string | `=`, `!=`, `in`, `not_in` | `"Team A"`, `"High Priority"` |

**Notes:**
- `path` is a hierarchical representation: Board/Lane/Column
- Location fields are typically used with scope modifiers
- Column, board, and lane names are case-sensitive

### Custom Fields

| Field Name | Russian Name | Data Type | Operators | Examples |
|------------|--------------|-----------|-----------|----------|
| `field.<name>` | Пользовательские поля | varies | depends on field type | `field.priority = "High"`, `field.budget > 100000` |

**Notes:**
- Custom fields use the prefix `field.` followed by the field name
- Supported operators depend on the custom field type
- See [Custom Field Types](#custom-field-types) for complete details
- Field names are case-insensitive but typically lowercase with underscores

### Source Fields

| Field Name | Russian Name | Data Type | Operators | Examples |
|------------|--------------|-----------|-----------|----------|
| `source` | Источник | string | `=`, `!=`, `in`, `not_in` | `"API"`, `"Telegram"`, `"Web"`, `"Automation"` |

**Notes:**
- Indicates how the card was created
- Common sources: `"API"`, `"Telegram"`, `"Web"`, `"Email"`, `"Automation"`, `"Import"`

---

## Operator Reference

### Comparison Operators

| Operator | Name | Description | Example | Compatible Types |
|----------|------|-------------|---------|------------------|
| `=` | Equals | Exact match | `size = 5` | all types |
| `!=` | Not equals | Not equal to | `status != "done"` | all types |
| `>` | Greater than | Numeric/date greater | `size > 3` | number, date |
| `<` | Less than | Numeric/date less | `created < "2025-12-01"` | number, date |
| `>=` | Greater or equal | Greater than or equal | `size >= 5` | number, date |
| `<=` | Less or equal | Less than or equal | `due_date <= "today"` | number, date |
| `between` | Between | Range inclusive | `size between 1..10` | number, date |

**Examples:**

```kql
# Exact match
card_type = "Bug"
responsible = "john@company.com"

# Inequality
status != "done"
size != 0

# Comparisons
size > 5
created > "7 days ago"
due_date < "tomorrow"

# Greater or equal / Less or equal
size >= 3
completed <= "today"

# Range
size between 1..10
created between "2025-12-01".."2025-12-31"
```

### String Operators

| Operator | Description | Example | Compatible Types |
|----------|-------------|---------|------------------|
| `contains` | Contains substring (case-insensitive) | `title contains "bug"` | string |
| `not_contains` | Does not contain substring | `title not_contains "test"` | string |
| `starts_with` | Starts with prefix | `title starts_with "FEAT"` | string |

**Examples:**

```kql
# Contains
title contains "bug"
title contains "fix"

# Not contains
title not_contains "test"
title not_contains "draft"

# Starts with
title starts_with "FEAT:"
title starts_with "BUG-"
key starts_with "PRJ-"
```

### List Operators

| Operator | Description | Example | Compatible Types |
|----------|-------------|---------|------------------|
| `in` | Value in list | `tag in ["urgent", "critical"]` | string, user, enum |
| `not_in` | Value not in list | `status not_in ["done", "archived"]` | string, user, enum |

**Examples:**

```kql
# Single value in list
card_type in ["Bug", "Task", "Story"]
responsible in ["john@company.com", "jane@company.com"]
status in ["queue", "in_progress"]

# Tag matching
tag in ["urgent", "high_priority", "critical"]

# Exclusion
card_type not_in ["Epic", "Theme"]
status not_in ["done", "archived"]
```

### Presence Operators

| Operator | Description | Example | Compatible Types |
|----------|-------------|---------|------------------|
| `is empty` | Field has no value | `parent_card is empty` | all nullable fields |
| `is not empty` | Field has a value | `responsible is_not empty` | all nullable fields |
| `is any` | Field has any value (synonym for `is_not empty`) | `tag is any` | all fields |

**Examples:**

```kql
# No value
parent_card is empty
responsible is empty
due_date is empty
size is empty

# Has value
responsible is_not empty
tag is_not empty
field.priority is_not empty

# Any value (explicit)
tag is any
member is any
```

### Special Operators

| Operator | Description | Example | Compatible Types |
|----------|-------------|---------|------------------|
| `exceeded` | Due date has passed | `due_date exceeded` | date (due_date only) |
| `not_exceeded` | Due date has not passed | `due_date not_exceeded` | date (due_date only) |

**Examples:**

```kql
# Overdue cards
due_date exceeded

# Not overdue cards
due_date not_exceeded

# Combine with other conditions
group AND {
  due_date exceeded,
  status != "done",
  responsible is_not empty
}
```

### Operator Compatibility Matrix

| Field Type | = != | > < >= <= | between | contains | starts_with | in not_in | is is_not | exceeded |
|------------|------|------------|---------|----------|-------------|-----------|-----------|----------|
| **string** | ✓ | ✗ | ✗ | ✓ | ✓ | ✓ | ✓ | ✗ |
| **number** | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ | ✓ | ✗ |
| **date** | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ | ✓ | ✓* |
| **boolean** | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ | ✓ | ✗ |
| **user** | ✓ | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ | ✗ |
| **enum** | ✓ | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ | ✗ |
| **location** | ✓ | ✗ | ✗ | ✓ | ✗ | ✓ | ✓ | ✗ |
| **card_ref** | ✓ | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ | ✗ |

*`exceeded` operator only for `due_date` field

---

## Custom Field Types

Kaiten supports 12 types of custom fields. Each type has specific operator support and value formats.

### Text and String Types

#### String (text)

**Operators:** `=`, `!=`, `contains`, `not_contains`, `starts_with`, `is`, `is_not`

**Examples:**

```kql
field.comment = "urgent matter"
field.description contains "customer"
field.notes is_not empty
field.comment_text starts_with "TODO:"
```

#### Email

**Operators:** `=`, `!=`, `contains`, `is`, `is_not`

**Examples:**

```kql
field.contact_email = "john@company.com"
field.customer_email contains "@gmail.com"
field.support_email is_not empty
```

#### Phone

**Operators:** `=`, `!=`, `contains`, `starts_with`, `is`, `is_not`

**Examples:**

```kql
field.phone_number = "+7 916 123-45-67"
field.customer_phone starts_with "+7"
field.contact_phone is_not empty
```

### Numeric Types

#### Number

**Operators:** `=`, `!=`, `>`, `<`, `>=`, `<=`, `between`, `is`, `is_not`

**Examples:**

```kql
field.budget > 100000
field.deal_amount between 50000..150000
field.story_points = 5
field.hours_estimated >= 8
field.quantity is_not empty
```

#### Formula

**Operators:** `=`, `!=`, `>`, `<`, `>=`, `<=`, `is`, `is_not`

**Note:** Formula fields are calculated automatically

**Examples:**

```kql
field.total_cost > 50000
field.completion_percentage >= 75
field.calculated_value is_not empty
```

### Selection Types

#### Select (single selection)

**Operators:** `=`, `!=`, `in`, `not_in`, `is`, `is_not`

**Examples:**

```kql
field.priority = "High"
field.status in ["New", "In Progress"]
field.severity = "Critical"
field.category is_not empty
```

#### Multiselect (multiple selection)

**Operators:** `contains`, `in`, `not_in`, `is`, `is_not`

**Examples:**

```kql
field.tags contains "important"
field.categories in ["sales", "support"]
field.features is_not empty
field.technologies contains "React"
```

#### Catalog (advanced reference)

**Operators:** `=`, `!=`, `in`, `not_in`, `is`, `is_not`

**Note:** Catalog fields can reference complex entities with multiple sub-fields

**Examples:**

```kql
field.client = "ACME Corp"
field.product in ["Product A", "Product B"]
field.supplier is_not empty
field.partner = "Strategic Partner Inc"
```

### Date and Boolean Types

#### Date

**Operators:** `=`, `!=`, `>`, `<`, `>=`, `<=`, `between`, `is`, `is_not`

**Examples:**

```kql
field.deadline < "2025-12-31"
field.next_contact = "tomorrow"
field.contract_date between "2025-01-01".."2025-12-31"
field.follow_up_date is_not empty
field.meeting_date > "1 week from_now"
```

#### Checkbox (boolean)

**Operators:** `=`, `!=`, `is`, `is_not`

**Examples:**

```kql
field.approved = true
field.requires_review is true
field.is_paid = false
field.confirmed is_not empty
```

### User and Voting Types

#### User (user reference)

**Operators:** `=`, `!=`, `in`, `not_in`, `is`, `is_not`

**Examples:**

```kql
field.curator = "john@company.com"
field.reviewer in ["jane@company.com", "bob@company.com"]
field.account_manager is_not empty
field.technical_lead = "alice@company.com"
```

#### Vote (collective scoring)

**Operators:** `=`, `!=`, `>`, `<`, `>=`, `<=`, `is`, `is_not`

**Examples:**

```kql
field.approval_votes >= 3
field.likes > 10
field.rating between 7..10
field.score is_not empty
```

### Complete Custom Field Examples

```kql
# Complex customer relationship filter
group AND {
  field.client_type = "Enterprise",
  field.deal_amount > 500000,
  field.probability >= 70,
  field.next_contact < "1 week from_now",
  field.approved = true
}

# Technical requirements filter
group AND {
  field.technology_stack contains "React",
  field.complexity = "High",
  field.estimated_hours between 40..80,
  field.team_lead is_not empty
}

# Service desk ticket filter
group AND {
  field.priority in ["High", "Critical"],
  field.customer_satisfaction >= 4,
  field.resolution_time < 24,
  field.escalated = false
}
```

---

## Syntax Examples

### Basic Single-Field Filters

```kql
# Find cards with "bug" in title
title contains "bug"

# Find cards assigned to specific user
responsible = "john@company.com"

# Find cards created today
created = "today"

# Find cards with size greater than 5
size > 5

# Find urgent cards
urgency is true

# Find cards without parent
parent_card is empty

# Find cards with any tag
tag is any
```

### Simple AND Combinations

```kql
# Cards that are bugs AND assigned to John
group AND {
  card_type = "Bug",
  responsible = "john@company.com"
}

# High priority bugs created this week
group AND {
  card_type = "Bug",
  field.priority = "High",
  created > "1 week ago"
}

# Cards in progress with overdue deadline
group AND {
  status = "in_progress",
  due_date exceeded
}

# Cards with specific tags and status
group AND {
  tag in ["urgent", "critical"],
  status != "done",
  responsible is_not empty
}
```

### Simple OR Combinations

```kql
# Cards that are either bugs or critical
group OR {
  card_type = "Bug",
  tag = "critical"
}

# Cards assigned to any team lead
group OR {
  responsible = "john@company.com",
  responsible = "jane@company.com",
  responsible = "bob@company.com"
}

# Cards in specific columns
group OR {
  column = "Backlog",
  column = "Ready for Development",
  column = "In Progress"
}
```

### Nested Conditions (2 Levels)

```kql
# (Bug OR Critical tag) AND assigned to John
group AND {
  group OR {
    card_type = "Bug",
    tag = "critical"
  },
  responsible = "john@company.com"
}

# High-value leads in specific stages
group AND {
  group OR {
    column = "Negotiations",
    column = "Decision Making"
  },
  field.deal_amount > 100000
}

# Cards needing attention
group AND {
  status != "done",
  group OR {
    due_date exceeded,
    updated < "7 days ago"
  }
}
```

### Complex Nested Conditions (3+ Levels)

```kql
# Complex bug tracking filter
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

# Sales pipeline quality filter
group AND {
  board = "Sales Pipeline",
  group OR {
    group AND {
      column = "Negotiation",
      field.deal_amount > 100000
    },
    group AND {
      column = "Decision Making",
      field.probability >= 70
    }
  },
  field.last_contact > "14 days ago"
}
```

### Scope-Specific Filters

```kql
# General space-wide filter
@general title contains "project"

# Lane-specific filter
@lane {
  lane = "Team A",
  status = "in_progress"
}

# Column-specific filter
@column {
  column = "Code Review",
  created > "3 days ago"
}

# Board-specific filter
@board {
  board = "Sprint Board",
  card_type = "Task"
}

# Mixed scope filter
@general group AND {
  group OR {
    @column column = "In Progress",
    @column column = "Code Review"
  },
  @lane lane in ["Team A", "Team B"],
  size > 3
}
```

### Date and Time Filters

```kql
# Absolute dates
created = "2025-12-01"
created = "2025-12-01T14:30:00"

# Relative dates - past
created > "7 days ago"
created > "1 week ago"
created > "2 months ago"
updated > "yesterday"

# Relative dates - future
due_date < "1 week from_now"
planned_start = "tomorrow"
planned_end < "1 month from_now"

# Date ranges
created between "2025-12-01".."2025-12-31"
completed between "7 days ago".."today"

# Special date keywords
completed = "today"
created = "yesterday"
due_date = "tomorrow"

# Overdue checks
due_date exceeded
due_date not_exceeded

# Complex date filter
group AND {
  created > "30 days ago",
  updated < "7 days ago",
  due_date < "tomorrow",
  completed is empty
}
```

### Custom Field Filters

```kql
# Text fields
field.comment contains "urgent"
field.description not_contains "test"

# Numeric fields
field.budget > 100000
field.deal_amount between 50000..150000
field.story_points = 5

# Date fields
field.deadline < "2025-12-31"
field.next_contact = "tomorrow"

# Select fields
field.priority = "High"
field.status in ["New", "In Progress"]

# Multiselect fields
field.tags contains "important"
field.categories in ["sales", "support"]

# Checkbox fields
field.approved = true
field.requires_review is true

# User fields
field.curator = "john@company.com"
field.reviewer is_not empty

# Complex custom field combination
group AND {
  field.priority = "High",
  field.budget > 100000,
  field.approved = true,
  field.deadline < "1 month from_now",
  field.assigned_team is_not empty
}
```

### Real-World Scenarios

#### Scenario 1: Overdue High-Priority Bugs

```kql
# Find critical bugs that are overdue
group AND {
  card_type = "Bug",
  field.priority in ["High", "Critical"],
  due_date exceeded,
  status != "done"
} save_as "Overdue Critical Bugs"
```

#### Scenario 2: Sales Pipeline - Hot Leads

```kql
# Large deals in final stages needing follow-up
group AND {
  board = "Sales Pipeline",
  group OR {
    column = "Negotiations",
    column = "Contract Signing"
  },
  field.deal_amount > 500000,
  field.probability >= 70,
  group OR {
    field.last_contact < "14 days ago",
    due_date < "1 week from_now"
  }
} save_as "High-Value Hot Leads"
```

#### Scenario 3: Stale Cards Needing Attention

```kql
# Cards that haven't been touched in 2 weeks
group AND {
  status in ["queue", "in_progress"],
  updated < "14 days ago",
  responsible is_not empty,
  group OR {
    tag is empty,
    field.priority is empty
  }
} save_as "Stale Cards"
```

#### Scenario 4: Team Performance Review

```kql
# Cards completed by specific team members this month
group AND {
  completed between "1 month ago".."today",
  group OR {
    responsible = "john@company.com",
    responsible = "jane@company.com"
  },
  card_type in ["Task", "Story"],
  field.story_points > 0
} save_as "Team Completed Work This Month"
```

#### Scenario 5: Service Desk Urgent Tickets

```kql
# Critical support tickets needing immediate attention
group AND {
  service = "Technical Support",
  group OR {
    urgency is true,
    tag = "critical",
    field.sla_deadline exceeded
  },
  status != "done",
  created > "24 hours ago"
} save_as "Urgent Support Tickets"
```

#### Scenario 6: Sprint Planning - Ready for Development

```kql
# Stories ready to be pulled into sprint
@board {
  board = "Backlog",
  group AND {
    parent_card is empty,
    field.estimate is_not empty,
    field.priority in ["High", "Medium"],
    group OR {
      tag = "ready",
      field.refinement_complete = true
    },
    status = "queue"
  }
} save_as "Sprint Ready Stories"
```

#### Scenario 7: Blocked Cards Analysis

```kql
# Long-standing blocked cards needing resolution
group AND {
  block_status in ["blocked", "blocking"],
  created > "30 days ago",
  group OR {
    responsible is empty,
    updated < "7 days ago"
  }
} save_as "Long-Standing Blockers"
```

### Saved Filters

```kql
# Save simple filter
title contains "bug" save_as "All Bugs"

# Save complex filter
group AND {
  card_type = "Bug",
  field.priority = "High",
  status != "done"
} save_as "Active High-Priority Bugs"

# Save with comment
group AND {
  responsible = "john@company.com",
  status in ["queue", "in_progress"]
} save_as "John's Active Work"  # Updated daily
```

### Comments and Documentation

```kql
# Find all bugs - for daily standup review
group AND {
  card_type = "Bug",      # Only bug cards
  status != "done",       # Exclude completed
  created > "7 days ago"  # Last week's bugs
}

# Sales pipeline filter
# Purpose: High-value opportunities needing attention
# Owner: Sales team
# Updated: 2025-12-16
@board {
  board = "Sales Pipeline",
  group AND {
    field.deal_amount > 100000,  # Large deals only
    group OR {
      field.last_contact < "14 days ago",  # Need follow-up
      due_date < "1 week from_now"         # Urgent deadline
    }
  }
} save_as "High-Value Opportunities Alert"
```

---

## Date and Time Specification

### Absolute Date Formats

KQL supports standard ISO 8601 date formats:

```kql
# Date only (assumes start of day)
"2025-12-16"

# Date with time
"2025-12-16T14:30:00"

# With timezone (UTC)
"2025-12-16T14:30:00Z"

# With timezone offset
"2025-12-16T14:30:00+03:00"
"2025-12-16T14:30:00-05:00"
```

**Examples:**

```kql
created = "2025-12-01"
completed = "2025-12-01T09:00:00"
due_date = "2025-12-25"
updated >= "2025-12-01T00:00:00Z"
```

### Relative Date Expressions

#### Past References

```kql
# Days
"1 day ago"
"7 days ago"
"yesterday"              # Same as "1 day ago"

# Weeks
"1 week ago"
"2 weeks ago"
"last week"

# Months
"1 month ago"
"3 months ago"
"last month"

# Years
"1 year ago"
"last year"

# Hours and minutes (for datetime fields)
"1 hour ago"
"30 minutes ago"
"2 hours ago"
```

#### Future References

```kql
# Days
"1 day from_now"
"7 days from_now"
"tomorrow"               # Same as "1 day from_now"

# Weeks
"1 week from_now"
"2 weeks from_now"
"next week"

# Months
"1 month from_now"
"3 months from_now"
"next month"

# Years
"1 year from_now"
"next year"
```

### Special Date Keywords

```kql
"today"        # Current date (start of day)
"yesterday"    # Yesterday (start of day)
"tomorrow"     # Tomorrow (start of day)
"now"          # Current date and time
"overdue"      # For due_date only: date is in the past
"empty"        # No date set
"any"          # Any date value set
```

### Date Ranges

Use the `..` operator to specify date ranges:

```kql
# Absolute range
"2025-12-01".."2025-12-31"

# Relative range
"7 days ago".."today"

# Mixed
"2025-01-01".."today"
"last month".."today"

# Future range
"today".."1 week from_now"
"tomorrow".."next month"
```

### Date Operator Examples

```kql
# Exact date match
created = "2025-12-01"
created = "today"
created = "yesterday"

# After date (exclusive)
created > "7 days ago"
updated > "yesterday"
due_date > "today"

# Before date (exclusive)
created < "tomorrow"
due_date < "1 week from_now"

# On or after (inclusive)
created >= "2025-12-01"
started >= "last week"

# On or before (inclusive)
due_date <= "today"
completed <= "yesterday"

# Date range (inclusive)
created between "7 days ago".."today"
completed between "2025-12-01".."2025-12-31"
due_date between "today".."next week"

# Special checks
due_date is empty
started is_not empty
due_date exceeded         # Overdue
due_date not_exceeded     # Not overdue
```

### Complete Date Filter Examples

```kql
# Cards created in the last week
created > "7 days ago"

# Cards due in the next 7 days
due_date between "today".."7 days from_now"

# Overdue cards
due_date exceeded

# Cards completed yesterday
completed = "yesterday"

# Cards not updated in 2 weeks
updated < "14 days ago"

# Cards started this month
started between "1 month ago".."today"

# Complex date logic
group AND {
  created > "30 days ago",        # Created over a month ago
  updated < "7 days ago",          # Not touched in a week
  due_date < "tomorrow",           # Due soon
  completed is empty               # Not completed
}

# Future planned work
group AND {
  planned_start between "today".."1 month from_now",
  planned_end < "2 months from_now",
  status = "queue"
}
```

### Date Precision Notes

1. **Date-only fields** (`due_date`, `planned_start`, `planned_end`):
   - Store dates without time
   - Comparisons are day-level only
   - `"2025-12-16"` matches the entire day

2. **DateTime fields** (`created`, `completed`, `updated`, `started`, `last_moved`, `comment_added`):
   - Store date and time
   - Comparisons are precise to the second
   - `created = "today"` matches cards created today (any time)
   - `created > "7 days ago"` is calculated from current time

3. **Relative expressions**:
   - Calculated at query execution time
   - "7 days ago" is dynamic (different value each day)
   - Use absolute dates for fixed filters

---

## Reserved Keywords

### Structural Keywords

```
group          # Group of conditions
save_as        # Save filter with name
field          # Custom field prefix
```

### Logical Operators

```
AND            # All conditions must match
OR             # At least one condition must match
NOT            # Negation (future extension)
```

### Comparison Operators

```
=              # Equals
!=             # Not equals
>              # Greater than
<              # Less than
>=             # Greater than or equal
<=             # Less than or equal
between        # Range (inclusive)
```

### String Operators

```
contains       # Contains substring
not_contains   # Does not contain substring
starts_with    # Starts with prefix
```

### List Operators

```
in             # In list
not_in         # Not in list
```

### Presence Operators

```
is             # Is (with special values)
is_not         # Is not
```

### Special Operators

```
exceeded       # Time limit exceeded
not_exceeded   # Within time limit
```

### Scope Modifiers

```
@general       # General space-wide scope
@lane          # Lane/swimlane scope
@column        # Column scope
@board         # Board scope
```

### Boolean Values

```
true           # Boolean true
false          # Boolean false
yes            # Synonym for true
no             # Synonym for false
```

### Special Values

```
null           # Null value
empty          # No value / not set
any            # Any value present
```

### Date/Time Keywords

```
today          # Current date
yesterday      # Previous day
tomorrow       # Next day
now            # Current date/time
overdue        # Past due date
ago            # Past time direction
from_now       # Future time direction
last           # Previous period
next           # Next period
```

### Time Units

```
day            # Day (singular)
days           # Days (plural)
week           # Week (singular)
weeks          # Weeks (plural)
month          # Month (singular)
months         # Months (plural)
year           # Year (singular)
years          # Years (plural)
hour           # Hour (singular)
hours          # Hours (plural)
minute         # Minute (singular)
minutes        # Minutes (plural)
```

### Standard Field Names

```
title          # Card title
customer       # Card customer/creator
member         # Card member
responsible    # Card responsible assignee
key            # User-defined card key
id             # Card ID
urgency        # Urgency flag
block_status   # Block status
tag            # Card tags
status         # Column type status
card_type      # Card type
parent_card    # Parent card reference
child_card     # Child card reference
size           # Card size/points
completed      # Completion date
created        # Creation date
last_moved     # Last movement date
updated        # Last update date
started        # Start date (moved to in_progress)
planned_start  # Planned start date
planned_end    # Planned end date
due_date       # Due date
service        # Service desk service
organization   # Service desk organization
path           # Card path (board/lane/column)
column         # Column name
board          # Board name
lane           # Lane/swimlane name
source         # Card creation source
comment_added  # Last comment date
service_desk_customer  # Service desk customer
```

### Status Values

```
queue          # Planned (column type)
in_progress    # In progress (column type)
done           # Completed (column type)
blocked        # Card is blocked
blocking       # Card blocks others
```

### Source Values

```
API            # Created via API
Telegram       # Created via Telegram
Web            # Created via web interface
Email          # Created via email
Automation     # Created by automation
Import         # Created via import
```

### Case Sensitivity Rules

- **Keywords:** Case-insensitive (`AND` = `and`, `OR` = `or`)
- **Field names:** Case-insensitive (`Title` = `title`)
- **Operators:** Case-insensitive (`CONTAINS` = `contains`)
- **String values:** Case-sensitive (`"Bug"` ≠ `"bug"`)
- **Boolean values:** Case-insensitive (`TRUE` = `true`)
- **Special values:** Case-insensitive (`EMPTY` = `empty`)

---

## Language Features

### 1. Case Sensitivity

**Keywords and identifiers:** Case-insensitive

```kql
# All equivalent
group AND { ... }
GROUP and { ... }
Group And { ... }

# All equivalent
title contains "bug"
Title CONTAINS "bug"
TITLE Contains "BUG"  # Note: value is case-sensitive!
```

**String values:** Case-sensitive

```kql
# These are different
card_type = "Bug"      # Matches exactly "Bug"
card_type = "bug"      # Matches exactly "bug"
card_type = "BUG"      # Matches exactly "BUG"
```

**Recommendation:** Use lowercase for keywords and field names for consistency.

### 2. Whitespace Handling

Whitespace (spaces, tabs, newlines) is flexible and mostly ignored:

```kql
# Compact
group AND{card_type="Bug",responsible="john@company.com"}

# Readable (recommended)
group AND {
  card_type = "Bug",
  responsible = "john@company.com"
}

# Ultra-spaced
group    AND    {
    card_type    =    "Bug"    ,
    responsible  =    "john@company.com"
}
```

**Recommendation:** Use consistent indentation (2 or 4 spaces) for nested groups.

### 3. Comments

Single-line comments start with `#`:

```kql
# This is a comment
title contains "bug"  # This is also a comment

group AND {
  # Find all high-priority bugs
  card_type = "Bug",
  field.priority = "High"
}
```

**Multi-line comments** (future extension):

```kql
/* This is a multi-line comment
   that spans multiple lines
   (not yet supported) */
```

### 4. String Escaping

Strings can use double or single quotes:

```kql
# Double quotes
title = "Bug fix"

# Single quotes
title = 'Bug fix'

# Quotes inside strings
title = "Card with \"quotes\""
title = 'Card with "quotes"'  # Easier!
```

Escape sequences:

```kql
"\n"   # Newline
"\t"   # Tab
"\r"   # Carriage return
"\\"   # Backslash
"\""   # Double quote
"\'"   # Single quote
```

### 5. Trailing Commas

Trailing commas are **allowed** in lists and groups:

```kql
# With trailing comma (recommended for multi-line)
group AND {
  card_type = "Bug",
  responsible = "john@company.com",
}

# Without trailing comma
group AND {
  card_type = "Bug",
  responsible = "john@company.com"
}
```

### 6. Implicit Parentheses

In simple cases, parentheses around groups can be omitted:

```kql
# Explicit (always valid)
group AND {
  field.priority = "High"
}

# Can be simplified to just:
field.priority = "High"
```

### 7. Number Formats

Numbers support various formats:

```kql
# Integers
size = 5
id = 12345

# Decimals
field.price = 99.99
field.rating = 4.5

# Negative numbers
field.temperature = -10
field.balance = -1000.50

# Scientific notation (future extension)
field.value = 1.5e6  # 1,500,000
```

### 8. Boolean Variations

Multiple ways to express boolean values:

```kql
# All represent TRUE
urgency = true
urgency = TRUE
urgency = yes
urgency = YES
urgency is true

# All represent FALSE
urgency = false
urgency = FALSE
urgency = no
urgency = NO
urgency is false
```

### 9. Empty and Null

Special value handling:

```kql
# Check for empty/null
parent_card is empty
responsible is null        # Same as "is empty"
due_date is_not empty

# Not the string "empty"
title = "empty"            # Matches title text
title is empty             # Checks if title is not set
```

### 10. List Syntax

Lists use square brackets:

```kql
# Simple list
tag in ["urgent", "critical", "high"]

# List with trailing comma
responsible in [
  "john@company.com",
  "jane@company.com",
  "bob@company.com",
]

# Empty list (future extension)
tag in []  # Matches nothing
```

### 11. Range Syntax

Ranges use `..` operator:

```kql
# Numeric range
size between 1..10

# Date range
created between "2025-01-01".."2025-12-31"

# With variables (future extension)
size between $min..$max
```

---

## Validation Rules

### Syntax Validation

#### Structure Validation

```kql
# ✓ Valid: Balanced braces
group AND { card_type = "Bug" }

# ✗ Invalid: Unbalanced braces
group AND { card_type = "Bug"

# ✗ Invalid: Missing operator
card_type "Bug"  # Should be: card_type = "Bug"

# ✗ Invalid: Missing comma
group AND {
  card_type = "Bug"
  responsible = "john"  # Should have comma after previous line
}
```

#### Quote Validation

```kql
# ✓ Valid: Properly quoted
title = "Bug fix"

# ✗ Invalid: Mismatched quotes
title = "Bug fix'

# ✗ Invalid: Unescaped quotes
title = "Bug "urgent" fix"  # Should be: "Bug \"urgent\" fix"
```

#### Keyword Validation

```kql
# ✓ Valid: Known keywords
group AND { card_type = "Bug" }

# ✗ Invalid: Unknown keyword
grup AND { card_type = "Bug" }  # Typo: "grup" should be "group"

# ✗ Invalid: Unknown operator
card_type equals "Bug"  # Should be: card_type = "Bug"
```

### Semantic Validation

#### Field Name Validation

```kql
# ✓ Valid: Known field
title contains "bug"

# ✗ Invalid: Unknown field
titel contains "bug"  # Typo: should be "title"

# ✗ Invalid: Missing "field." prefix for custom fields
priority = "High"  # Should be: field.priority = "High"
```

#### Operator Compatibility

```kql
# ✓ Valid: String field with string operator
title contains "bug"

# ✗ Invalid: Numeric operator on string field
title > "bug"  # String fields don't support > operator

# ✓ Valid: Date field with date operator
created > "7 days ago"

# ✗ Invalid: Contains operator on date field
created contains "2025"  # Date fields don't support contains
```

#### Type Validation

```kql
# ✓ Valid: Boolean field with boolean value
urgency = true

# ✗ Invalid: Boolean field with string value
urgency = "yes"  # Should be: urgency = yes (or = true)

# ✓ Valid: Number field with number
size = 5

# ✗ Invalid: Number field with string
size = "five"  # Should be: size = 5
```

### Logical Validation

#### Date Logic

```kql
# ✓ Valid: Future date for future field
due_date = "tomorrow"

# ⚠ Warning: Past date for future field (may be unintentional)
planned_start = "7 days ago"

# ✓ Valid: Range with correct order
created between "2025-01-01".."2025-12-31"

# ✗ Invalid: Range with reversed order
created between "2025-12-31".."2025-01-01"  # Start > End
```

#### Value Ranges

```kql
# ✓ Valid: Reasonable size range
size between 1..10

# ⚠ Warning: Unusual range (may be unintentional)
size between 1..1000

# ✓ Valid: Positive number
size > 0

# ⚠ Warning: Negative size (may be error)
size < -5
```

#### Empty Checks

```kql
# ✓ Valid: Check for empty on nullable field
parent_card is empty

# ✗ Invalid: Check for empty on required field
title is empty  # Title is always set (even if blank)

# ✓ Valid: Check for specific value
title = ""  # Empty string
```

### Scope Validation

```kql
# ✓ Valid: Scope modifier with location field
@column column = "In Progress"

# ⚠ Warning: Scope without location field (redundant)
@column card_type = "Bug"  # @column not needed here

# ✗ Invalid: Conflicting scopes
@column @lane column = "In Progress"  # Can't use both
```

### Error Messages

Good error messages should include:
1. **Location:** Line and column number
2. **Problem:** What's wrong
3. **Suggestion:** How to fix it

**Examples:**

```
Error at line 3, column 15:
  Expected operator after 'size', got 'empty'

  size empty
       ^

  Did you mean: size is empty

---

Error at line 5:
  Operator 'contains' not supported for numeric field 'size'

  size contains 5
       ^^^^^^^^

  Suggestion: Use comparison operators like =, >, <, between

---

Error at line 2:
  Unknown field: 'priorty'

  field.priorty = "High"
        ^^^^^^^

  Did you mean: field.priority?

---

Error at line 4:
  Date parse error in relative expression

  created > "7 day ago"
              ^^^^^^^^

  Did you mean: "7 days ago" (plural)?
```

---

## Comparison with Other Query Languages

### KQL vs JQL (Jira Query Language)

| Feature | KQL | JQL |
|---------|-----|-----|
| **Syntax Style** | Hierarchical blocks | SQL-like single line |
| **Readability** | High (multi-line structure) | Low (complex in one line) |
| **Nesting** | Native block syntax | Parentheses |
| **Date Syntax** | Natural ("7 days ago") | Functions (startOfDay(-7d)) |
| **Custom Fields** | `field.name` prefix | `cf[ID]` or special quotes |
| **Scope** | `@scope` modifiers | Separate queries |
| **Learning Curve** | Gentle | Steep |
| **IDE Support** | Excellent (block-based) | Limited (string-based) |

**JQL Example:**

```jql
project = "PRJ" AND (type = "Bug" OR priority = "High")
  AND assignee = "john"
  AND created >= -7d
  AND status != "Done"
```

**KQL Equivalent:**

```kql
group AND {
  group OR {
    card_type = "Bug",
    field.priority = "High"
  },
  responsible = "john@company.com",
  created > "7 days ago",
  status != "done"
}
```

**Why KQL is better:**
- Clear hierarchical structure
- No need to memorize function names
- Natural language for dates
- Better for complex nested conditions
- Easier to modify and maintain

### KQL vs GitHub Search Syntax

| Feature | KQL | GitHub |
|---------|-----|--------|
| **Syntax** | Structured blocks | Space-separated qualifiers |
| **Grouping** | `group AND/OR { }` | Implicit AND, OR operator |
| **Fields** | Explicit names | Qualifier prefixes (is:, label:) |
| **Dates** | Natural language | Fixed syntax (>2025-12-01) |
| **Nesting** | Multi-level blocks | Limited |
| **Scopes** | `@scope` modifiers | repo:, org: prefixes |
| **Custom Fields** | Supported | Not supported |

**GitHub Example:**

```
is:issue is:open label:bug assignee:john created:>2025-12-01 -label:duplicate
```

**KQL Equivalent:**

```kql
group AND {
  card_type = "Issue",
  status = "in_progress",
  tag = "bug",
  responsible = "john@company.com",
  created > "2025-12-01",
  tag not_in ["duplicate"]
}
```

**Why KQL is different:**
- More explicit (no implicit AND)
- Better support for complex nesting
- Custom field support
- Clearer operator semantics

### KQL vs SQL WHERE Clauses

| Feature | KQL | SQL WHERE |
|---------|-----|-----------|
| **Purpose** | User-facing queries | Database queries |
| **Syntax** | Block-based | Expression-based |
| **Operators** | Natural language | SQL operators |
| **Dates** | "7 days ago" | DATEADD functions |
| **Nesting** | Blocks | Parentheses |
| **NULL handling** | `is empty` | `IS NULL` |

**SQL Example:**

```sql
WHERE card_type = 'Bug'
  AND (priority = 'High' OR tag LIKE '%critical%')
  AND responsible = 'john@company.com'
  AND created >= DATE_SUB(NOW(), INTERVAL 7 DAY)
```

**KQL Equivalent:**

```kql
group AND {
  card_type = "Bug",
  group OR {
    field.priority = "High",
    tag contains "critical"
  },
  responsible = "john@company.com",
  created > "7 days ago"
}
```

**Why KQL is better for end users:**
- No need to understand SQL syntax
- More readable for non-technical users
- Natural date expressions
- No need to know database schema

### Summary: Why Block Syntax?

**Advantages of block syntax (KQL) over line-based (JQL/GitHub):**

1. **Visual Hierarchy:** Nesting is immediately apparent through indentation
2. **Easier Editing:** Add/remove conditions without breaking syntax
3. **Better Errors:** Error messages can point to specific blocks
4. **IDE Support:** Autocomplete works better with structured blocks
5. **Maintenance:** Large queries are easier to understand months later
6. **Cognitive Load:** Brain processes hierarchical structures better than deeply nested parentheses

**When line-based is better:**
- Very simple queries (1-2 conditions)
- Quick ad-hoc searches
- Typing in a single-line search box

**KQL approach:**
- Optimized for complex, saved filters
- Designed for text editor or dedicated query builder
- Prioritizes maintainability over brevity

---

## Extension Points

This section describes potential future extensions to KQL that maintain backward compatibility.

### 1. Functions

Add support for function calls in expressions:

```kql
# Date functions
created > dateAdd("today", -7, "days")
due_date = endOfWeek()
completed between startOfMonth()..endOfMonth()

# String functions
title = toLowerCase("BUG FIX")
field.email = normalize("USER@EXAMPLE.COM")
responsible = currentUser()

# Aggregate functions (for dashboards/reports)
count(cards where status = "done") > 10
avg(field.story_points) > 5
sum(field.hours_spent) < 100
```

**Grammar addition:**

```ebnf
function_call = identifier "(" [argument_list] ")" ;
argument_list = value ("," value)* ;
```

### 2. Variables

Define reusable values:

```kql
# Define variables
$high_priority = field.priority in ["High", "Critical"]
$team_leads = ["john@company.com", "jane@company.com", "bob@company.com"]
$last_sprint = created between "2 weeks ago".."1 week ago"

# Use in queries
group AND {
  $high_priority,
  responsible in $team_leads,
  $last_sprint
}
```

**Grammar addition:**

```ebnf
variable_definition = "$" identifier "=" value ;
variable_reference = "$" identifier ;
```

### 3. Macros

Define reusable query fragments:

```kql
# Define macro
macro active_bugs {
  group AND {
    card_type = "Bug",
    status != "done"
  }
}

macro overdue {
  due_date exceeded
}

# Use macro
group AND {
  @active_bugs,
  @overdue,
  responsible = "john@company.com"
}
```

**Grammar addition:**

```ebnf
macro_definition = "macro" identifier "{" filter_expression "}" ;
macro_reference = "@" identifier ;
```

### 4. Subqueries

Reference other queries or query results:

```kql
# Find cards blocked by high-priority bugs
group AND {
  block_status = "blocked",
  blocked_by in (
    query {
      card_type = "Bug",
      field.priority = "High"
    }
  )
}

# Cards with same responsible as card #123
responsible = (card(123).responsible)
```

**Grammar addition:**

```ebnf
subquery = "query" "{" filter_expression "}" ;
card_reference = "card" "(" card_id ")" "." field_name ;
```

### 5. Named Parameters

For reusable parameterized queries:

```kql
# Define query with parameters
query my_team_bugs($team: user[], $since: date) {
  group AND {
    card_type = "Bug",
    responsible in $team,
    created > $since
  }
}

# Call with arguments
my_team_bugs(
  team: ["john@company.com", "jane@company.com"],
  since: "1 week ago"
)
```

### 6. Regular Expressions

For advanced text matching:

```kql
# Match pattern
title matches /^(BUG|FEAT):.+/

# Case-insensitive
title matches /urgent/i

# Not matching
title not_matches /test|draft/

# Extract and compare
field.version matches /^(\d+)\./ and $1 > 2
```

**Grammar addition:**

```ebnf
regex_literal = "/" regex_pattern "/" [regex_flags] ;
regex_pattern = [^/]+ ;
regex_flags = "i" | "m" | "s" | "g" ;
```

### 7. Conditional Expressions

Ternary operator for computed values:

```kql
# Field based on condition
field.status_label = (
  status = "done" ? "Completed" :
  status = "in_progress" ? "Active" :
  "Waiting"
)
```

### 8. Imports

Organize queries across files:

```kql
# In shared.kql
macro team_members {
  responsible in ["john@company.com", "jane@company.com"]
}

# In myquery.kql
import "shared.kql"

group AND {
  @team_members,
  card_type = "Bug"
}
```

### 9. Templates

Query templates with placeholders:

```kql
# Template definition
template cards_by_user_and_type(user, type) {
  group AND {
    responsible = {{user}},
    card_type = {{type}}
  }
}

# Template usage
cards_by_user_and_type("john@company.com", "Bug")
```

### 10. Operators Extension

Additional operators for specific use cases:

```kql
# Fuzzy matching
title ~= "bug"  # Fuzzy match

# Array contains
tag has_any ["urgent", "critical"]  # At least one tag
tag has_all ["urgent", "verified"]  # All tags present

# Case-insensitive comparison
title =~ "BUG FIX"  # Case-insensitive equals

# Null-safe comparison
field.optional_field ?= "value"  # Only match if field exists
```

---

## Implementation Notes

This section provides guidance for implementing KQL, without prescribing specific implementation details.

### 1. Independence from API

**Important:** KQL specification is independent of Kaiten's internal API structure.

Implementations should:
- Parse KQL into an Abstract Syntax Tree (AST)
- Transform AST to whatever internal format is needed (API calls, database queries, etc.)
- Not expose API details in error messages or documentation

**Example transformation flow:**

```
KQL Text → Lexer → Parser → AST → Validator → [API Transformer] → API Request
                                                 ↓
                                            [SQL Generator] → Database Query
                                                 ↓
                                            [Other formats...] → ...
```

### 2. Parser Architecture

**Recommended approach:**

1. **Lexer (Tokenizer):**
   - Convert text into tokens (keywords, operators, strings, numbers)
   - Handle whitespace and comments
   - Track line/column positions for errors

2. **Parser:**
   - Build AST from tokens
   - Use recursive descent or parser generator
   - Validate syntax structure

3. **Semantic Analyzer:**
   - Validate field names against schema
   - Check operator compatibility
   - Type checking

4. **Optimizer:**
   - Simplify redundant conditions
   - Flatten single-item groups
   - Constant folding

5. **Code Generator:**
   - Transform AST to target format (API, SQL, etc.)

### 3. Error Reporting

Good error messages should:

- Show **exact location** (line and column)
- **Highlight** the problematic code
- **Explain** what's wrong
- **Suggest** how to fix it
- Include **context** (surrounding lines)

**Example implementation:**

```
Error at line 5, column 12:
  3 | group AND {
  4 |   card_type = "Bug",
  5 |   field.priorty = "High"
                ^^^^^^^
  6 | }

  Unknown custom field: 'priorty'

  Did you mean: field.priority?

  Available fields:
    - field.priority
    - field.severity
    - field.status
```

### 4. Autocomplete Support

Implementations should provide context-aware autocomplete:

**Field name autocomplete:**
- After typing `fi` → suggest `field.`
- After typing `field.` → show all custom fields
- After typing `res` → suggest `responsible`

**Operator autocomplete:**
- After `size ` → suggest `=`, `>`, `<`, `between`, `is`
- After `title ` → suggest `=`, `contains`, `starts_with`

**Value autocomplete:**
- After `card_type = ` → suggest known card types
- After `responsible = ` → suggest user list
- After `status = ` → suggest `"queue"`, `"in_progress"`, `"done"`

**Date autocomplete:**
- After `created > ` → suggest `"today"`, `"yesterday"`, `"7 days ago"`

### 5. Syntax Highlighting

Recommended color scheme:

- **Keywords** (group, AND, OR): Bold blue
- **Field names**: Dark blue
- **Operators** (=, >, contains): Purple
- **Strings**: Green
- **Numbers**: Orange
- **Dates**: Teal
- **Comments**: Gray
- **Scope modifiers** (@general): Magenta

### 6. Bidirectional Sync (Query ↔ Visual UI)

For integration with visual filter builders:

**Query → UI:**
1. Parse KQL to AST
2. Map AST nodes to UI components
3. Render visual representation

**UI → Query:**
1. Capture UI state
2. Generate canonical KQL representation
3. Format with proper indentation

**Challenges:**
- Preserve user formatting (comments, indentation)
- Handle queries that can't be represented visually
- Sync in real-time without disrupting user

### 7. Saved Filters

Implementations should support:

- **Naming:** `save_as "Filter Name"`
- **Storage:** Save KQL text with metadata (author, created date, etc.)
- **Sharing:** Allow filters to be shared across users/teams
- **Versioning:** Track filter modifications over time
- **Templates:** Allow filters with placeholders

### 8. Performance Considerations

**Query Optimization:**
- Cache frequently used queries
- Index fields commonly used in filters
- Optimize date calculations (pre-compute "7 days ago")
- Batch API requests when possible

**UI Performance:**
- Debounce autocomplete requests
- Lazy-load large field/value lists
- Stream results for large datasets

### 9. Testing Strategy

**Unit Tests:**
- Lexer: tokenization correctness
- Parser: AST generation
- Validator: error detection
- Code generator: output correctness

**Integration Tests:**
- End-to-end query execution
- API transformation accuracy
- Error message quality

**Test Cases:**
- All examples from this specification
- Edge cases (empty groups, nested conditions)
- Error conditions (invalid syntax, unknown fields)
- Performance (large queries, complex nesting)

### 10. Documentation

Provide for users:
- **Quick Start Guide:** Simple examples to get started
- **Field Reference:** Complete list of filterable fields
- **Operator Reference:** All operators with examples
- **Cookbook:** Common query patterns
- **Migration Guide:** Converting from visual filters

Provide for developers:
- **Grammar Specification:** Complete EBNF
- **API Documentation:** Transformation to internal format
- **Extension Guide:** How to add new operators/fields

### 11. Backward Compatibility

When extending KQL:
- **Never** remove or change existing keywords
- **Never** change operator semantics
- **Always** make new features opt-in
- **Always** support old queries indefinitely
- **Version** the specification (v1.0, v1.1, v2.0)

### 12. Localization

For non-English users:
- **Field names:** Always use English in queries (consistency)
- **Keywords:** Support localized keywords as aliases
- **Error messages:** Translate error messages to user's language
- **Documentation:** Provide translated docs

**Example:**

```kql
# English (canonical)
group AND { card_type = "Bug" }

# Russian (alias)
группа И { card_type = "Bug" }  # "группа" maps to "group", "И" maps to "AND"
```

---

## Appendix A: Complete Grammar (EBNF)

```ebnf
(* ============================================ *)
(* KAITEN QUERY LANGUAGE (KQL) - COMPLETE GRAMMAR *)
(* Version: 1.0 *)
(* ============================================ *)

(* --- TOP LEVEL --- *)
query = filter_expression | group_expression ;

(* --- FILTER EXPRESSIONS --- *)
filter_expression = [scope_modifier] field_name operator value [save_modifier] [comment] ;

group_expression = ["@" scope_name] "group" clause_type "{" filter_list "}" [save_modifier] [comment] ;

filter_list = filter_item ("," filter_item)* [","] ;
filter_item = filter_expression | group_expression ;

(* --- SCOPE --- *)
scope_modifier = "@" scope_name ;
scope_name = "general" | "lane" | "column" | "board" ;

(* --- CLAUSE TYPES --- *)
clause_type = "AND" | "OR" ;

(* --- MODIFIERS --- *)
save_modifier = "save_as" string_literal ;
comment = "#" [^\n]* ;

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

quoted_date_string = string_literal ;

relative_date = number time_unit direction ;

time_unit = "day" | "days" | "week" | "weeks" | "month" | "months"
          | "year" | "years" | "hour" | "hours" | "minute" | "minutes" ;

direction = "ago" | "from_now" ;

special_date = "today" | "yesterday" | "tomorrow" | "now" | "overdue"
             | "last_week" | "last_month" | "last_year"
             | "next_week" | "next_month" | "next_year" ;

(* --- LISTS AND RANGES --- *)
list_value = "[" [value ("," value)* [","]] "]" ;

range_value = value ".." value ;

(* --- PRIMITIVES --- *)
identifier = letter (letter | digit | "_")* ;

letter = "a".."z" | "A".."Z" ;

digit = "0".."9" ;

escape_sequence = "\\" ( "n" | "t" | "r" | "\\" | '"' | "'" ) ;
```

---

## Appendix B: Field Quick Reference

| Field | Type | Common Operators | Example |
|-------|------|------------------|---------|
| `title` | string | `contains`, `=` | `title contains "bug"` |
| `responsible` | user | `=`, `in`, `is` | `responsible = "john@company.com"` |
| `card_type` | string | `=`, `in` | `card_type in ["Bug", "Task"]` |
| `status` | enum | `=`, `!=` | `status = "in_progress"` |
| `created` | date | `>`, `<`, `between` | `created > "7 days ago"` |
| `due_date` | date | `<`, `exceeded` | `due_date exceeded` |
| `size` | number | `=`, `>`, `between` | `size between 1..10` |
| `tag` | string | `in`, `contains` | `tag in ["urgent", "critical"]` |
| `field.*` | varies | varies | `field.priority = "High"` |

---

## Appendix C: Operator Quick Reference

| Operator | Types | Example |
|----------|-------|---------|
| `=` | all | `size = 5` |
| `!=` | all | `status != "done"` |
| `>` | number, date | `size > 3` |
| `<` | number, date | `created < "today"` |
| `between` | number, date | `size between 1..10` |
| `contains` | string | `title contains "bug"` |
| `not_contains` | string | `title not_contains "test"` |
| `starts_with` | string | `title starts_with "FEAT"` |
| `in` | string, user, enum | `tag in ["urgent", "critical"]` |
| `not_in` | string, user, enum | `status not_in ["done"]` |
| `is empty` | all nullable | `parent_card is empty` |
| `is_not empty` | all nullable | `responsible is_not empty` |
| `exceeded` | date (due_date) | `due_date exceeded` |
| `not_exceeded` | date (due_date) | `due_date not_exceeded` |

---

## Appendix D: Common Query Patterns

### Pattern: Active Work for User

```kql
group AND {
  responsible = "<user_email>",
  status in ["queue", "in_progress"]
}
```

### Pattern: Overdue Items

```kql
group AND {
  due_date exceeded,
  status != "done"
}
```

### Pattern: Recent High-Priority Bugs

```kql
group AND {
  card_type = "Bug",
  field.priority in ["High", "Critical"],
  created > "7 days ago"
}
```

### Pattern: Stale Cards

```kql
group AND {
  status = "in_progress",
  updated < "14 days ago"
}
```

### Pattern: Sprint Ready Stories

```kql
group AND {
  card_type = "Story",
  field.estimate is_not empty,
  parent_card is empty,
  tag contains "ready"
}
```

---

## Document Metadata

**Version:** 1.0
**Date:** 2025-12-16
**Author:** Claude (Anthropic)
**Status:** Draft Specification
**License:** Documentation purposes

**Change Log:**
- 2025-12-16: Initial specification (v1.0)

**Feedback:**
For questions, suggestions, or corrections, please contact the Kaiten development team.

---

**End of Specification**
