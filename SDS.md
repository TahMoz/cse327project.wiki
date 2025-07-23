**Project:** Online Shopping Store

**Team Members:** [Fk,SSD,MM,TM,AA]

**Tools:** Sphinx, MkDocs, Swagger

**Standards:** PEP 8 (code style), PEP 257 (docstrings)

# 1. Introduction : 
## 1.1 Purpose
This document defines the software design for an online shopping platform. It describes the system’s components, architecture, class design, and database structure, guiding developers and reviewers throughout the implementation lifecycle.

## 1.2 Scope
Covers user registration/login, product browsing, cart functionality, order placement, and admin operations (product management, order viewing). Focuses on web-based client and server using Python (Django) and MySQL.
## 1.3 Audience
* Developers

* Testers

* Project Managers

* Instructors/Evaluators

## 1.4 Document Conventions

* Code uses Python 3.x

* **Class names:** PascalCase

* **Methods:** snake_case()

* **Database fields:** snake_case

* **Types:** int, str, float, bool

* Diagrams follow UML standards

# 2. System Overview

The Online Shopping Store allows users to register, log in, browse and filter products, add them to a cart, and place orders. Admin users manage products and view customer orders.

## 2.1 System Block Diagram


# 3. Architecture Design

## 3.1 Architecture Style

* Client-Server Model

* MVC (Model-View-Controller) Backend Structure

## 3.2 Technologies Used

* **Frontend:** HTML5, CSS3, JavaScript

* **Backend:** Python (Flask)

* **Database:** MySQL

* **API Documentation:** Swagger

* **Security:** JWT, bcrypt

* **Documentation:** MkDocs, Sphinx

## 3.3 Component Interaction Diagram



# 4. Description of Design Components

## 4.1 Server-Side (Flask )

* RESTful API

* Handles auth, business logic, cart/order flow

## 4.2 Client-Side (Web)
* HTML/CSS/JS

* UI for browsing products, cart, checkout

## 4.3 Third-Party Services

* JWT for user sessions

* bcrypt for password hashing

* Swagger for API exploration

* MySQL for relational data storage

# 5. High-Level Component Design

* Component Dependencies
* Frontend depends on Flask API for data

* Flask API depends on MySQL for data storage

* Auth components depend on JWT and bcrypt

# 6. Class Diagrams

## 6.1 UML Diagram