# CLEMMS Behavioral Modelling — Sequence Diagrams

This file contains the updated Mermaid sequence diagrams for the **Computer Lab Equipment Maintenance Management System (CLEMMS)**, aligned with the Class Diagram (`User`, `Lab Assistant`, `Lab Coordinator`, `Computer`, `Fault Ticket`, `Maintenance Task`, `Software`, `Report`) and Functional Requirements (`FR03`–`FR19`).

### How to Import into draw.io (diagrams.net)
1. Upload or commit this `.md` file to your GitHub repository (or copy any single `mermaid` code block below).
2. Open **draw.io** (`app.diagrams.net`).
3. Go to the top menu: **Arrange** $\rightarrow$ **Insert** $\rightarrow$ **Advanced** $\rightarrow$ **Mermaid...**
4. Paste the code from one of the blocks below and click **Insert**.
5. *(Optional)* Customize box colors, fonts, or spacing in draw.io before exporting as PNG/SVG for your report.

---

## Phase 1: Fault Report Submission (Steps 1–11)

```mermaid
sequenceDiagram
    autonumber
    actor User as Student / Lecturer
    participant UI as :CLEMMS Interface
    participant FT as :Fault Ticket
    participant PC as :Computer

    User->>UI: viewDashboard(labID)
    UI->>PC: getComputerStatus(labID)
    PC-->>UI: displayStatusMap()
    UI-->>User: showColorCodedPCs()

    User->>UI: submitFaultReport(labID, computerNo, faultType, desc)
    UI->>+FT: submitTicket(faultType, desc)
    FT->>FT: generateTicketID()
    FT->>+PC: updateStatus("Out of Order")
    PC-->>-FT: statusUpdated
    FT-->>-UI: ticketCreated(ticketID, "Pending")
    UI-->>User: displayTicketConfirmation(ticketID)
```

---

## Phase 2: Task Claiming and Repair Update (Steps 12–30)

```mermaid
sequenceDiagram
    autonumber
    actor LA as Lab Assistant
    participant UI as :CLEMMS Interface
    participant FT as :Fault Ticket
    participant MT as :Maintenance Task
    participant PC as :Computer

    %% Part I: Claiming the Ticket (Steps 12-23)
    set autonumber 12
    LA->>UI: viewPendingTickets(labID)
    UI->>FT: getPendingTickets(labID)
    FT-->>UI: returnTicketList()
    UI-->>LA: displayPendingTickets()

    LA->>UI: claimTicket(ticketID, assistantID)
    UI->>+FT: assignTicket(ticketID)
    FT->>+MT: createMaintenanceTask(ticketID, assistantID, scheduleDate)
    MT->>+PC: updateStatus("Under Maintenance")
    PC-->>-MT: statusUpdated
    MT-->>-FT: taskCreated(taskID, "In Progress")
    FT-->>-UI: ticketClaimed("In Progress")
    UI-->>LA: displayClaimedTask(taskID)

    %% Part II: Finishing the Repair (Steps 24-30)
    LA->>UI: completeMaintenance(taskID, repairDetails, sparepartUsed)
    UI->>+MT: updateStatus("Completed", repairDetails, sparepartUsed)
    MT->>+FT: updateStatus("Completed")
    FT-->>-MT: ticketUpdated
    MT->>+PC: updateStatus("Working")
    PC-->>-MT: statusUpdated
    MT-->>-UI: maintenanceCompleted()
    UI-->>LA: displaySuccessMessage()
```

---

## Phase 3: Administrative Oversight, Automated Alerts & Reporting (Steps 31–48)

```mermaid
sequenceDiagram
    autonumber
    actor LC as Lab Coordinator
    actor LA as Lab Assistant
    participant UI as :CLEMMS Interface
    participant MT as :Maintenance Task
    participant SW as :Software
    participant RP as :Report

    %% Part I: Dynamic Task Reassignment (Steps 31-38)
    set autonumber 31
    LC->>UI: viewAllPendingTasks()
    UI->>MT: getPendingTasks()
    MT-->>UI: returnTaskList()
    UI-->>LC: displayLabTasks()

    LC->>UI: reassignTask(taskID, newAssistantID)
    UI->>+MT: updateAssignedAssistant(taskID, newAssistantID)
    MT-->>-UI: taskReassigned("Pending")
    UI-->>LC: displayReassignmentConfirmation()

    %% Part II: Automated Software Update & License Alerts (Steps 39-42)
    SW->>+SW: checkDueDates()
    SW->>UI: sendReminder(softwareID, updateDate, licenseExpiryDate)
    UI-->>-SW: alertTriggered()
    UI-->>LA: displaySoftwareAlert(softwareName, deadline)

    %% Part III: Maintenance Summary Report Generation (Steps 43-48)
    LC->>UI: requestMaintenanceReport(reportType, dateRange)
    UI->>+RP: generateReport(reportType, dateRange)
    RP->>+MT: fetchCompletedTasks(dateRange)
    MT-->>-RP: returnMaintenanceRecords()
    RP-->>-UI: reportGenerated(reportID)
    UI-->>LC: downloadReport(reportID)
```