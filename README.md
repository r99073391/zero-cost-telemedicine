
# Telemedicine Registration System

For years, patients seeking Telemedicine services at Kamphaeng Phet Hospital had to register exclusively by phone. This process relied on nursing staff to receive calls and manage patient registrations, making it difficult to keep track of every patient's request.

To address this long-standing challenge, I developed a web-based registration system that allows patients to register independently, 24 hours a day, without having to wait for nursing staff to receive their calls.

Before development, I personally observed the nursing staff's workflow on-site at **7:00 AM** to understand their actual operational needs. I then reverse-engineered the existing Google Apps Script, originally developed by another developer without documentation, and modernized the system while preserving the familiar workflow for nursing staff.

The result was a more accessible registration process for patients without disrupting the nurses' existing workflow or requiring additional training.

From requirements gathering with a **Senior Professional Nurse** to delivering a completed web application in just **1 month**.

The entire project was developed using **free services, with a total budget of 0 THB**.

---

A web-based registration system developed to support Telemedicine services at Kamphaeng Phet Hospital, serving a community of 40K+ residents.

**Official Service Reference:** [Kamphaeng Phet Municipality – Telemedicine Services](https://www.kppmu.go.th/news-detail?hd=1&id=124000)

## Screenshots


<p align="center">
  <img src="https://res.cloudinary.com/dpa96jvla/image/upload/v1789533029/1747791924700_124000_g4_vc7jbg.jpg" width="45%" height="600" />
  <img src="https://res.cloudinary.com/dpa96jvla/image/upload/v1796868564/1747791923805_124000_g2_utfiq5.jpg" width="45%" height="600" />
  <br />
  <img src="https://res.cloudinary.com/dpa96jvla/image/upload/v1796868599/1747791923014_124000_g0_kabidp.jpg" width="45%" height="600" />
  <img src="https://res.cloudinary.com/dpa96jvla/image/upload/v1798682438/1747791923441_124000_g1_w9jxpt.jpg" width="45%" height="600" />
</p>

## Key Features

- **24/7 Patient Registration:** Patients can register for Telemedicine services anytime without waiting for staff to answer phone calls.
- **24/7 LINE Notifications:** Automated registration notifications are delivered to nursing staff through LINE.
- **Familiar Workflow:** Preserves the existing workflow for nursing staff, requiring no additional training.
- **Zero-Cost Development:** Built entirely using free services, with a total development budget of 0 THB.

## System Architecture

```mermaid
flowchart TD
    A[Patient] --> B[Next.js Web Application]
    B -->|API Request| C[Google Apps Script]
    C -->|Store Registration Data| D[(Google Sheets)]
    C -->|Push Notification| E[LINE Messaging API]
    E --> F[Nursing Staff]
```

## Tech Stack

- **Frontend:** Next.js, Tailwind CSS
- **Backend:** Google Apps Script
- **Data Storage:** Google Sheets
- **Messaging:** LINE Messaging API
