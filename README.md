# 🗳️ E-Voting Website: Secure STEM Society Platform

![Architecture](https://img.shields.io/badge/Architecture-Single--File_HTML-orange)
![UI Status](https://img.shields.io/badge/UI-Modern_Gradient-blueviolet)
![Responsive](https://img.shields.io/badge/Design-Fully_Responsive-success)

**E-Voting Website** is a modern, high-fidelity digital voting ecosystem designed for the STEM Society. This platform streamlines the election process with a focus on transparency, user engagement, and data-driven insights.

##  Core Features

###  User Dashboard & Identity
* **Personalized Hub:** Includes a greeting and high-level statistics like Total Users (1,247), Active Candidates (8), and Votes Cast (892).
* **Participation Tracking:** Profile pages display the member's STEM ID, department, and a complete history of election participation.
* **Authentication Suite:** Dedicated, branded portals for account creation and secure sign-in.

###  Interactive Voting System
* **Digital Ballot:** Users can browse detailed candidate cards organized by society roles (President, VP, Secretary, and Treasurer).
* **Animated Feedback:** Features a custom ballot-box animation that triggers upon vote submission to provide a tactile digital experience.
* **Vote Summary:** A verification section allows voters to review their selections for all positions before final submission.

###  Real-Time Analytics (Live Results)
* **Visual Timelines:** A "Voting Activity Timeline" chart tracks engagement levels throughout the election day.
* **Demographic Breakdown:** Donut charts illustrate voter turnout across different departments like System Dev, Web Dev, and Animation.
* **Live Leaderboard:** Progress bars show the real-time percentage of votes for each candidate.

###  Administrative Suite
* **Comprehensive Oversight:** A dedicated Admin Dashboard for tracking registered voters and candidate counts.
* **User Management:** Tabbed interfaces for User Registration, Candidate Registration, and Election Settings.

##  Technical Architecture
This project is built with a **Portable Single-File Architecture**. Each page is a self-contained unit:
* **HTML5:** Semantic structure for all voting components.
* **CSS3:** Internal styles featuring modern gradients, flexbox layouts, and responsive media queries.
* **JavaScript:** Internal logic for animations, chart rendering, and interactive UI states.

##  Interface Preview

| Feature | Visual Demonstration |
| :--- | :--- |
| **Home Page**
**Professional Landing Page:** Featuring a strategic hero section, "How it Works" guide, and society impact metrics.| ![Screenshot_4-12-2025_111137_](https://github.com/user-attachments/assets/df253ab3-7ed3-43d2-8361-66cb5bdd234e) |

| **Voting Portal** 
**Interactive Voting Portal:** Features intuitive candidate cards and a kinetic **ballot-box animation** for an immersive user experience.|<img width="2800" height="5646" alt="_D__Electoral-System_public_vote html" src="https://github.com/user-attachments/assets/440859eb-4b71-493e-9bb1-ab5b08f00b59" /> |

| **Live Results** 
**Data Visualization Suite:** Real-time dashboards displaying participation trends, voter demographics, and live standings via dynamic charts.|![Screenshot_4-12-2025_111343_](https://github.com/user-attachments/assets/7a904211-823c-4473-b00a-7cacbe8a4af9) |

| **Admin Panel** 
**Administrative Interface:** A comprehensive frontend control panel for managing voter lists, candidate profiles, and election states. |<img width="1866" height="2146" alt="_D__Electoral-System_public_admin html" src="https://github.com/user-attachments/assets/9cf92495-1f5e-448e-b9f7-1b05c5d21165" /> |


## 📂 Project Structure
```text
├── index.html          # Landing Page & "How It Works"
├── dashboard.html      # User Statistic Hub
├── voting.html         # Interactive Ballot & Animation logic
├── results.html        # Live Charts & Analytics
├── admin.html          # Administrative Management
├── profile.html        # Member Identity & Election History
├── login.html          # Authentication portal
└── signup.html         # STEM ID registration
