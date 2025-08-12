# CI/CD Pipeline for Node.js Hello World App

## Overview
A simple Node.js Hello World application with a complete CI/CD pipeline using Docker and GitHub Actions.

## Features
- Docker containerization (port 8080)
- CI pipeline for build & test
- CD pipeline to push image to Docker Hub and simulate staging deployment
- Rollback capability

## Setup Instructions
1. Clone this repository.
2. Add GitHub secrets:
   - `DOCKER_USERNAME` → your Docker Hub username
   - `DOCKER_PASSWORD` → your Docker Hub token
3. Push to the `main` branch to trigger CI/CD.

## Tools Used
- Docker
- GitHub Actions
- Docker Hub

## Dummy Tests
A dummy test is included to ensure the CI pipeline passes.
