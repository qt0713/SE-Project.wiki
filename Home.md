Sprint 1 Planning

Date: January 24, 2025  
Participants: Haoyang Xie, Bochun Yuan, Changwei Li, Xin Min, Qianyi Liu

Sprint Goals
- Implement user authentication system
- Create basic map visualization interface
- Develop initial scooter rental simulation functionality
- Set up database schema for user and scooter entities

Task Breakdown
| Task | Assignee | Estimated Hours | Priority |
|------|----------|----------------|----------|
| Setup project repository structure | Haoyang Xie | 5 | High |
| Implement user registration API | Changwei Li | 10 | High |
| Create login page UI | Bochun Yuan | 8 | High |
| Develop map component integration | Bochun Yuan | 15 | Medium |
| Create scooter entity service | Changwei Li | 12 | Medium |
| Implement unit tests for auth module | Xin Min | 10 | Medium |
| Document API endpoints | Qianyi Liu | 6 | Low |

Technical Decisions
1. Map API Selection: Initially planned to use Google Maps API, but considering OpenStreetMap as an alternative due to licensing concerns.
2. Authentication Method: Will implement JWT-based authentication with refresh token mechanism.
3. Database Choice: MongoDB selected for flexible schema design to accommodate evolving data requirements.

Risk Assessment
- The map API integration might require additional permissions that could delay implementation.
- User authentication security needs thorough testing to prevent vulnerabilities.