# sql-agent-guard

A lightweight, zero-dependency Python library and CLI guardrail that validates AI- and RAG-generated SQL queries before execution.

## Why sql-agent-guard?
LLM-based data analysts and multi-step AI agents frequently generate SQL that:
- Attempts destructive mutations (`DROP`, `DELETE`, `TRUNCATE`, `UPDATE`)
- Triggers accidental row explosions via unguarded `JOIN` statements missing `ON`/`USING` clauses
- References hallucinated table names absent from the target warehouse schema
- Returns unbounded result sets (`SELECT *` without `LIMIT`) that overflow context windows

`sql-agent-guard` catches these issues deterministically in milliseconds before queries touch your database.

## Quickstart

### Python API
```python
from sql_agent_guard import audit_sql

schema = {
    "flight_operations": ["flight_id", "route_code", "delay_minutes", "flight_date"],
    "training_records": ["staff_id", "module_name", "completion_status", "assessed_at"],
}

query = "SELECT route_code, AVG(delay_minutes) FROM flight_operations GROUP BY route_code LIMIT 20;"
result = audit_sql(query, schema=schema)

print(result.valid)     # True
print(result.issues)    # []
print(result.warnings)  # []
