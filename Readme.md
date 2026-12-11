# Tech Society Applicant Tracker & Validator

A Python command-line application built using **Object-Oriented Programming (OOP)** and **Regular Expressions (`re`)** to manage, validate, and display student applications for a college tech society.

*(Note: While you mentioned learning data visualization, this script is a CLI-based OOP & Regex utility rather than a visualization project—so the README below is tailored accurately to what this code actually does!)*

---

## ✨ Features

* **OOP-Based Applicant Modeling:** Encapsulates applicant attributes (`name`, `rollno`, `year`, `number`, `mail_id`) inside an `Applicant` class and tracks all valid instances in a class-level registry (`applicant_details`).
* **Roll Number Validation:** Uses a `@staticmethod` (`valid_rollno`) to verify that entered roll numbers meet the required 8-character length.
* **KIIT Email Validation:** Includes a regex-powered `@staticmethod` (`valid_mail`) to validate official institutional email addresses matching the numeric `@kiit.ac.in` format.
* **Batch CLI Entry:** Prompts the user for the number of applicants to register and sequentially collects their details via terminal input.
* **Formatted Record Display:** Supports viewing individual applicant profiles (`show_applicant`) as well as listing all stored applicants at once (`show_all_applicant`).
