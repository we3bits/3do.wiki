# Overview

3do is a to-do/task management app built around the [3-3-3 technique](https://www.inc.com/jeff-haden/want-to-be-more-productive-without-the-grind-try-the-3-3-3-technique/90986379): 3 hours on major task; 3 smaller tasks; 3 maintenance tasks. 

## Tech Stack
- NextJS
- Mongo?

## Data "Schema"

### Tasks
- id (pkey)
- title (varchar 255)
- description (text)
- task_type (enum(1,2,3))
- completed_at (timestamp)
- created_at (timestamp, not null)
- updated_at (timestamp, not null)
- created_by (int, fk to user_id) <- later version with auth/users
- assigned_to (int, fk to user_id) <- later version with auth/users









