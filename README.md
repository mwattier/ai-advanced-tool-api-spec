# AI-Native API Schema Discovery Specification

## Overview

A standardized approach for APIs to provide machine-readable schema information, usage examples, and version migration guidance on-demand. This specification enables AI coding assistants and developers to discover and understand API contracts without maintaining separate documentation infrastructure.

## Motivation

Modern APIs face several challenges:
- Documentation drift: Separate docs sites fall out of sync with implementation
- Token economics: AI assistants waste context loading unused schema definitions
- Version migrations: Breaking changes require manual analysis and migration guide authorship
- Learning curve: Developers need examples, not just type definitions

This specification addresses these by making the API self-documenting through query parameters that return contextual information on-demand.

### Inspiration

This specification is inspired by Anthropic's work on [advanced tool use](https://www.anthropic.com/engineering/advanced-tool-use), which introduced three key features for managing AI agents at scale:

1. **Tool Search Tool**: On-demand tool discovery to prevent context window bloat (85% token reduction in their testing)
2. **Programmatic Tool Calling**: Code-based orchestration instead of individual inference passes
3. **Tool Use Examples**: Demonstrating proper usage patterns beyond what JSON schemas can express

Anthropic found that tool definitions alone consumed up to 134K tokens before optimization, and that examples improved accuracy from 72% to 90% on complex parameter handling. However, their approach still requires examples to be loaded into the tool definition.

This specification extends their pattern by making schema information and examples available as lazy-loaded API resources, allowing AI assistants to fetch learning materials only when needed during development, rather than consuming context for every request.

## Core Concept

APIs expose schema information through reserved query parameters on existing endpoints. These parameters return metadata about the endpoint rather than executing its primary function.

## Query Parameters

### `?learn=schema`

Returns the JSON schema for the endpoint's response, including field types, constraints, and relationships.

**Example Request:**
```
GET /api/products?learn=schema
```

**Example Response:**
```json
{
  "version": "1.2",
  "endpoint": "/api/products",
  "method": "GET",
  "response_schema": {
    "type": "object",
    "properties": {
      "id": {
        "type": "string",
        "format": "uuid",
        "required": true
      },
      "name": {
        "type": "string",
        "required": true,
        "max_length": 255
      },
      "price": {
        "type": "integer",
        "description": "Price in cents",
        "required": true
      }
    }
  },
  "related_resources": [
    "https://docs.example.com/adr/023-pricing-model"
  ]
}
```

### `?learn=examples`

Returns realistic usage examples showing common request/response patterns, edge cases, and error handling.

**Example Request:**
```
GET /api/products?learn=examples
```

**Example Response:**
```json
{
  "version": "1.2",
  "endpoint": "/api/products",
  "examples": [
    {
      "scenario": "Basic product retrieval",
      "request": {
        "method": "GET",
        "url": "/api/products/123e4567-e89b-12d3-a456-426614174000"
      },
      "response": {
        "status": 200,
        "body": {
          "id": "123e4567-e89b-12d3-a456-426614174000",
          "name": "Widget Pro",
          "price": 2999
        }
      }
    },
    {
      "scenario": "Product not found",
      "request": {
        "method": "GET",
        "url": "/api/products/invalid-id"
      },
      "response": {
        "status": 404,
        "body": {
          "error": "Product not found",
          "error_code": "PRODUCT_NOT_FOUND"
        }
      }
    }
  ]
}
```

### `?learn=diff&from={version}&to={version}`

Returns structured information about changes between two API versions, categorized by impact level.

**Example Request:**
```
GET /api/products?learn=diff&from=1.1&to=1.2
```

**Example Response:**
```json
{
  "comparison": {
    "from": "1.1",
    "to": "1.2",
    "breaking_changes": [
      {
        "field": "price",
        "change_type": "type_changed",
        "old_type": "string",
        "new_type": "integer",
        "rationale": "https://docs.example.com/adr/023-pricing-model",
        "migration_guide": "Convert string to integer: multiply by 100 for cent-based pricing"
      },
      {
        "field": "vendor_id",
        "change_type": "removed",
        "replaced_by": "supplier.id",
        "rationale": "https://docs.example.com/adr/024-supplier-consolidation"
      }
    ],
    "additions": [
      {
        "field": "supplier",
        "type": "object",
        "required": true,
        "properties": ["id", "name", "payment_terms"],
        "rationale": "https://docs.example.com/adr/024-supplier-consolidation"
      }
    ],
    "deprecations": [
      {
        "field": "legacy_sku",
        "sunset_date": "2026-01-15",
        "use_instead": "sku",
        "rationale": "https://docs.example.com/adr/025-sku-normalization"
      }
    ],
    "non_breaking_changes": [
      {
        "field": "metadata.warehouse_location",
        "change_type": "added",
        "optional": true
      }
    ]
  },
  "upgrade_checklist": [
    "Update price parsing: expect integers in cents, not string decimals",
    "Replace vendor_id references with supplier.id",
    "Add supplier object handling in product creation flows"
  ],
  "migration_example": {
    "before": {
      "price": "29.99",
      "vendor_id": "V123"
    },
    "after": {
      "price": 2999,
      "supplier": {
        "id": "V123",
        "name": "Acme Corp",
        "payment_terms": "NET30"
      }
    }
  }
}
```

