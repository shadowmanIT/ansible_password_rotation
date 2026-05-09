## Linux Password Rotation and Device42 Sync
This project automates the monthly rotation of root and admin passwords for Linux systems using Ansible Automation Platform (AAP) 2.5. The automation includes input validation, server updates, and a centralized sync to Device42 that preserves password history.
## Overview
The playbook operates in three phases. First, it validates survey inputs and fetches existing data from Device42. Second, it attempts to update the OS passwords on all target hosts. Third, it generates a summary report and updates the master secrets in Device42 with the new passwords and appended notes.
## Features

* Validation: Ensures new and confirmation passwords match before any system changes are attempted.
* Resilience: Uses block and rescue logic to continue the job even if specific hosts are unreachable or return authentication errors.
* Targeted Update: Uses the unique record ID from Device42 to ensure existing secrets are updated rather than creating duplicate entries.
* History Tracking: Appends the previous password, rotation date, and job status to the notes field of the standing record.
* Summary Report: Provides a consolidated list of hosts that were skipped or encountered errors during the rotation.

## Setup Requirements

   1. AAP 2.5 Execution Environment: Must include the device42.d42 and ansible.builtin collections.
   2. Device42 API Credential: A custom credential in AAP with fields for d42_api_url, d42_api_user, and d42_api_password.
   3. Machine Credential: The SSH and sudo credentials required for connecting to the Linux host inventory.
   4. Survey Configuration: A survey with four password fields named root_pass, confirm_root_pass, admin_pass, and confirm_admin_pass.

## Usage

   1. Launch the Monthly Password Rotation job template in the AAP interface.
   2. Provide the new passwords for the root and admin accounts when prompted by the survey.
   3. Review the Rotation Summary Report in the job output to verify which hosts were successfully updated.
   4. Verify the updated credentials and note history in Device42 under the labels Linux Local Root and Linux Local Admin.

## Security
All tasks involving plain text passwords utilize no_log: true to prevent sensitive information from appearing in the job history, logs, or AAP database.
Would you like to review the final consolidated playbook and role structure to ensure all variables match your environment exactly?

