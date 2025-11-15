# Documentation: Dockerfile

## File Metadata

- **Path**: `.devcontainer/Dockerfile`
- **Size**: 189 bytes
- **Lines**: 14
- **Type**: text

## Original Source

```
FROM kong/kong:3.0.0-ubuntu

USER root

RUN apt-get update

RUN apt-get install -y \
        build-essential \
        unzip \
        git \
        m4 \
        libyaml-dev \
        curl

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:21.209681Z

---
*Auto-generated documentation*
