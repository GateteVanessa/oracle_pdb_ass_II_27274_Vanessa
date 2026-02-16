# Name:Gatete Vanessa

# ID:27274

# Oracle Multitenant Architecture Assignment II

**PDB Name Created:** Va_pdb_27274
**Issues Encountered:** Yes

---

## 1. Overview of Tasks

This repository demonstrates the practical application of Oracle Multitenant Architecture. The project involved:

- Configuring a Container Database (CDB) connection.
- Creating and opening a permanent Pluggable Database (PDB).
- Managing administrative users within a specific PDB container.
- Testing the PDB lifecycle through the creation and complete removal of a temporary database.
- Monitoring the environment using Oracle management tools.

## 2. Oracle Environment Used

- **Database:** Oracle Database 21c Express Edition (XE)
- **Tools:** Oracle SQL Developer, SQL Plus, and OEM Database Express
- **Operating System:** Windows 11

## 3. Explanation of Tasks

### Task 1: Create a New Pluggable Database

- **Action:** Created the permanent PDB named `Va_pdb_27274` from the `pdbseed` template.
- **User Setup:** Created a local user `Vanessa_plsqlauca_27274` and granted `DBA` privileges.

**Evidence:**
![PDB Creation](screenshots/task1_pdb_creation.png)
_Figure 1: Successful execution of the PDB creation command._

![User Setup](screenshots/task1_user_open_state.png)
_Figure 2: Verification of the permanent user and session container switch._

![Grant Success](screenshots/grant%20success.png)
_Figure 3: Confirmation of administrative privileges granted to the user._

---

### Task 2: Create and Delete a PDB

- **Temporary PDB:** `Va_to_delete_pdb_27274`
- **Action:** Demonstrated the PDB lifecycle by creating a secondary database, verifying its existence, and then dropping it completely including all associated datafiles.

**Evidence:**
![PDB Exists](screenshots/task2_pdb_exists.png)
_Figure 4: Verification of the temporary PDB existence in the container list._

![PDB Deletion](screenshots/task2_pdb_deletion.png)
_Figure 5: Confirmation of the drop command for the temporary PDB._

---

### Task 3: Oracle Enterprise Manager (OEM) & Verification

- **Action:** Verified the multitenant environment status. Due to display latency in the web-based OEM dashboard, the SQL Developer DBA panel was used to confirm PDB properties and health.

**Evidence:**
![PDB Verification](screenshots/task3_pdb_verification.png)
_Figure 6: Environment verification via the SQL Developer management dashboard showing PDB status._

---

## 4. Challenges Faced and Solutions

- **Challenge 1: Listener Connection Failure (ORA-12541).**
  - **Solution:** The TNS Listener service was stopped. I opened Windows Services and manually started `OracleOraDB21Home1TNSListener`.
- **Challenge 2: OEM Containers Display.**
  - **Solution:** The web-based OEM dashboard showed "No data to display." I verified the status using the SQL Developer DBA panel to confirm the PDBs were correctly configured and open in READ WRITE mode.

## 5. Integrity Statement

I confirm that this technical report and all associated tasks were completed by me independently.
