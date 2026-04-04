#  Enforcing Mandatory Fields using UI Policies and Migrating Changes with Update Sets

##  Overview

This project demonstrates how to enforce mandatory fields in ServiceNow using **UI Policies** and how to migrate these configurations across instances using **Update Sets**.

In real-world IT Service Management systems, incomplete incident records can lead to delays, poor prioritization, and inefficient workflows. This project solves that problem by ensuring that critical fields (like **Priority**) are always filled before an incident progresses.

The solution uses a **no-code/low-code approach**, making it easy to implement and maintain.


##  Objectives

* Enforce mandatory fields dynamically using UI Policies
* Apply UI Policy Actions to control field behavior
* Ensure data completeness in incident records
* Capture configuration changes using Update Sets
* Migrate configurations between ServiceNow instances

---

##  Technologies Used

* ServiceNow Platform
* UI Policies
* UI Policy Actions
* Update Sets
* Web Browser (Chrome / Edge)

---

##  Key Features

* Dynamic field validation (no scripting required)
* Automatic enforcement of mandatory fields
* Improved incident data quality
* Easy configuration management
* Seamless migration between environments

---

##  Implementation Steps

### 1. Create UI Policy

* Navigate to: **System UI → UI Policies**
* Click **New**
* Configure:

  * Table: *Incident*
  * Condition: *State = In Progress*
  * On Load: True (optional)
* Click **Submit**

---

### 2. Create UI Policy Action

* Open the created UI Policy
* Go to **UI Policy Actions**
* Click **New**
* Configure:

  * Field Name: *Priority*
  * Mandatory: **True**
  * Read Only: False
* Click **Submit**

---

### 3. Test the UI Policy

* Navigate to **Incident → Create New**
* Change state to **In Progress**
* Verify that **Priority becomes mandatory**

---

##  Migrating Changes using Update Sets

### 1. Create Update Set

* Navigate to: **System Update Sets → Local Update Sets**
* Click **New**
* Set:

  * Name: *Mandatory Field Enforcement*
  * State: In Progress
* Set as **Current**

---

### 2. Capture Changes

* Create or modify UI Policies while Update Set is active
* Changes are automatically recorded

---

### 3. Complete Update Set

* Open Update Set
* Change state → **Complete**

---

### 4. Export Update Set

* Click **Export to XML**

---

### 5. Import in Target Instance

* Navigate to: **Retrieved Update Sets**
* Click **Import Update Set from XML**
* Upload file

---

### 6. Preview & Commit

* Click **Preview Update Set**
* Resolve conflicts
* Click **Commit Update Set**

---

##  Results

* Priority field becomes mandatory when state = *In Progress*
* Prevents incomplete incident records
* Ensures better prioritization and workflow efficiency
* Successfully migrated configurations using Update Sets

---

##  Advantages

* No coding required
* Easy to implement and maintain
* Improves data accuracy
* Enhances incident management workflow
* Supports scalability across multiple instances

---

##  Conclusion

This project demonstrates how ServiceNow UI Policies can be used effectively to enforce business rules and improve system efficiency. By combining UI Policies with Update Sets, organizations can ensure consistent configurations and maintain high-quality data across environments.

---

## Author

**Lakshmi Narayanan V**
CSE Student

---
