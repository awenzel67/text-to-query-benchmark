# text-to-query-benchmark

A paired benchmark dataset for evaluating **Text-to-SQL** and **Text-to-JavaScript** (JSON query) generation on the same underlying data.

This repository (`awenzel67/text-to-query-benchmark`) provides two contrasting datasets—one deeply nested document hierarchy (`company`) and one classic relational schema (`sakila`)—each available as both a **JSON file** (with JSON Schema) and an **SQLite database** (with SQL dump), accompanied by **100 natural-language benchmark questions per dataset** (200 questions in total) with reference SQL queries and JavaScript expressions.

---

## Repository Structure

```text
text-to-query-benchmark/
├── db/
│   ├── company/
│   │   ├── dataset/
│   │   │   ├── json/
│   │   │   │   ├── 500 KB_V3.json                    # Full JSON dataset (201 employees)
│   │   │   │   └── employeeSchemaDescription_V3.json # JSON Schema with field descriptions
│   │   │   └── sqlite/
│   │   │       ├── employee.db                       # SQLite database (18 normalized tables)
│   │   │       └── employee.sql                      # SQL dump of employee.db
│   │   └── questions/
│   │       └── company_001.yaml ... company_100.yaml # 100 benchmark questions
│   └── sakila/
│       ├── dataset/
│       │   ├── json/
│       │   │   ├── sakila.json                       # Full JSON dataset
│       │   │   ├── sakiila_sample.json               # Minimal sample (1 film, 1 customer, 1 store)
│       │   │   ├── sakila_schema.json                # JSON Schema (v1)
│       │   │   ├── sakila_schema_v2.json             # JSON Schema (v2, expanded descriptions)
│       │   │   └── README.md                         # Attribution for the Sakila JSON port
│       │   └── sqlite/
│       │       ├── sakila_master.db                  # SQLite database (16 tables, 5 views)
│       │       ├── sakalia.sql                       # SQL dump of sakila_master.db
│       │       ├── README.md                         # SQLite3 Sakila port documentation
│       │       └── LICENSE                           # BSD 3-Clause License for the SQLite port
│       └── questions/
│           └── sakila_001.yaml ... sakila_100.yaml   # 100 benchmark questions
├── test_query.ipynb                                  # Interactive notebook for testing queries
├── LICENSE                                           # MIT License
└── README.md
```

> **Note on filenames:** Keep the exact filenames when scripting against this repository (for example, `500 KB_V3.json` contains a space, and `sakiila_sample.json` / `sakalia.sql` retain their original spellings).

---

## Datasets

