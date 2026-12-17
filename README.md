# Aegis Intelligence Database

Aegis Intelligence Database (AID) is a Flask and MySQL application set in the fictional **One Piece** universe. It organizes people, pirate crews, marine officers, geography, ships, bounties, and intelligence records through a relational schema and a browser interface.

Developed during Computer Science and Engineering coursework at **IIIT Hyderabad**, this team project demonstrates relational design, SQL, database operations, integrity constraints, and database application development. The implementation contains **20 tables**, **19 core operations**, and **4 additional administrator utilities**. It is an academic demonstration with the limitations documented below.

## Problem and motivation

Intelligence records connect characters, organizations, locations, incidents, and historical bounties. AID makes those relationships queryable: users can locate people by name or ability, inspect ship logs, compare bounties, summarize crews and regions, and maintain selected records. The domain provides practical examples of subtype mapping, many-to-many associations, dependent histories, and relationships involving multiple entities.

## Features and application architecture

The interface groups operations into Intelligence, Tactical Analysis, and Command Operations hubs. A separate administrator console provides table inspection and destructive database utilities. Login distinguishes `marine` and `admin` application roles.

```mermaid
flowchart LR
    Browser[Browser: HTML / CSS / JavaScript] --> Flask[Flask routes and sessions: app.py]
    Flask --> Templates[Jinja2 templates]
    Templates --> Browser
    Flask --> Utility[DatabaseConnection: db_utils.py]
    Utility --> Driver[PyMySQL: parameterized raw SQL]
    Driver --> MySQL[(MySQL: mini_world_db)]
```

`app.py` handles requests, validation, SQL construction, and rendering. `db_utils.py` opens one global connection, executes SQL with dictionary cursors, and handles driver errors. There is no ORM. Startup prompts for a database password before starting Flask.

## Database design

[src/schema.sql](src/schema.sql) is the source of truth for the implemented schema. [phase3.pdf](phase3.pdf) documents the earlier relational model, ER mapping, and normalization reasoning. The report describes 23 relations and composite keys for encounters and reports; the SQL creates **20 tables** and uses surrogate keys for those two entities. This README follows the SQL.

### Entity-relationship diagram

Relationships below follow the actual foreign keys. Optional parent links reflect nullable foreign keys; the log-to-report relationship uses a composite reference.

```mermaid
erDiagram
    Sea_Region ||--o{ Island : contains
    Island o|--o{ Person : home
    Person ||--o{ Person_Abilities : has
    Person ||--o| Pirate : subtype
    Person ||--o| Marine_Officer : subtype
    Person ||--o| Civilian : subtype
    Person o|--o{ Faction : leads
    Person o|--o{ Ship : captains
    Crew o|--o{ Ship : owns
    Person ||--o{ Bounty_Record : history
    Ship ||--o{ Log_Entry : records
    Person ||--o{ Membership : joins
    Crew ||--o{ Membership : includes
    Devil_Fruit ||--o| Devil_Fruit_Possession : possession
    Person o|--o| Devil_Fruit_Possession : possesses
    Crew ||--o{ Allegiance : declares
    Faction ||--o{ Allegiance : receives
    Island ||--o| Territory : territory
    Faction o|--o{ Territory : controls
    Crew o|--o{ Territory : controls
    Event o|--o{ Encounter : event
    Crew o|--o{ Encounter : crew
    Marine_Officer o|--o{ Encounter : marine
    Island o|--o{ Encounter : location
    Marine_Officer o|--o{ Intelligence_Report : reports
    Person o|--o{ Intelligence_Report : target
    Island o|--o{ Intelligence_Report : location
    Log_Entry o|--o{ Intelligence_Report : source
```

### Schema overview

`PK` means primary key; `FK` means foreign key. Parenthesized key groups are composite. Referenced columns use matching identifiers unless specified otherwise.