## Design Principles

### 1. On-Demand Loading
Schema information is fetched only when needed during development or migration, not loaded into every request or AI assistant context window.

### 2. Version Coupling
Schema metadata is served by the same version of the API it describes, preventing documentation drift.

### 3. Machine and Human Readable
Responses are structured JSON for programmatic consumption but include human-readable descriptions and rationales.

### 4. External Context via Links
Detailed architectural reasoning lives in linked resources (ADRs, design docs) rather than bloating API responses.

### 5. Migration Focus
Version diffs emphasize actionable guidance over exhaustive change logs.

## Implementation Considerations

### Caching
Schema metadata rarely changes within a version. Implementations should:
- Return appropriate cache headers (`Cache-Control`, `ETag`)
- Consider generating schema responses at build time rather than runtime

### Security
Schema endpoints may reveal API structure. Consider:
- Requiring authentication for `?learn=` queries
- Rate limiting schema requests separately from regular API calls
- Redacting sensitive field descriptions in public-facing schemas

### Versioning Strategy
- Schema information must be versioned alongside the API itself
- `?learn=diff` should support comparing any two valid versions, not just adjacent ones
- Consider providing a `?learn=versions` endpoint that lists all available versions

## Use Cases

### AI-Assisted Development
1. Developer instructs AI: "Build against /api/products, use learn=schema to understand the response structure"
2. AI fetches schema, writes integration code
3. Code is completed and deployed

### Version Migration
1. API maintainer releases v1.2
2. Developer instructs AI: "Check /api/products learn=diff from=1.1 to=1.2 for breaking changes"
3. AI analyzes diff, identifies required code changes
4. Developer reviews and approves changes

### API Discovery
1. New team member explores unfamiliar API
2. Uses `?learn=examples` to see realistic usage patterns
3. Refers to linked ADRs for architectural context

## Open Questions for Discussion

1. **Naming conventions**: Are `learn`, `schema`, `examples`, `diff` the right parameter names? Should there be a namespace prefix (e.g., `?_meta=schema`)?

2. **Format negotiation**: Should this support content negotiation (JSON Schema vs OpenAPI vs other formats)?

3. **Composite queries**: Should `?learn=full` return everything, or should clients make separate requests?

4. **Standardization scope**: Should this cover request bodies and parameters, or just responses?

5. **Error handling**: What should happen if someone requests `?learn=diff&from=1.0&to=3.0` across many versions?

## Related Work

### Anthropic's Advanced Tool Use
[Introducing advanced tool use on the Claude Developer Platform](https://www.anthropic.com/engineering/advanced-tool-use) introduced three features to address tool use at scale:
- **Tool Search Tool**: Enables on-demand tool discovery, reducing token consumption by 85%
- **Programmatic Tool Calling**: Allows Claude to orchestrate tools through code execution
- **Tool Use Examples**: Provides examples showing proper usage patterns that schemas alone cannot express

This specification complements Anthropic's work by extending the on-demand pattern to API-level schema discovery.

### Other Standards
- **OpenAPI/Swagger**: External specification files that require separate maintenance
- **JSON Schema**: Type definition standard for validating JSON structures
- **Architecture Decision Records (ADR)**: Pattern for capturing architectural decisions and their rationale

---

## Appendix: Complete Example

**Endpoint**: `GET /api/products/{id}`

**Standard usage**:
```bash
curl https://api.example.com/api/products/123
# Returns: product data
```

**Schema discovery**:
```bash
curl https://api.example.com/api/products/123?learn=schema
# Returns: JSON schema for product response
```

**Example patterns**:
```bash
curl https://api.example.com/api/products/123?learn=examples
# Returns: Common usage examples
```

**Version comparison**:
```bash
curl "https://api.example.com/api/products/123?learn=diff&from=1.1&to=1.2"
# Returns: Structured diff between versions
```
