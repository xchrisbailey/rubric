---
title: "Native Builds in Blood"
summary: "Why Rubric compiles content, images, and CSS without a JS runtime."
date: 2026-12-16
draft: false
tags:
  - blood
  - ssg
---

## Architecture

Rubric turns Markdown, templates, and assets into a static site:

```mermaid
flowchart LR
    Content["Markdown + Templates"] --> Engine["Rubric (Blood)"]
    Assets["CSS + Images"] --> Engine
    Engine --> Out["public/"]
```

## Example code

```rust
fn main() {
    let speed = 100;
    println!("{}", speed);
}
```

```sh
rubric build --minify
```

| Stage | Runtime |
| :--- | ---: |
| Markdown | Blood |
| Images | Blood |
