# nodejs-no-pipeline-service

Simple Node.js Express service for testing Tekton Pipeline Manager agent's pipeline creation capability (TC-001).

## Purpose

This service intentionally has NO pipeline configuration. The Tekton Pipeline Manager agent should:
- Detect Node.js from package.json
- Identify Express framework from dependencies  
- Automatically create .planton/pipeline.yaml with git-checkout, buildkit, and kustomize-build tasks
- Submit a pull request with the generated pipeline

## Running Locally

```bash
npm install
npm start
```

Server runs on port 3000 with endpoints:
- GET / - JSON response
- GET /health - Health check
