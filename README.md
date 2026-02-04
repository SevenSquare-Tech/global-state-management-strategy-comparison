# Global State Management Strategy Comparison

This repository is a monorepo that demonstrates and compares different **global state management strategies** through practical examples. It is structured using **npm workspaces** and managed with **wsrun** for parallel execution.

## 📦 Project Overview

- **Name:** global-state-management-strategy-comparison
- **Version:** 1.0.0
- **License:** MIT
- **Private:** Yes
- **Monorepo:** Yes (npm workspaces)

The goal of this project is to help developers understand trade-offs, patterns, and real-world usage of various global state management approaches by running isolated examples side by side.

[Step-by-Step Guide to Implement Global State Management Strategy in ReactJs.](https://www.sevensquaretech.com/reactjs-global-state-management-strategy-github-code/)

## 🗂 Repository Structure

```
.
├── examples/
│   ├── example-1/
│   ├── example-2/
│   └── ...
├── package.json
└── README.txt
```

Each folder inside `examples/` represents a standalone project demonstrating a specific state management strategy.

## 🚀 Getting Started

### Prerequisites

- Node.js (v16+ recommended)
- npm (v7+ for workspace support)

### Install Dependencies

From the root of the repository:

```
npm install
```

## ▶️ Available Scripts

### Start All Examples

Runs all example projects in parallel:

```
npm run start
```

### Clean All Projects

Removes `node_modules` from all workspaces and the root:

```
npm run clean
```

### Clean Only Workspaces

```
npm run clean:projects
```

### Clean Root node_modules

```
npm run clean:top
```

## 🛠 Tooling Used

- **npm workspaces** – monorepo management
- **wsrun** – run commands across workspaces in parallel
- **concurrently** – execute multiple commands at once

## 🎯 Use Cases

- Compare Redux vs Context API vs Zustand vs other state solutions
- Learn performance and scalability trade-offs
- Reference architecture patterns for real-world apps
- Teaching and experimentation
