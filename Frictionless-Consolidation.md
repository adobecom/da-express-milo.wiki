Requirements and Ticket: https://jira.corp.adobe.com/browse/MWPW-181457

# Contexts
We currently author **3 separate blocks** on quick action pages:
* ax columns block - for Safari/iOS (non frictionless)
* frictionless-quick-action block - for Chrome Desktop
* frictionless-quick-action-mobile block - for Android mobile

With the RTP of Frictionless Safari, a "non frictionless" fallback is no longer broadly needed. Ideally, we should consider to **one unified block** for consistent experience across devices.

However as with all integrations, product/web app issues can still occur on particular device types, so authors need a way to **temporarily force a fallback** per device when required. 

See Frictionless Current State table screenshot attached in the ticket to understand in details the landscape and complexities. /adobecom/da-express-milo/express/feature/image/remove-background would be an example page where 3 blocks are authored simultaneously.

# Suggestions
1. Combine frictionless-quick-action and frictionless-quick-action-mobile into 1 block
2. Leverage an optional fallback row where authors specify device-specific fallbacks via a comma-separated list:
<img width="751" height="455" alt="Screenshot 2025-12-06 at 16 19 20" src="https://github.com/user-attachments/assets/4e26438e-f48e-4458-84eb-620365dacc05" />


# Performance Considerations
1. Script dependencies (e.g. `frictionless-utils.js`, `frictionless-locale-dropdown`) add overhead.
    - Consider dynamic imports for scripts not always needed.
    - Bundle always-needed scripts to reduce waterfall loading.
2. Mobile LCP can be either the image/video or the long subcopy depends on length ofthe copy.
    - Experiment whether a video poster image helps.
    - Try to lazy load non-rendering-blocking logic (upload functionalities etc.) to exit decorate() sooner.
3. Code mobile-first. Android Chrome performance should drive decisions about fallbacks, preloading, and resource selection.