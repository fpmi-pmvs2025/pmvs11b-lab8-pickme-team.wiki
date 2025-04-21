# Database Overview

## Basic Structure
- **Database**: SQLite database named `records.db`
- **Table**: Single table `records` storing game scores
- **Fields**: 
  - `id` (auto-incrementing primary key)
  - `score` (integer)

## Key Features
- Stores and retrieves game high scores
- Shows top 10 scores in descending order
- Simple and efficient implementation
- Asynchronous loading of records

## Implementation
- Uses `SQLiteOpenHelper` for database management
- Two main operations:
  1. `insertRecord(int score)` - Saves new scores
  2. `getTopRecords()` - Retrieves top 10 scores

## Usage
- Used in `RecordsActivity` to display high scores
- Scores are loaded asynchronously with a progress indicator
- Simple UI showing ranked list of scores

## Technical Details
- Database version: 1
- Basic upgrade strategy (drop and recreate)
- Thread-safe operations
- Proper resource management

## Database Scheme
<img src="https://github.com/fpmi-pmvs2025/pmvs11b-lab8-pickme-team/blob/main/docs/pics/db.png" alt="db_scheme" width="50%" />