| Table | Keys and references | Other attributes |
| --- | --- | --- |
| `Sea_Region` | PK `Region_ID` | `Region_Name` (required, unique), `Threat_Level` |
| `Island` | PK `Island_ID`; required FK `Region_ID` → `Sea_Region` | `Island_Name` (required), `Climate`, `Population`, `Latitude`, `Longitude` |
| `Devil_Fruit` | PK `Fruit_ID` | `Fruit_Name` (required, unique), required `Type` enum, `Description`, `is_Awakened` (default false) |
| `Event` | PK `Event_ID` | `Event_Name` (required), `Start_Date`, `End_Date` |
| `Person` | PK `Person_ID`; FK `Home_Island_ID` → `Island` | `First_Name` (required), `Last_Name`, `Date_of_Birth`, required `Status` enum (default `Unknown`) |
| `Person_Abilities` | PK (`Person_ID`, `Ability`); FK → `Person` | One row per person's ability |
| `Pirate` | PK/FK `Person_ID` → `Person` | `Infamy_Level` |
| `Marine_Officer` | PK/FK `Person_ID` → `Person` | `Rank` (required), `Service_Number` (unique) |
| `Civilian` | PK/FK `Person_ID` → `Person` | `Occupation` |
| `Faction` | PK `Faction_ID`; FK `Leader_ID` → `Person` | `Faction_Name` (required, unique), `Ideology` |
| `Crew` | PK `Crew_ID` | `Crew_Name` (required, unique), `Date_Formed`, `Status` |
| `Ship` | PK `Ship_ID`; FKs `Owning_Crew_ID` → `Crew`, `Captain_ID` → `Person` | `Ship_Name` (required), `Class`, `Commission_Date` |
| `Bounty_Record` | PK (`Person_ID`, `Record_Version`); FK → `Person` | Required `Issue_Date`, `Amount`; `Last_Seen_Location`, `Photo_URL`; check `Amount >= 0` |
| `Log_Entry` | PK (`Ship_ID`, `Log_Timestamp`); FK → `Ship` | `Entry_Text`, `Latitude`, `Longitude` |
| `Membership` | PK (`Person_ID`, `Crew_ID`); FKs → `Person`, `Crew` | `Role` |
| `Devil_Fruit_Possession` | PK/FK `Fruit_ID` → `Devil_Fruit`; nullable unique FK `Person_ID` → `Person` | At most one row per fruit and per non-null person |
| `Allegiance` | PK (`Crew_ID`, `Faction_ID`); FKs → `Crew`, `Faction` | Crew–faction association |
| `Territory` | PK/FK `Island_ID` → `Island`; nullable FKs `Faction_ID` → `Faction`, `Crew_ID` → `Crew` | `Date_Acquired`, `Control_Level` |
| `Encounter` | PK `Encounter_ID`; nullable FKs `Event_ID` → `Event`, `Crew_ID` → `Crew`, `Marine_ID` → `Marine_Officer.Person_ID`, `Island_ID` → `Island` | `Description` |
| `Intelligence_Report` | PK `Report_ID`; nullable FKs `Marine_ID` → `Marine_Officer.Person_ID`, `Target_Person_ID` → `Person`, `Island_ID` → `Island`; composite FK (`Ship_ID`, `Log_Timestamp`) → `Log_Entry` | `Report_Content` |

Standalone integer identifiers use `AUTO_INCREMENT`; subtype keys reuse the parent identifier. Composite keys prevent duplicate ability, membership, allegiance, bounty-version, and ship-timestamp combinations.

### Relationships, normalization, and indexing

- **Subtype mapping:** separate `Pirate`, `Marine_Officer`, and `Civilian` tables store specialized attributes. A person may occupy multiple subtypes or none; disjointness and total specialization are not enforced.
- **Many-to-many associations:** `Membership` connects people and crews, with a role per pair. `Allegiance` connects crews and factions. `Person_Abilities` separates a multivalued attribute into rows.
- **Dependent records:** bounty versions belong to a person; log entries belong to a ship. Their composite keys identify records within each owner.
- **Optional relationships:** people can lack home islands, ships can lack owners or captains, and factions can lack leaders. `Leader_ID` is not unique: a person may lead several factions.
- **Normalization choices:** names and coordinates occupy separate columns; abilities and associations use separate relations; aggregate bounty values are calculated. These demonstrate normalization techniques. The report's 3NF discussion concerns its design model and is not a formal verification of all dependencies in the implemented schema.
- **Indexes:** DDL declares primary and unique keys, with no explicit secondary indexes or query-specific tuning. InnoDB requires supporting foreign-key indexes and creates them when necessary. No query-plan analysis or performance benchmarks are provided.

## Supported database operations

The **19 core operation handlers** comprise **7 retrieval**, **3 analytical**, and **9 command** operations. Filters and supporting dropdown queries are part of their handlers. Authentication, navigation, and error pages are excluded; four admin utilities are counted separately.

### Intelligence: 7 retrieval operations

