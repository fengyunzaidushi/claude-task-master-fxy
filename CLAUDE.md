# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Task Master AI Instructions
**Import Task Master's development workflow commands and guidelines, treat as if import is in the main CLAUDE.md file.**
@./.taskmaster/CLAUDE.md

## Project Overview

Task Master AI is a comprehensive task management system for AI-driven development with both CLI and MCP (Model Context Protocol) server interfaces. The system supports multiple AI providers, tagged task lists for complex project organization, and extensive testing infrastructure.

## Essential Development Commands

### Build and Development
```bash
# Test commands
npm test                    # Run all tests
npm run test:watch         # Run tests in watch mode
npm run test:coverage      # Run tests with coverage
npm run test:e2e          # Run end-to-end tests

# Code formatting
npm run format            # Format code with Biome
npm run format-check      # Check formatting

# MCP server development
npm run mcp-server        # Start MCP server
npm run inspector         # Run MCP inspector tool

# Release commands
npm run changeset         # Create changeset for release
npm run release          # Publish release
```

### Task Master CLI Commands
```bash
# Core workflow
task-master init                                    # Initialize project
task-master parse-prd .taskmaster/docs/prd.txt     # Generate tasks from PRD
task-master list                                    # Show all tasks
task-master next                                    # Get next available task
task-master show <id>                              # View task details
task-master set-status --id=<id> --status=done    # Mark task complete

# Task management  
task-master add-task --prompt="description"        # Add new task
task-master expand --id=<id> --research           # Break into subtasks
task-master update-task --id=<id> --prompt="..."  # Update specific task
task-master update-subtask --id=<id> --prompt="..." # Add implementation notes

# Analysis and configuration
task-master models --setup                        # Configure AI models
task-master analyze-complexity --research         # Analyze task complexity
task-master generate                              # Update task markdown files
```

## Architecture Overview

### Core Module Structure

**CLI Layer** (`bin/`, `scripts/`)
- `bin/task-master.js` - Main CLI entry point and command router
- `scripts/dev.js` - Core CLI command handler
- `scripts/init.js` - Project initialization logic

**Core Logic** (`scripts/modules/`)
- `task-manager.js` & `task-manager/` - Task CRUD operations, tagged task lists
- `ai-services-unified.js` - Centralized AI service layer using Vercel AI SDK
- `config-manager.js` - Configuration management (`.taskmasterconfig`)
- `dependency-manager.js` - Task dependency validation and management
- `commands.js` - Commander.js command definitions and CLI logic
- `ui.js` - CLI output formatting (tables, colors, progress indicators)
- `utils.js` - Core utilities (logging, file I/O, tag migration system)

**AI Providers** (`src/ai-providers/`)
- Provider-specific implementations for Anthropic, OpenAI, Google, Perplexity, etc.
- `base-provider.js` - Common provider interface
- `claude-code.js` - Integration with Claude Code CLI (no API key required)

**MCP Server** (`mcp-server/`)
- `server.js` - FastMCP-based MCP server implementation
- `src/tools/*.js` - MCP tool definitions with `withNormalizedProjectRoot` HOF
- `src/core/direct-functions/*.js` - Direct function wrappers for MCP tools
- `src/core/task-master-core.js` - Core task management logic for MCP

### Key Data Structures

**Tagged Task Lists System** - Tasks are organized in multiple contexts:
```json
{
  "master": {
    "tasks": [/* standard task objects */]
  },
  "feature-branch": {
    "tasks": [/* separate task context */]  
  }
}
```

**Task Structure** - Hierarchical with nested subtasks:
```json
{
  "id": "1.2",
  "title": "Task title", 
  "description": "Task description",
  "status": "pending|in-progress|done|deferred|cancelled|blocked",
  "priority": "low|medium|high|critical",
  "dependencies": ["1.1"],
  "subtasks": [/* nested subtask objects */]
}
```

## Testing Strategy

### Test Structure
- **Unit Tests** (`tests/unit/`) - Individual module testing
- **Integration Tests** (`tests/integration/`) - Cross-module functionality
- **E2E Tests** (`tests/e2e/`) - Full workflow validation
- **MCP Tests** - MCP server and tool validation

### Running Tests
```bash
# Target specific test types
npm test -- --testPathPattern=unit        # Unit tests only
npm test -- --testPathPattern=integration # Integration tests only
npm run test:e2e                          # End-to-end tests

# Test specific areas
npm test -- dependency-manager            # Dependency management tests
npm test -- mcp                          # MCP-related tests
npm test -- profiles                     # Profile/rule tests
```

## File Organization

### Configuration Files
- `.taskmaster/config.json` - AI model configuration (managed by `task-master models`)
- `.taskmaster/tasks/tasks.json` - Main task database with tagged structure
- `.taskmaster/docs/prd.txt` - Product Requirements Document
- `.env` - API keys for CLI usage
- `.mcp.json` - MCP server configuration

### Generated Files  
- `.taskmaster/tasks/*.md` - Auto-generated task files (don't edit manually)
- `.taskmaster/reports/` - Analysis reports and complexity data
- `scripts/task-complexity-report.json` - Task complexity analysis output

### Rule Files (Cursor Integration)
- `.cursor/rules/*.mdc` - Cursor-specific development rules and guidelines
- `.cursor/mcp.json` - Cursor MCP server configuration

## Development Workflow

### Working with Tasks
1. Use `task-master show <id>` to understand task requirements
2. Log implementation plans: `task-master update-subtask --id=<id> --prompt="detailed plan"`
3. Mark tasks in progress: `task-master set-status --id=<id> --status=in-progress`
4. Update progress: `task-master update-subtask --id=<id> --prompt="progress notes"`
5. Complete tasks: `task-master set-status --id=<id> --status=done`

### AI Provider Integration
- Supports multiple providers via Vercel AI SDK
- Provider selection based on role (main, research, fallback) 
- Claude Code integration requires no API key
- Fallback logic for failed AI calls
- Research mode available with `--research` flag

### MCP Development
- Tools use `withNormalizedProjectRoot` HOF for consistent path handling
- Direct functions provide silent mode and logger wrappers  
- Full support for tagged task lists system
- MCP tools call core logic from `scripts/modules/`

## Important Notes

### File Management Rules
- **Never manually edit** `tasks.json` - use commands instead
- **Never manually edit** `.taskmaster/config.json` - use `task-master models`
- Task markdown files in `tasks/` are auto-generated - don't edit directly
- Run `task-master generate` after any manual changes to tasks.json

### Tagged System Migration
- Legacy format automatically migrated to tagged format
- Backward compatibility maintained through tag resolution
- Default tag is "master" unless configured otherwise
- Migration happens silently during normal operations

### AI Operations
Commands that make AI calls (may take up to a minute):
- `parse-prd`, `analyze-complexity`, `expand-task`, `add-task`
- `update-task`, `update-subtask`, `research`

### Changeset Guidelines
When creating changesets, focus on user-facing changes rather than technical implementation details. Describe what the end-user gains or what problem is fixed.

## Claude Code Integration

This repository includes comprehensive Claude Code integration:
- Auto-loaded context via this CLAUDE.md file
- MCP server support for seamless AI integration  
- Custom tool allowlist in `.claude/settings.json`
- Git workflow integration with proper commit patterns
- Task-based development workflow optimization