| Dataset | Origin | JSON File | JSON Schema | SQLite Database | SQLite Tables | Questions |
| :--- | :--- | :--- | :--- | :--- | :---: | :---: |
| **`company`** | [sample.json-format.com](https://sample.json-format.com/) ("500 KB 10 Level Formatted") | `db/company/dataset/json/500 KB_V3.json` (~632 KB) | `employeeSchemaDescription_V3.json` | `db/company/dataset/sqlite/employee.db` | 18 | 100 |
| **`sakila`** | [MySQL Sakila](https://dev.mysql.com/doc/sakila/en/) (MongoDB JSON port & SQLite3 port) | `db/sakila/dataset/json/sakila.json` (~9.0 MB) | `sakila_schema.json`, `sakila_schema_v2.json` | `db/sakila/dataset/sqlite/sakila_master.db` | 16 (+ 5 views) | 100 |

### 1. `company`

Based on the *"500 KB 10 Level Formatted"* sample from [sample.json-format.com](https://sample.json-format.com/), representing employee records with deeply nested hierarchical attributes.

* **JSON representation (`500 KB_V3.json`):** A single top-level `employees` array containing **201** employee objects nested up to 13 levels deep:
  * `employees[]` → `id`, `name`, `profile`
  * `profile.contact` → `email`, `phone`, `address` (`street`, `city`, `location` → `state`, `country`, `geo` → `lat`, `long`, `timezone` → `name`, `utc_offset`)
  * `profile.projects[]` → `id`, `name`, `tasks[]` → `id`, `description`, `assignedTo` (`id`, `name`, `skills` → `primary`, `secondary[]`, `experience` → `years`, `domains[]`, `certifications` → `current[]`, `expired[]`, `meta` → `verified`, `lastUpdated`)
* **SQLite representation (`employee.db` / `employee.sql`):** A fully normalized relational model split across **18 tables** (`employees`, `profile`, `contact`, `address`, `location`, `geo`, `timezone`, `projects`, `tasks`, `assignedTo`, `skills`, `secondary`, `experience`, `domains`, `certifications`, `current`, `expired`, `meta`) linked via foreign keys.

### 2. `sakila`

Based on the well-known **MySQL Sakila** DVD rental store sample database.

* **JSON representation (`sakila.json`):** Denormalized document model (from the MongoDB port) with three top-level arrays:
  * `films` (1,000 films, each with embedded `Actors[]`, `Category`, `Description`, `Length`, `Rating`, `Rental_Duration`, `Replacement_Cost`, `Special_Features`, `Title`, `filmId`)
  * `customers` (599 customers, each with address fields and embedded `Rentals[]`, where each rental contains embedded `Payments[]`)
  * `stores` (2 stores, each with manager details, embedded `Inventory[]`, and embedded `Staff[]`)
  * Also includes `sakiila_sample.json` (1 film, 1 customer, 1 store) for quick inspection or few-shot prompting, plus `sakila_schema.json` and `sakila_schema_v2.json` (with more detailed field descriptions).
* **SQLite representation (`sakila_master.db` / `sakalia.sql`):** Standard normalized SQLite3 port with **16 tables** (`actor` [200], `address` [603], `category` [16], `city` [600], `country` [109], `customer` [599], `film` [1,000], `film_actor` [5,462], `film_category` [1,000], `film_text` [0], `inventory` [4,581], `language` [6], `payment` [16,049], `rental` [16,044], `staff` [2], `store` [2]), **5 views**, and **30 triggers**.

---

## Benchmark Questions

Each dataset has **100 YAML files** stored in `db/<dataset>/questions/` and organized into **four blocks of 25 questions**:

| Question IDs | Group | Description | `company` | `sakila` |
| :--- | :--- | :--- | :---: | :---: |
| `001` – `025` | **Base** | Core natural-language questions covering lookup, filtering, projection, aggregation, and joins. | 25 | 25 |
| `026` – `050` | **Negative (`none`)** | Tests hallucination resistance and empty-result handling. Includes two subtypes:<br>• **Out-of-schema / unanswerable** (empty `js_ref` & `sql_ref`)<br>• **In-schema with empty / zero result** (valid `js_ref` & `sql_ref`) | 25<br>(17 out-of-schema,<br>8 empty-result) | 25<br>(11 out-of-schema,<br>14 empty-result) |
| `051` – `075` | **Variant (`variant`)** | 1-to-1 paraphrased versions of `001`–`025` sharing the same reference SQL queries, testing robustness to phrasing changes. | 25 | 25 |
| `076` – `100` | **Extra (`extra`)** | Additional, often more complex queries involving multi-hop traversal, grouping, ranking, date comparisons, and percentages. | 25 | 25 |

### YAML File Format

Each `.yaml` file defines the following fields:

| Field | Type | Description |
| :--- | :--- | :--- |
| `question` | `string` | Natural-language question posed against the dataset. |
| `database` | `string` | Target dataset name (`company` or `sakila`). |
| `category` | `list[string]` | Split/group labels (`base`, `none`, `variant`, `extra`) and—for `sakila`—query feature tags (e.g., `filter`, `aggregate`, `groupby`, `projection`, `sqljoin`, `join`, `orderby`, `limit`, `complex`, `notoolcall`). |
| `js_ref` | `string` \| `null` | Reference JavaScript snippet that queries the in-memory JSON object `data` and assigns the final answer to `result`. Empty or `null` when the question is out-of-schema / unanswerable. |
| `sql_ref` | `string` \| `null` | Reference SQLite SQL query that answers the question against the SQLite database. Empty or `null` when the question is out-of-schema / unanswerable. |

#### Example: Answerable Question (`db/sakila/questions/sakila_001.yaml`)

```yaml
category: [aggregate]
database: sakila
question: How many Films are in the dataset?
js_ref: |
    let result=data.films.length;
sql_ref: |
    select count(*) from film;
```

#### Example: Out-of-Schema Question (`db/company/questions/company_026.yaml`)

```yaml
category:
- none
database: company
js_ref: ''
question: Please give me the number of all clowns.
sql_ref: ''
```

#### JavaScript Execution Convention

Every non-empty `js_ref` (83 in `company`, 89 in `sakila`) follows a consistent contract:

1. **Input:** A variable named `data` holding the parsed root JSON object (`500 KB_V3.json` or `sakila.json`).
2. **Output:** The snippet declares and assigns a variable named `result` (using `var result = ...` or `let result = ...`).

---

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/awenzel67/text-to-query-benchmark.git
cd text-to-query-benchmark
```

### 2. Run Reference SQL Queries in Python

Install PyYAML if needed (`pip install pyyaml`), then load any YAML file and run `sql_ref` against the matching SQLite database:

```python
import glob
import sqlite3
import yaml

def run_sql_benchmark(db_path: str, questions_glob: str):
    conn = sqlite3.connect(db_path)
    cur = conn.cursor()

    for path in sorted(glob.glob(questions_glob)):
        with open(path, "r", encoding="utf-8") as f:
            item = yaml.safe_load(f)

        sql = (item.get("sql_ref") or "").strip()
        if not sql:
            print(f"{path}: [unanswerable / out-of-schema] {item['question']}")
            continue

        rows = cur.execute(sql).fetchall()
        print(f"{path}: {len(rows)} row(s) | sample={rows[:2]}")

    conn.close()

run_sql_benchmark(
    "db/company/dataset/sqlite/employee.db",
    "db/company/questions/*.yaml",
)
```

### 3. Run Reference JavaScript Expressions in Node.js

Each `js_ref` expects `data` in scope and writes its output to `result`. You can evaluate snippets directly in Node.js (or from Python using an embedded JS engine such as QuickJS / MiniRacer):

```javascript
// npm install js-yaml
const fs = require("fs");
const yaml = require("js-yaml");

const data = JSON.parse(
  fs.readFileSync("db/sakila/dataset/json/sakila.json", "utf8")
);
const item = yaml.load(
  fs.readFileSync("db/sakila/questions/sakila_001.yaml", "utf8")
);

if (item.js_ref && item.js_ref.trim()) {
  const fn = new Function("data", `${item.js_ref}\nreturn result;`);
  const result = fn(data);
  console.log("Question:", item.question);
  console.log("Result:", result);
} else {
  console.log("Unanswerable / out-of-schema:", item.question);
}
```

### 4. Interactive Testing Notebook

`test_query.ipynb` contains exploratory examples for loading the JSON datasets and schemas, reading YAML question files, and validating JavaScript expressions interactively.

---

## Implementation Notes for Evaluators

* **Out-of-schema vs. empty-result queries:** In the `026`–`050` (`none`) slice, check whether `js_ref` / `sql_ref` is empty (`None` or `""`). Empty references indicate questions that cannot be answered from the schema (e.g., asking for books in a DVD rental database or clowns in an employee database), whereas non-empty references represent valid queries whose execution yields no matching records or a count of `0`.
* **Comparing SQL and JavaScript outputs:** SQL queries return lists of row tuples, while JavaScript expressions return native values (scalars, arrays of primitives, arrays of objects, or key-value maps). Normalize ordering, floating-point precision, and scalar vs. single-cell tuple wrapping when evaluating equivalence.
* **Minor metadata quirks:** `db/sakila/questions/sakila_031.yaml` omits the `database` key (infer the dataset from the directory path if needed), and a few Sakila category tags contain minor spelling variants (e.g., `aggegate` / `aggregation` alongside `aggregate`, and `nootoolcall` alongside `notoolcall`).

---

## Licenses & Attributions

* **Benchmark & Repository:** Released under the [MIT License](LICENSE) — Copyright (c) 2026 Andreas Wenzel.
* **`company` Dataset:** Derived from the *"500 KB 10 Level Formatted"* JSON dataset provided by [sample.json-format.com](https://sample.json-format.com/).
* **`sakila` Dataset:**
  * Original [MySQL Sakila Sample Database](https://dev.mysql.com/doc/sakila/en/) — released under the [New BSD License](https://dev.mysql.com/doc/sakila/en/sakila-license.html).
  * JSON dataset based on the [MongoDB Sakila port](http://guyharrison.squarespace.com/blog/2015/3/23/sakila-sample-schema-in-mongodb.html) (see [db/sakila/dataset/json/README.md](db/sakila/dataset/json/README.md)).
  * SQLite3 database based on `sakila-sqlite3` — released under the BSD 3-Clause License (see [db/sakila/dataset/sqlite/LICENSE](db/sakila/dataset/sqlite/LICENSE)).