| Operation | Tables | Database behavior |
| --- | --- | --- |
| Devil Fruit Encyclopedia | `Devil_Fruit`, `Devil_Fruit_Possession`, `Person` | Left joins expose owner details; filters by type, awakening, and active/absent owner; fixed sorting choices. |
| Marine Directory | `Person`, `Marine_Officer` | Joins officer details; optional exact rank filter; rank ordering through `CASE`. |
| Bounty Index | `Person`, `Pirate`, `Bounty_Record` | Lists pirates and their latest bounty version; missing amounts display as zero. |
| Will of D. Search | `Person`, three subtype tables, `Bounty_Record` | Matches `D.` or `D ` in names; derives a role and includes latest bounty. |
| Ability Search | `Person_Abilities`, `Person`, `Pirate`, `Marine_Officer` | Lists distinct abilities and searches ability text by substring. |
| Log Search | `Log_Entry`, `Ship`, `Crew` | Searches entry text by keyword; returns ship, crew, coordinates, and timestamp. |
| Pirate Search | `Person`, `Pirate`, `Membership`, `Crew`, `Island`, `Sea_Region`, `Bounty_Record` | Selects one mode: name substring, bounty range, or home sea region; includes latest bounty and crew. Multiple memberships can produce multiple rows per person. |

### Tactical analysis: 3 analytical operations

| Operation | Tables | Database behavior |
| --- | --- | --- |
| Crew Valuation | `Crew`, `Membership`, `Pirate`, `Bounty_Record` | Groups a selected crew, counts distinct members, and computes `SUM`, `AVG`, `MAX`, `MIN` of latest pirate bounties. Members without bounties still count as members but contribute no amount. |
| Island Census | `Sea_Region`, `Island` | Left join preserves empty regions; groups island count, total/average population, and distinct climates using `GROUP_CONCAT`. |
| Most Wanted | `Person`, `Bounty_Record` | Scalar `MAX(Amount)` subquery and `LIMIT 1`; considers all historical records, without restricting to pirates, and returns one result if tied. |

### Command operations: 9 write workflows

Each write below uses `execute_update`, which commits a successful statement and rolls back on a PyMySQL error. Preliminary reads and subsequent writes do not form one atomic workflow.

| Operation | Tables changed | Validation and interaction |
| --- | --- | --- |
| Register Criminal | `Person`, `Pirate`, optionally `Membership` | Requires first name; inserts person, retrieves `LAST_INSERT_ID()`, inserts subtype and optional membership. Inserts commit independently. |
| Issue Bounty | `Bounty_Record` | Requires person and nonnegative integer amount; rejects an existing bounty; inserts version 1. UI lists pirates without bounties. Database requires issue date. |
| Log Devil Fruit | `Devil_Fruit` | Requires name and valid fruit type; checks duplicate name, inserts, and retrieves `LAST_INSERT_ID()`. Unique name constraint also applies. |
| Consume / Transfer Fruit | `Devil_Fruit_Possession` | Checks destination person exists and has no fruit; updates ownership of an existing possession row. Does not create initial possession for a new fruit. |
| Update Bounty | `Bounty_Record` | Validates nonnegative integer amount; inserts version `MAX(Record_Version) + 1`, retaining history. Database requires issue date. |
| Revoke Bounty | `Bounty_Record` | Checks an existing bounty, then deletes **all versions** for the person. |
| Remove Log Entry | `Log_Entry` | Requires ship and timestamp; checks existence and deletes by composite key. Referencing reports retain their rows with both log-reference columns null. |
| Remove Fruit Possession | `Devil_Fruit_Possession` | Checks existence and deletes association; preserves fruit and person. |
| Change Person Status | `Person` | Looks up person, updates status, and checks affected-row count. Database enum constrains statuses. |

### Administrator utilities: 4 additional operations

| Utility | Database interaction |
| --- | --- |
| View Tables | `SHOW TABLES`, then `COUNT(*)` per table. |
| Buster Call | Requires confirmation token; disables foreign-key checks, drops all discovered tables individually, and reenables checks. |
| Truncate Table | Interpolates supplied table name into `TRUNCATE TABLE`, temporarily disabling foreign-key checks. |
| Alter Schema | Executes supplied DDL beginning with `ALTER`, `CREATE INDEX`, or `DROP INDEX`. This is a prefix check, not SQL parsing. |

These utilities can destroy data or invalidate the documented schema; they are not required for setup.

## Query implementation

Ordinary search and write values use PyMySQL `%s` placeholders and separate parameter tuples, including `LIKE` patterns. Dynamic filters use fixed SQL fragments; encyclopedia sorting selects fixed branches. This demonstrates parameterized data values without establishing injection protection for every SQL path.

