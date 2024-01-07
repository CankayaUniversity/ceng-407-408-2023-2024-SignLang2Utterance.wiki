# 1. Introduction
## 1.1 Purpose and Scope
This document delineates the software design for the "Sign Language to Speech" project. The project's primary objective is to develop a system that instantly converts sign language gestures into spoken language for users of sign language and individuals with hearing impairments. The system utilizes camera and sensor technology to track users' hand movements and facial expressions.

## 1.2 Definitions and Abbreviations
ASL: American Sign Language
TTS: Text-to-Speech
ML: Machine Learning
UI: User Interface
API: Application Programming Interface

# 2. System Overview
## 2.1. System Context
The system is a software platform that detects sign language gestures, translates these into text, and then vocalizes them into spoken language. It follows users' hand gestures and facial expressions using camera and sensor technology.

## 2.2. System Constraints and Assumptions
Constraints: The system relies on existing camera and sensor technologies and requires high computational capacity for real-time processing.
Assumptions: It is assumed that users have basic technological skills and the system is designed to utilize standard ASL gestures.
Detailed Design
## 3.1. User Interface Design
The user interface is designed to be intuitive and accessible. The layout of the screen is organized to ensure that users can easily understand and navigate the system. The interface includes high-contrast visuals and large buttons, with voice feedback when necessary.

![image](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-SignLang2Utterance/assets/86784517/2ffdf10c-bbd8-4f3c-877f-34012442c619)

![image](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-SignLang2Utterance/assets/86784517/296cb1c6-5ac0-4677-874e-0d287ab13619)


## 3.2. Gesture Recognition and Processing
The system employs advanced machine learning algorithms to recognize and process sign language gestures. This algorithm extensively analyzes hand movements, finger positions, and facial expressions.

## 3.3. Speech Synthesis
Recognized gestures are converted into natural and understandable spoken language using TTS technology. The system offers options for different languages and accents, catering to a broad user base.

## 3.4. User Session Management and Authentication
The system includes secure session management and authentication processes, allowing users to manage their personal preferences and settings. This includes username and password verification and optional two-factor authentication.

## 3.5. Database Design
The database securely and efficiently stores user information, session data, and system logs. It is optimized for high availability and quick query response.

## 3.6. Error Management and Logging
The system incorporates comprehensive error management and logging systems to effectively handle potential issues. This is crucial for correcting user errors, monitoring system performance, and continual improvement.

This design document serves as a critical roadmap for the successful implementation of the project and provides detailed technical guidance at every stage of the project.


## SDD Diagrams

![image](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-SignLang2Utterance/assets/86784517/fa06bbbf-c2a8-49bb-98ee-e401cfd498fb)

![image](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-SignLang2Utterance/assets/86784517/c557f1b0-f27f-4e1d-b690-62fd80c701e9)

![image](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-SignLang2Utterance/assets/86784517/0fb52189-9a9f-4e7a-9fae-036cf4a0e2a4)

![image](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-SignLang2Utterance/assets/86784517/1503b7d9-cffd-4aa3-ae43-8a38ccc359cb)

## 4. Performance and Scalability

## 4.1. System Performance

Data Processing Speed: The system should process sign language gestures in real-time and minimize delays in converting them into speech.
System Stability: The system should maintain stability even with high user numbers or data throughput.
Resource Utilization: Efficient use of system resources (CPU, memory, storage) and optimizing performance under heavy loads.
Response Time: The user interface should be responsive, quickly reacting to user inputs and changes within the system.

## 4.2. Scalability Strategies

Horizontal Scalability: The system should be able to scale by adding more servers or services to meet increasing demand.
Microservices Architecture for Services Management: Organizing system components as independent microservices facilitates scaling specific components as needed.
Dynamic Resource Management: Automatic resource allocation and scaling based on traffic load optimize system performance.
Database Optimization: Continuously monitoring database performance and adjusting query optimizations and database configurations is crucial.

## 5. Security Design

## 5.1. Security Protocols

Data Encryption: Encrypt user data and sensitive information both in transit and at rest.
Network Security: Protect data communication using secure network protocols (e.g., SSL/TLS).
Intrusion Detection and Prevention: Continuous security monitoring, regular security updates, and measures against potential security breaches.

## 5.2. User Data Protection

Privacy Policy: Provide a transparent privacy policy on how users' personal data is used and protected.
Data Access Control: Allow access to user data only for authorized personnel, preventing unnecessary data access.
Data Retention and Disposal Policies: Retain data for the necessary period and securely dispose of it once its useful life is over.

## 5.3. Access Controls

Authentication and Authorization: Implement strong authentication mechanisms (e.g., two-factor authentication) and allow users access only to information they are authorized for.
Role-Based Access Control (RBAC): Assign customized access rights to users based on their roles.
Audit Logs and Monitoring: Record critical system activities and regularly review them to detect suspicious or unauthorized activities.


