# Notification System Trigger Rules

This document defines the trigger rules for generating and sending notifications within the investor-startup platform. The system supports bidirectional notifications to keep both investors and startups informed of relevant activities and interactions.

---

## Investor-to-Startup Notification Triggers

| # | Event                          | Triggered by | Target  | Condition                                 | Notification Type | Message                                                    | Delivery Method     | Action Link     | Priority |
|---|--------------------------------|---------------|---------|-------------------------------------------|--------------------|-------------------------------------------------------------|----------------------|------------------|----------|
| 1 | Investor Saves a Startup Profile | Investor      | Startup | Investor adds startup to their saved list | `startup_saved`    | “Investor [Investor Name] started following your startup.” | In-app, Email        | Dashboard        | High     |
| 2 | Investor Follows a Project | Investor      | Startup | Investor follows a specific project | `project_followed`    | “Investor [Investor Name] started following your project [Project Title].” | In-app, Email        | Dashboard        | High     |
| 3 | Investor Sends Direct Message    | Investor      | Startup | Investor sends a direct message to startup| `message_received` | “Investor [Investor Name] sent you a message.”             | In-app, Email        | Message thread   | High     |



## Startup-to-Investor Notification Triggers

| # | Event                    | Triggered by | Target                        | Condition                                         | Notification Type  | Message                                                       | Delivery Method     | Action Link     | Priority |
|---|--------------------------|---------------|-------------------------------|---------------------------------------------------|---------------------|----------------------------------------------------------------|----------------------|------------------|----------|
| 1 | Startup Responds to Message | Startup      | Investor                      | Startup replies to investor's message             | `message_received`  | “[Startup Name] replied to your message.”                    | In-app, Email        | Message thread   | High     |
| 2 | Project Updates             | Startup      | Investor (who saved startup)  | Startup makes significant updates to their project| `project_updated`   | “[Startup Name] has updated their project [Project Title].” | In-app, Email        | Project page     | Medium   |


## System Notification Triggers

| # | Event                   | Triggered by | Target               | Condition                                                   | Notification Type   | Message                                                        | Delivery Method     | Action Link                 | Priority |
|---|-------------------------|---------------|----------------------|--------------------------------------------------------------|----------------------|------------------------------------------------------------------|----------------------|-----------------------------|----------|
| 1 | Platform Activity Summary | System        | Investor & Startup   | Weekly scheduled trigger (if user has activity)              | `activity_summarized`| “Your weekly activity summary is ready.”                       | In-app, Email        | Activity dashboard          | Low      |
| 2 | Match Recommendation      | System        | Investor & Startup   | System algorithm identifies high compatibility match         | `match_suggested`    | “We found a potential match for you: [Startup Name].”          | In-app, Email        | Matched startup profile page| Medium   |


---
## Notification Types and Payload Structure
Payloads may be stored using a JSON field (payload) in the database to allow dynamic and flexible data structure for different types.

### Notification Types and Payloads

| Type | Description | Payload Fields |
|------|-------------|-------------------|
| `startup_saved` | Investor saved a startup profile | `id`, `timestamp`, `priority`, `triggered_by`, `target`, `message`, `action_link`, `delivery_methods`, `metadata` |
| `project_followed` | Investor started following a specific project | `id`, `timestamp`, `priority`, `triggered_by`, `target`, `message`, `action_link`, `delivery_methods`, `metadata` |
| `message_received` |A direct message sent by an investor to a startup | `id`, `timestamp`, `priority`, `triggered_by`, `target`, `message`, `action_link`, `delivery_methods`, `metadata`|
| `project_updated` | Startup made significant updates to their project | `id`, `timestamp`, `priority`, `triggered_by`, `target`, `message`, `action_link`, `delivery_methods`, `metadata`|
| `activity_summarized` | Weekly platform activity digest for user | `id`, `timestamp`, `priority`, `triggered_by`, `target`, `message`, `action_link`, `delivery_methods`, `metadata`|
| `match_suggested` | System algorithm identifies high compatibility match | `id`, `timestamp`, `priority`, `triggered_by`, `target`, `message`, `action_link`, `delivery_methods`, `metadata` |

### Example Payloads

##### Type: `startup_saved`
```json
{
    "id": "startup_saved_001",
    "timestamp": "2024-08-06T14:30:25Z",
    "priority": "high",
    "triggered_by": "investor_123",
    "target": "startup_123",
    "message": "Investor John Smith started following your startup.",
    "action_link": "https://craftmerge.com/dashboard",
    "delivery_methods": ["in_app", "email"],
    "metadata": {
      "investor_id": "investor_12345",
      "investor_name": "John Smith",
      "investor_profile_pic": "https://cdn.example.com/profiles/john_s.jpg",
      "startup_id": "startup_67890",
      "startup_name": "TechFlow Analytics",
      "followed_at": "2024-08-06T14:30:25Z"
    }
}
```
---

## User Preference Integration

The notification system respects user preferences for frequency and delivery methods:

#### Frequency Options
| Preference | Description | Examples | Frequency |
|------------|-------------|----------|-----------|
| **Immediate** | High-priority items requiring prompt attention | Direct messages | Sent instantly upon trigger |
| **Daily Digest** | Medium-priority items grouped into daily summary | Project updates, Match suggestions | Once per day |
| **Weekly Summary** | Low-priority items bundled into weekly overview | Platform activity highlights, engagement trends | Once per week |
| **Disabled** | User opts out of specific notification types | Any notification type | No delivery |
---

Users can configure their notification preferences in the **Account Settings > Notifications** section.