Queries demonstrate inner/left joins, correlated `MAX(Record_Version)` subqueries, `NOT IN` eligibility checks, `DISTINCT`, grouping, aggregates, `CASE`, `COALESCE`, and `CONCAT`. Highest version defines current bounty rather than latest issue date; Most Wanted instead uses historical amounts.

Admin truncation directly interpolates a request-supplied identifier. Table inspection and dropping interpolate database-discovered names. Schema alteration accepts SQL text. These paths differ from parameterized value queries.

## Transaction management

- The connection sets `autocommit=False`. `execute_update` commits after each successful write; on `pymysql.Error`, it rolls back and returns `-1`.
- Registration is a multi-table workflow, **not an atomic transaction**. A later failure cannot undo earlier commits. There is no route-level transaction wrapper, savepoint, or explicit locking.
- Bounty allocation reads the maximum version before insertion. Concurrent requests can choose the same version; the composite key rejects duplicates, but there is no retry protocol.
- Read helpers do not explicitly commit or roll back. One global connection is shared rather than using request-scoped connections or a pool, limiting concurrent use.
- `execute_ddl` calls commit on success and rollback on driver errors. MySQL DDL such as `DROP`, `TRUNCATE`, and `ALTER` can implicitly commit; the admin workflows are not reversible transactions.

## Data integrity and security

**Database enforcement:** primary/composite keys, unique constraints, foreign keys, required columns, enums, and `Amount >= 0` protect specific invariants. Person statuses are `Active`, `Deceased`, `Captured`, or `Unknown`; fruit types are `Paramecia`, `Zoan`, or `Logia`. Use MySQL 8.0.16+ for enforced checks and InnoDB for foreign-key enforcement; the DDL does not explicitly select a storage engine.

`ON DELETE CASCADE` removes dependent subtype, ability, association, bounty, log, encounter, and report rows where specified. `ON DELETE SET NULL` preserves people after home-island deletion, factions after leader deletion, ships after owner/captain deletion, territories after controller deletion, and reports after source-log deletion. The island-to-region FK has `ON UPDATE CASCADE`; other FKs do not declare update cascading. Region deletion is restricted while islands reference it.

**Application validation:** handlers check selected required fields, numeric conversions, duplicate names, bounty existence, possession eligibility, and record existence. Dropdowns guide users but do not replace validation. Bounties and memberships reference `Person`, so the database does not require the person to be a pirate.

**Authentication and authorization:** login checks a hardcoded user dictionary and stores identity and role in Flask's signed session cookie. Admin routes require `admin`; the marine dashboard requires `marine`. Core operation routes require login only, so both authenticated roles can access them directly. These are application roles, not distinct MySQL users or grants.

**Existing security concerns:**

- `src/app.py` embeds plaintext application passwords and a static Flask signing key. `src/setup.sh` also prints login credentials. Values are intentionally omitted here; public credentials and the signing key cannot be treated as secrets.
- The MySQL password is entered using a hidden `getpass` prompt. Connection configuration fixes host to `localhost`, user to `root`, and database to `mini_world_db`; application roles share that privileged connection.
- No password hashing or CSRF protection is implemented. Startup enables debug mode and binds to `0.0.0.0`.
- Raw admin SQL and unvalidated identifier interpolation present additional risks. Admin utilities bypass foreign-key checks and can leave inconsistent data.
- Driver errors go to stderr, and many command handlers display validation exceptions. Most write handlers ignore the helper's `-1` result and can display success after database failure. Some exception text is exposed to users.

These findings describe the implementation; documentation work does not fix them.

## Technology stack

| Component | Technology |
| --- | --- |
| Database | MySQL 8.0; use 8.0.16+ for enforced checks |
| Application | Python 3, Flask 3.0.0 |
| Driver | PyMySQL 1.1.0, raw SQL, dictionary cursors |
| Presentation | Jinja2, HTML, CSS, JavaScript; Bootstrap 5.3.0 from CDN |
| Setup/data | Bash helper, SQL DDL and seeds, existing Python data generator |

## Repository structure

```text
README.md                    Project documentation
phase3.pdf                   Relational model and normalization report
src/
  app.py                     Routes, sessions, SQL, startup
  db_utils.py                Connection and execution helpers
  schema.sql                 Database recreation and 20-table DDL
  populate.sql               Existing sample data
  populate.sql.backup        Older seed backup
  generate_populate.py        Data generator; not needed for setup
  requirements.txt           Pinned direct Python dependencies
  setup.sh                   Interactive helper (run from src/)
  templates/                 Shared, hub, operation, admin templates
  media/                     Included image asset
```

