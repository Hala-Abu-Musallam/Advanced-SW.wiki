#  Database Tables – HopeConnect

This section documents all the main tables used in the **HopeConnect** MySQL database. Each table represents a core entity within the system, supporting features such as orphan sponsorship, donation management, emergency campaigns, volunteer matching, and transparency reporting.



## List of Tables

| Table Name              | Description                                                                 |
|-------------------------|-----------------------------------------------------------------------------|
| **admin**               | Stores administrator accounts and platform control data.                    |
| **donations**           | Records user donations, including type, amount, and purpose.                |
| **EmergencyCampaign**   | Urgent or time-sensitive donation campaigns (e.g., medical emergencies).    |
| **logistics**           | Manages logistics of donation deliveries, pickups, and distribution.        |
| **notification**        | In-app and email notifications sent to users.                               |
| **orphan**              | Profiles of orphaned children (name, age, health, education, etc.).         |
| **orphanage**           | Registered orphanage institutions connected to the platform.                |
| **payment**             | Payment records tied to donations or sponsorships.                          |
| **request**             | Requests submitted by orphanages for resources or support.                  |
| **revenue**             | Tracks revenue streams (e.g., service fees or sponsorship charges).         |
| **review**              | User feedback and ratings for organizations or campaigns.                   |
| **sponsorshipRequest**  | Sponsorship offers submitted by users to support orphans.                   |
| **trust**               | Public trust and transparency data (impact reports, fund usage).            |
| **user**                | General user accounts (sponsors, volunteers, donors, admins).               |
| **userRole**            | Defines system roles and their associated permissions.                      |
| **volunteer**           | Volunteer profiles, services offered, and availability.                     |

---

>  Each table is implemented as a Sequelize model and interacts with others through foreign key relationships, enabling powerful data-driven features across the platform.
