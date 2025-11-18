# CLAUDE.md - AI Assistant Guide for Server Repository

**Repository**: Stromayx/Server
**Last Updated**: 2025-11-18
**Project Type**: C/C++ Server Application

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflow](#development-workflow)
4. [Coding Conventions](#coding-conventions)
5. [Build System](#build-system)
6. [Testing Guidelines](#testing-guidelines)
7. [Git Workflow](#git-workflow)
8. [AI Assistant Guidelines](#ai-assistant-guidelines)
9. [Common Tasks](#common-tasks)

---

## Repository Overview

### Project Status
This is a **newly initialized** C/C++ server project. The repository currently contains:
- `.gitignore` configured for C/C++ development
- Initial commit establishing the repository

### Purpose
This repository is intended for developing a server application in C/C++. Specific server functionality and requirements should be documented as the project evolves.

### Technology Stack
- **Primary Language**: C/C++
- **Platform**: Linux (target platform based on .gitignore)
- **Build System**: To be determined (CMake, Make, or Meson recommended)

---

## Codebase Structure

### Recommended Directory Layout

```
Server/
├── src/              # Source files (.c, .cpp)
│   ├── main.cpp      # Application entry point
│   ├── server/       # Server implementation
│   ├── handlers/     # Request/connection handlers
│   ├── utils/        # Utility functions
│   └── models/       # Data models/structures
├── include/          # Header files (.h, .hpp)
│   └── server/       # Public headers
├── lib/              # Third-party libraries
├── tests/            # Test files
│   ├── unit/         # Unit tests
│   └── integration/  # Integration tests
├── build/            # Build artifacts (gitignored)
├── docs/             # Documentation
│   ├── api/          # API documentation
│   └── design/       # Design documents
├── scripts/          # Build and utility scripts
├── config/           # Configuration files
├── CMakeLists.txt    # CMake build configuration
├── Makefile          # Make build configuration (alternative)
├── README.md         # Project README
├── CLAUDE.md         # This file
└── .gitignore        # Git ignore patterns
```

### Current Structure
The repository is currently minimal. When adding new components:
- Create directories as needed following the recommended layout
- Keep source files in `src/` and headers in `include/`
- Maintain clear separation of concerns

---

## Development Workflow

### Setting Up Development Environment

1. **Prerequisites**:
   ```bash
   # Install build essentials
   sudo apt-get update
   sudo apt-get install build-essential cmake git
   ```

2. **Clone and Build**:
   ```bash
   git clone <repository-url>
   cd Server
   mkdir build && cd build
   cmake .. && make
   ```

### Branch Strategy

- **Main Branch**: `main` - Stable, production-ready code
- **Feature Branches**: `claude/claude-md-*` - AI assistant work branches
- **Development Branches**: `dev/*` - Human developer feature branches

### Making Changes

1. Create or switch to appropriate branch
2. Make incremental changes with clear commits
3. Test changes locally
4. Push to feature branch
5. Create pull request for review

---

## Coding Conventions

### C/C++ Style Guidelines

#### Naming Conventions
- **Files**: `snake_case.cpp`, `snake_case.h`
- **Classes**: `PascalCase`
- **Functions**: `camelCase()` or `snake_case()` (be consistent)
- **Variables**: `snake_case`
- **Constants**: `UPPER_SNAKE_CASE`
- **Macros**: `UPPER_SNAKE_CASE`

#### Code Style
```cpp
// Example class structure
class ServerConnection {
private:
    int socket_fd;
    std::string client_address;

public:
    ServerConnection(int fd, const std::string& address);
    ~ServerConnection();

    bool send_data(const char* data, size_t length);
    bool receive_data(char* buffer, size_t max_length);
};

// Example function
int initialize_server(int port, int backlog) {
    // Function implementation
    // Use clear, descriptive variable names
    // Comment complex logic
    return 0;
}
```

#### Best Practices
- **Memory Management**: Prefer RAII; use smart pointers when applicable
- **Error Handling**: Check return values; use exceptions judiciously
- **Comments**: Document why, not what; keep comments updated
- **Header Guards**: Use `#pragma once` or traditional guards
- **Includes**: Group system, library, and local includes separately
- **Const Correctness**: Mark functions and parameters const when appropriate

### Security Considerations
- **Input Validation**: Always validate and sanitize external input
- **Buffer Overflows**: Use safe string functions (strncpy, snprintf)
- **Resource Limits**: Implement timeouts and connection limits
- **Privilege Separation**: Drop privileges after binding ports
- **Dependency Management**: Keep third-party libraries updated

---

## Build System

### CMake (Recommended)

```cmake
# CMakeLists.txt example
cmake_minimum_required(VERSION 3.10)
project(Server VERSION 1.0)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Source files
file(GLOB_RECURSE SOURCES "src/*.cpp")
file(GLOB_RECURSE HEADERS "include/*.h")

# Executable
add_executable(server ${SOURCES})

# Include directories
target_include_directories(server PRIVATE include)

# Compiler flags
target_compile_options(server PRIVATE
    -Wall -Wextra -Wpedantic
    $<$<CONFIG:Debug>:-g -O0>
    $<$<CONFIG:Release>:-O3>
)

# Libraries
target_link_libraries(server pthread)
```

### Build Commands
```bash
# Debug build
mkdir -p build/debug && cd build/debug
cmake -DCMAKE_BUILD_TYPE=Debug ../..
make -j$(nproc)

# Release build
mkdir -p build/release && cd build/release
cmake -DCMAKE_BUILD_TYPE=Release ../..
make -j$(nproc)
```

---

## Testing Guidelines

### Unit Testing
- Use a testing framework (Google Test, Catch2, or Unity)
- Test individual functions and classes in isolation
- Aim for >80% code coverage
- Mock external dependencies

### Integration Testing
- Test complete workflows and component interactions
- Test network communication and protocol handling
- Validate error handling and edge cases

### Testing Structure
```cpp
// Example using Google Test
#include <gtest/gtest.h>
#include "server/connection.h"

TEST(ServerConnectionTest, InitializesCorrectly) {
    ServerConnection conn(5, "127.0.0.1");
    EXPECT_TRUE(conn.is_valid());
}

TEST(ServerConnectionTest, HandlesInvalidSocket) {
    ServerConnection conn(-1, "127.0.0.1");
    EXPECT_FALSE(conn.is_valid());
}
```

### Running Tests
```bash
# Build and run tests
cd build/debug
make test
# or
ctest --output-on-failure
```

---

## Git Workflow

### Commit Message Format
```
<type>: <subject>

<body>

<footer>
```

**Types**: feat, fix, docs, refactor, test, chore, perf

**Example**:
```
feat: Add TCP socket connection handler

- Implement ServerConnection class for managing client connections
- Add send/receive methods with error handling
- Include timeout configuration

Related to #123
```

### Branch Naming
- Feature: `feature/add-authentication`
- Bug fix: `fix/connection-leak`
- AI assistant: `claude/claude-md-<session-id>`

### Push Requirements
- All commits must have clear, descriptive messages
- Code must compile without errors
- Tests must pass before pushing
- Use `git push -u origin <branch-name>` for first push

---

## AI Assistant Guidelines

### General Principles

1. **Understand Before Changing**
   - Read existing code before making modifications
   - Identify patterns and conventions in use
   - Ask for clarification on ambiguous requirements

2. **Incremental Development**
   - Make small, focused changes
   - Test after each significant change
   - Commit frequently with clear messages

3. **Code Quality**
   - Follow established conventions
   - Write readable, maintainable code
   - Add comments for complex logic
   - Consider edge cases and error conditions

4. **Security First**
   - Validate all external input
   - Avoid common vulnerabilities (OWASP Top 10)
   - Use secure coding practices
   - Never hardcode credentials or secrets

### Task Workflow for AI Assistants

1. **Analyze Request**
   - Understand the requirement fully
   - Identify affected components
   - Consider dependencies and side effects

2. **Plan Implementation**
   - Use TodoWrite tool to create task list
   - Break down complex tasks into steps
   - Identify files to read/modify

3. **Implement Changes**
   - Read existing code first
   - Make changes incrementally
   - Mark todos as completed progressively
   - Test after each significant change

4. **Verify and Commit**
   - Ensure code compiles
   - Run tests if available
   - Create clear commit messages
   - Push to designated branch

### File Operations

**Reading Files**:
- Use Read tool for specific files
- Use Glob to find files by pattern
- Use Grep to search code content
- Use Task tool with Explore agent for broad codebase exploration

**Modifying Files**:
- Always Read before Write or Edit
- Prefer Edit over Write for existing files
- Preserve existing formatting and style
- Update related documentation

**Creating Files**:
- Only create files when necessary
- Follow directory structure conventions
- Include appropriate headers/comments
- Update build system if needed

### Common Pitfalls to Avoid

❌ **Don't**:
- Make changes without understanding existing code
- Introduce security vulnerabilities
- Break existing functionality
- Create unnecessary files
- Use bash commands for file operations
- Commit without testing
- Push to wrong branches

✅ **Do**:
- Read and understand context first
- Follow existing patterns and conventions
- Test changes thoroughly
- Use specialized tools (Read, Edit, Write)
- Create clear, descriptive commits
- Ask for clarification when uncertain

---

## Common Tasks

### Adding a New Feature

1. **Create branch**:
   ```bash
   git checkout -b feature/new-feature
   ```

2. **Plan implementation**:
   - Use TodoWrite to create task list
   - Identify files to create/modify
   - Consider testing requirements

3. **Implement**:
   - Create/modify source files
   - Add headers as needed
   - Update build system
   - Write tests

4. **Test and commit**:
   ```bash
   # Build and test
   cd build && make && make test

   # Commit changes
   git add .
   git commit -m "feat: Add new feature description"
   git push -u origin feature/new-feature
   ```

### Fixing a Bug

1. **Understand the bug**:
   - Reproduce the issue
   - Identify root cause
   - Review related code

2. **Fix the issue**:
   - Make minimal, targeted changes
   - Add test case to prevent regression
   - Verify fix resolves the issue

3. **Document and commit**:
   ```bash
   git commit -m "fix: Resolve connection timeout issue

   - Increase default timeout to 30 seconds
   - Add timeout configuration option
   - Add test for timeout behavior

   Fixes #456"
   ```

### Refactoring Code

1. **Ensure tests exist**:
   - Create tests if none exist
   - Verify all tests pass

2. **Make incremental changes**:
   - Refactor one component at a time
   - Run tests after each change
   - Commit frequently

3. **Update documentation**:
   - Update comments and docs
   - Update this file if conventions change

### Adding Dependencies

1. **Evaluate necessity**:
   - Consider if dependency is truly needed
   - Check license compatibility
   - Assess maintenance status

2. **Add to build system**:
   ```cmake
   # In CMakeLists.txt
   find_package(LibraryName REQUIRED)
   target_link_libraries(server LibraryName::LibraryName)
   ```

3. **Document dependency**:
   - Update README.md with installation instructions
   - Add to prerequisites section

---

## Project-Specific Notes

### Current State
- **Status**: Initial setup phase
- **Next Steps**:
  - Define server protocol and functionality
  - Set up build system (CMake recommended)
  - Create initial source structure
  - Add testing framework
  - Implement core server functionality

### Questions to Address
1. What protocol will the server use? (HTTP, TCP, custom)
2. What is the primary use case? (Web server, game server, API server)
3. What are the performance requirements?
4. What platforms need to be supported?
5. What dependencies are acceptable?

### Future Enhancements
- Add CI/CD pipeline configuration
- Set up code coverage reporting
- Add performance benchmarking
- Create API documentation
- Add deployment scripts

---

## Resources

### C/C++ Resources
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/)
- [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html)
- [CMake Documentation](https://cmake.org/documentation/)

### Security Resources
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [SEI CERT C Coding Standard](https://wiki.sei.cmu.edu/confluence/display/c/SEI+CERT+C+Coding+Standard)
- [CWE Top 25](https://cwe.mitre.org/top25/)

### Testing Resources
- [Google Test](https://github.com/google/googletest)
- [Catch2](https://github.com/catchorg/Catch2)
- [Valgrind](https://valgrind.org/) - Memory leak detection

---

## Changelog

### 2025-11-18
- Initial CLAUDE.md creation
- Established repository structure and conventions
- Defined AI assistant workflows and guidelines

---

## Contributing

When contributing to this repository:
1. Read and follow this guide
2. Maintain consistency with existing code
3. Write tests for new functionality
4. Update documentation as needed
5. Create clear, descriptive commits
6. Request review before merging

For AI assistants: Always work on designated `claude/` branches and follow the git workflow specified above.

---

**Note**: This document should be updated as the project evolves, conventions are established, and new patterns emerge. Keep it synchronized with the actual state of the codebase.