The seed backup and local `.specstory/` tooling directory are not required at runtime and are repository-hygiene review candidates. No files have been deleted. The existing generator is unnecessary when using the supplied seed SQL.

## Prerequisites and setup

Use Python 3.8+ (Flask 3.0's minimum), `pip`, and a running local MySQL server and client. The application expects password-based local MySQL `root` access. Socket-only root authentication needs compatible database access configuration; the application does not read connection settings from environment variables. Internet access is needed for dependency installation and Bootstrap CDN assets.

From the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r src/requirements.txt
```

**Initialization is destructive:** `schema.sql` starts by dropping `mini_world_db` if it exists. Use a disposable local database and preserve existing data first. The seed script expects a freshly recreated schema; it is not designed for repeated insertion into a populated database.

```bash
mysql -u root -p < src/schema.sql
mysql -u root -p < src/populate.sql
```

Start the application:

```bash
cd src
python3 app.py
```

Enter the MySQL password at the terminal prompt and open <http://127.0.0.1:5000>. Demonstration accounts are defined in `USERS` in `src/app.py`; credentials are not repeated here. Failed initial connection terminates the process. Use the script entry point because database initialization is inside its main block.

Alternatively, `bash setup.sh` from `src/` installs dependencies and offers the same destructive initialization. No generator run is needed.

## Example usage with supplied data

After loading `src/populate.sql` and signing in with the marine demonstration account:

1. Open **Intelligence → Pirate Search**, select name mode, and search for `Luffy`. The seed defines Monkey D. Luffy as person 1, a Straw Hat Pirates captain, with latest bounty version 3 at **3,000,000,000**.
2. Search for `Haki` in **Ability Search** to query `Person_Abilities` by substring.
3. Search for `Egghead` in **Log Search**. A Thousand Sunny entry at `1524-06-05 12:30:00` mentions a mechanical shark near Egghead.
4. Select `Straw Hat Pirates` in **Tactical Analysis → Crew Valuation** to aggregate members and latest pirate bounties. **Island Census** groups islands by region.

Examples are verified against seed SQL and query code, not a runtime-tested deployment. Command operations change sample state; bounty revocation deletes history.

## Database engineering concepts demonstrated

ER-to-relational mapping is implemented through shared subtype keys, junction tables, and composite keys for dependent histories. Queries combine several relations, calculate aggregates, and use correlated subqueries to select current versions. Constraints and referential actions protect specific data relationships. Parameterized data values, selected CRUD workflows, and explicit driver-level commit/rollback handling connect SQL to application behavior. The transaction and validation limitations illustrate where statement-level guarantees do not ensure correctness across a full workflow.

## Known limitations

- The intended territory rule permits a faction **or** a crew controller. No database XOR check or application territory-write validation enforces it. Seed data includes Elbaf with both controllers null; both non-null would also be accepted by the DDL.
- Newly logged fruits have no possession row. Transfer only updates existing possession rows, so the interface cannot initially assign a new fruit or restore deleted possession.
- Most Wanted examines historical amounts, includes deceased people, and selects one arbitrary tied result. It differs from latest-version views.
- Several schema entities have seed records and relationships but no dedicated maintenance workflow. CRUD support covers selected tables.
- Multi-table registration is not atomic, write errors can yield success messages, and version allocation has a concurrency race. Bounty handlers permit omitted dates despite the required database column.
- Seed dates mix fictional and real-world conventions, including an ancient territory date that may be rejected by server date handling. Initialization lacks an encompassing transaction and can leave partially loaded data on error.
- The report differs from executable SQL. Hardcoded authentication, destructive admin tools, a privileged shared connection, and debug startup limit deployment suitability. No production-readiness or performance claims are made.

## Contributors, academic context, and attribution

**Team Big Three:**

- Meet Parekh
- Jainam Modi
- Divya Padariya

This is a **team project** for **CS4.301 Data and Applications**, November 2025, during Computer Science and Engineering coursework at **IIIT Hyderabad**. 

The supplied report records the team's relational-design work. `src/populate.sql` attributes fictional domain data to the **One Piece Wiki** (CP0, Marines, Pirates, and arcs). Flask, PyMySQL, Jinja2, and Bootstrap provide third-party components. 
