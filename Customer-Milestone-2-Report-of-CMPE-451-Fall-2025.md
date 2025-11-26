## Introduction

## Team Members

- [Abdurrahman Arslan](https://github.com/bounswe/bounswe2025group5/wiki/Abdurrahman-Arslan)
- [Serdar Bahar](https://github.com/bounswe/bounswe2025group5/wiki/Serdar-Bahar)
- [Abdülkerim Kasar](https://github.com/bounswe/bounswe2025group5/wiki/Abd%C3%BClkerim-Kasar)
- [Yusuf Onur Öksüz](https://github.com/bounswe/bounswe2025group5/wiki/Yusuf-Onur-%C3%96ks%C3%BCz)
- [Cengiz Bilal Sarı](https://github.com/bounswe/bounswe2025group5/wiki/Cengiz-Bilal-Sar%C4%B1)
- [Yüksel Eren Şen](https://github.com/bounswe/bounswe2025group5/wiki/Y%C3%BCksel-Eren-%C5%9Een)
- [Osman Yusuf Tosun](https://github.com/bounswe/bounswe2025group5/wiki/Osman-Yusuf-Tosun)
- [Emre Kılıç](https://github.com/bounswe/bounswe2025group5/wiki/Emre-K%C4%B1l%C4%B1%C3%A7)
- [Arda Yalçındağ](https://github.com/bounswe/bounswe2025group5/wiki/Arda-Yal%C3%A7%C4%B1nda%C4%9F)
- [Bartu Konca](https://github.com/bounswe/bounswe2025group5/wiki/Ali-Bartu-Konca)

# Table of Contents
* [1. A Summary of the Customer Feedback and Reflections](https://github.com/bounswe/bounswe2025group5/wiki/Customer-Milestone-2-Report-of-CMPE-451-Fall-2025#1-a-summary-of-the-customer-feedback-and-reflections)
* [2. List and Status of All the Project Deliverables](https://github.com/bounswe/bounswe2025group5/wiki/Customer-Milestone-2-Report-of-CMPE-451-Fall-2025#2-list-and-status-of-all-the-project-deliverables)
* [3. Evaluation of the Status of Deliverables and its Impact on the Project Plan](https://github.com/bounswe/bounswe2025group5/wiki/Customer-Milestone-2-Report-of-CMPE-451-Fall-2025#3-evaluation-of-the-status-of-deliverables-and-its-impact-on-the-project-plan)
* [4. Evaluation of Tools and Processes Used to Manage the Team Project](https://github.com/bounswe/bounswe2025group5/wiki/Customer-Milestone-2-Report-of-CMPE-451-Fall-2025#4-evaluation-of-tools-and-processes-used-to-manage-the-team-project)
* [5. The Requirements Addressed in This Milestone](https://github.com/bounswe/bounswe2025group5/wiki/Customer-Milestone-2-Report-of-CMPE-451-Fall-2025#5-the-requirements-addressed-in-this-milestone)
* [6. Planning and Team Process](https://github.com/bounswe/bounswe2025group5/wiki/Customer-Milestone-2-Report-of-CMPE-451-Fall-2025#6-planning-and-team-process)
* [7. Utilized Standards](https://github.com/bounswe/bounswe2025group5/wiki/Customer-Milestone-2-Report-of-CMPE-451-Fall-2025#7-utilized-standards)
* [8. UX Design](https://github.com/bounswe/bounswe2025group5/wiki/Customer-Milestone-2-Report-of-CMPE-451-Fall-2025#8-ux-design)
* [9. Testing](https://github.com/bounswe/bounswe2025group5/wiki/Customer-Milestone-2-Report-of-CMPE-451-Fall-2025#9-testing)
* [10. Individual Contributions](https://github.com/bounswe/bounswe2025group5/wiki/Customer-Milestone-2-Report-of-CMPE-451-Fall-2025#9-testing)

# 1. A Summary of the Customer Feedback and Reflections

# 2. List and Status of All the Project Deliverables

# 3. Evaluation of the Status of Deliverables and its Impact on the Project Plan

# 4. Evaluation of Tools and Processes Used to Manage the Team Project

# 5. The Requirements Addressed in This Milestone

# 6. Planning and Team Process

# 7. Utilized Standards
## 7.1. Activity Streams 2.0
Activity Streams 2.0 defines a JSON data model for describing social activities, such as liking posts, following other users or any other action performed by an actor on an object.

In our project, we use this standard to structure our notifications in a consistent and semantically meaningful format. Although Activity Streams 2.0 does not define notification delivery or system side reactions, it provides a semantic model for describing actions that other subsystems can interpret.

Our project uses the Activity Streams 2.0 formatted activity data to drive internal notification behavior. This approach aligns with the intended use of Activity Streams 2.0, providing structured, semantically clear descriptions of actions.

### 7.1.1. Requirements

#### 7.1.1.1. Use of the @context Field
Activity Streams 2.0 requires the inclusion of an @context field to declare the semantic vocabulary so that external processors can interpret the document correctly. The activity log produced by the system includes "@context": "https://www.w3.org/ns/activitystreams", declaring that all fields in the activity object follow the Activity Streams 2.0 vocabulary. This makes the logged activities interpretable by Activity Streams 2.0 compatible systems.


#### 7.1.1.2. Use of Standard Activity Properties
Activity Streams defines fields such as:

- type —> the kind of activity performed

- actor —> the entity performing the action

- object —> the item upon which the action was performed

- target —> an optional secondary entity

- published —> timestamp of the activity

In our project, the notifications include all these fields:

- The type field reflects the activity verb e.g., Like, Comment, Create.

- The actor field contains a nested structure with type and id, describing who performed the action.

- The object field contains a similar nested structure describing the entity that is affected.

- The target field is includes the list of users affected by the event i.e. the users that will be notified.

- The published field is generated using an Java's time class, which aligns with Activity Streams 2.0’s expectation for timestamp formatting.

Our model matches the Activity Streams 2.0's conceptual model for activities and ensures structural compliance.


#### 7.1.1.3. Use of Identifiers for Entities
Activity Streams 2.0 encourages the use of globally unique identifiers i.e. id's within actor, object, and target representations.

In our project, each entity that is placed into the logger and notification structure includes an id field. While the identifiers in the current system are internal identifiers rather than full IRIs, they satisfy the structural requirement. The model is extensible so that these identifiers can later be replaced with URLs if inter-service interoperability is desired.

#### 7.1.1.4 JSON Compatible Structure

Activity Streams 2.0 activities must be represented in a JSON format.

In our project, all activity logs and notifications are serialized as JSON objects consistent with the Activity Streams 2.0 structure. The output is loggable, parsable, and could be used directly by Activity Streams 2.0 compatible processors.

### 7.1.2 Relevant Development Artifacts
#### 7.1.2.1. Issue
- [The Issue](https://github.com/bounswe/bounswe2025group5/issues/456): This issue describes the functionality of logging activites and sending notifications.
#### 7.1.2.2. Pull Requests
- [Main PR](https://github.com/bounswe/bounswe2025group5/pull/622): In this PR, the functionality of sending notifications were added.
- [Last PR](https://github.com/bounswe/bounswe2025group5/pull/655): Before this PR, the notifications were sent as a message. In this PR, they were changed so that they sent the relevant fields, and the message would be constructed in the frontend.

# 8. UX Design

# 9. Testing

# 10. Individual Contributions

## 10.1 Abdurrahman Arslan

### Responsibilities

### Main contributions

### Significant issues

#### Code-related
*
*
*

#### Non-code-related
*
*
*

#### Pull requests created, merged, or reviewed

#### Additional information

## 10.2 Serdar Bahar

### Responsibilities

### Main contributions

### Significant issues

#### Code-related
*
*
*

#### Non-code-related
*
*
*

#### Pull requests created, merged, or reviewed

#### Additional information

## 10.3 Abdülkerim Kasar

### Responsibilities

### Main contributions

### Significant issues

#### Code-related
*
*
*

#### Non-code-related
*
*
*

#### Pull requests created, merged, or reviewed

#### Additional information

## 10.4 Emre Kılıç

### Responsibilities

### Main contributions

### Significant issues

#### Code-related
*
*
*

#### Non-code-related
*
*
*

#### Pull requests created, merged, or reviewed

#### Additional information

## 10.5 Ali Bartu Konca

### Responsibilities

### Main contributions

### Significant issues

#### Code-related
*
*
*

#### Non-code-related
*
*
*

#### Pull requests created, merged, or reviewed

#### Additional information

## 10.6 Yusuf Onur Öksüz

### Responsibilities

### Main contributions

### Significant issues

#### Code-related
*
*
*

#### Non-code-related
*
*
*

#### Pull requests created, merged, or reviewed

#### Additional information

## 10.7 Cengiz Bilal Sarı

### Responsibilities

### Main contributions

### Significant issues

#### Code-related
*
*
*

#### Non-code-related
*
*
*

#### Pull requests created, merged, or reviewed

#### Additional information

## 10.8 Yüksel Eren Şen

### Responsibilities

### Main contributions

### Significant issues

#### Code-related
*
*
*

#### Non-code-related
*
*
*

#### Pull requests created, merged, or reviewed

#### Additional information

## 10.9 Osman Yusuf Tosun

## 10.10 Arda Yalçındağ

### Responsibilities

### Main contributions

### Significant issues

#### Code-related
*
*
*

#### Non-code-related
*
*
*

#### Pull requests created, merged, or reviewed

#### Additional information