ShadowXcheatZz FFGlory Reseller Dashboard

Deploy these four files: app.py, requirements.txt, Procfile, README_DEPLOY.txt.

Deployment
1. Back up the existing SQLite database before replacing app.py.
2. Keep the same persistent DB_PATH/database volume. The new activity table is created automatically on startup; existing users, balances, orders and settings remain in the same database.
3. Set FFGLORY_API_KEY in your hosting environment to your personal FFGlory API key. Never paste it into app.py or send it in chat.
4. Restart/redeploy the app.
5. Admin: open Glory Admin Panel / FFGlory Panel, configure region prices and enabled regions. The price list auto-saves after a change.
6. Resellers: open FFGlory Store to buy groups and view their own groups and activity.

Added in this update
- Admin view of all locally recorded reseller group purchases with reseller name, region, clan/client ID, group ID, purchase time and status.
- Live status refresh every 20 seconds while the relevant page is open. Status is synchronized using FFGlory's documented List My Groups endpoint. Green indicates active/running/online/enabled; red indicates stopped/offline/deleted or not currently reported active.
- Admin group actions: reset/restart, stop and delete. Resellers can manage only their own groups; reseller delete is available only for their own group.
- Group action audit history stored in the dashboard database, including launches and actions performed after this update.
- Reseller page shows only that reseller's own groups and activity history.
- Region price and enabled switches auto-save after edits.
- Mobile welcome/login layout and purple theme CSS defaults corrected.

Important API limitation
The API documentation screenshot supplied so far shows a table of contents naming Group History, Glory Progression, Activity Log and Notifications, but it does not show the endpoint URLs, request parameters or response formats for those sections. This update therefore uses the endpoint already present in the project (/api/client/my-groups) for live status and records new dashboard group activity from this update onward. It does not invent or call undocumented history/progression/notification endpoints. Send the detailed documentation pages for those endpoints to connect the upstream historical logs and progression data.

Billing and security
- Reseller purchases continue to use the existing dashboard wallet and server-side FFGlory credit check.
- The reseller wallet is charged only after FFGlory confirms a group launch.
- Resellers cannot see the admin's upstream FFGlory credit balance or other resellers' group details.
- Keep FFGLORY_API_KEY private. Test with one low-cost order after deployment.

The Python source syntax and embedded JavaScript syntax were checked. A live FFGlory API test requires your hosting environment and valid FFGLORY_API_KEY.
