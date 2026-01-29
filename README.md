# CC Lab 2 – Monolithic Applications

SRN: PES1UG23CS647

## Description
This project demonstrates the limitations of a monolithic architecture using
FastAPI and SQLite. A failure in one module impacts the entire application.

## Features
- User registration and login
- Event listing and registration
- Checkout module
- Load testing using Locust

## Optimization Summary
- Fixed crash in checkout module
- Removed inefficient CPU-intensive loops
- Reduced response time under load using optimized logic

## Tools Used
- FastAPI
- SQLite
- Locust
