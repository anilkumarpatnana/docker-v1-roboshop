# docker-v1-roboshop

Containerized setup of the **RoboShop** microservices e-commerce application using individual Dockerfiles for each service.

## Overview

This repository contains the `v1` Docker configurations for the 10 core RoboShop services—databases, message broker, backend APIs, and the web frontend[cite: 2]. Unlike the `v2` repository (which uses multi-stage Alpine builds and Docker Compose)[cite: 1], this repository is structured for building and running each service container individually using standard `docker` CLI commands[cite: 2].

## Repository Structure

```text
docker-v1-roboshop/
├── cart/
├── catalogue/
├── frontend/
├── mongodb/
├── mysql/
├── payment/
├── rabbitmq/
├── redis/
├── shipping/
└── user/
