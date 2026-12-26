# B&B-Booking-Website

Testing of the Shady Meadows B&B booking application (automationintesting.online), the Restful Booker API and a hotel booking database.

## Testing performed
- Product understanding and risk identification
- Exploratory testing (3 sessions): public booking, admin panel, UI vs API consistency
- API testing with Postman
- Database verification with SQL
- Bug reporting with evidence

## Tools
Postman, SQL, Google Chrome (DevTools), Windows 11

## Bugs reported

| ID | Bug | Area | Severity |
|----|-----|------|----------|
| BUG_01 | Phone field accepts alphanumeric value | UI | Medium |
| BUG_02 | API accepts numeric first name | API | High |
| BUG_03 | API accepts checkout date before check-in date | API | High |
| BUG_04 | API accepts negative price | API | High |
| BUG_05 | API returns HTTP 500 when booking dates are missing | API | High |
| BUG_06 | Invalid booking date sequences | Database | High |
| BUG_07 | Invalid guest email address | Database | Medium |
| BUG_08 | Duplicate captured payments for one booking | Database | Critical |

## Files
- `Product-Understanding-Report.docx`: features, user journeys, risks and questions
- `Exploratory_Testing_Report.docx`: session charters, results and observations
- `BugReport.pdf`: detailed bug reports
- `BUG_Evidence.pdf`: screenshots

## Author
Durgesh Sawale
