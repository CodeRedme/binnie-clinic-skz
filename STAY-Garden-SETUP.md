# STAY Garden setup and privacy

The Garden UI is included in Binnie Clinic v2.2.0. It remains in preview mode until the backend is configured. This project does not contain live Supabase credentials or a deployed Garden service.

## What the privacy model does

- Public visitors can see approved ornaments, their SKZOO style, seasonal theme, and a contributor label. A person's STAY code is shown only when they opt in; otherwise the label is generic.
- The public world API never returns message text. It returns a random tree key needed to address a gift, not the account ID.
- A sender can read their own note. The recipient can read it only after moderation approves it. A small group of trusted Garden moderators can inspect pending notes before delivery and notes attached to reports. This is not end-to-end encryption.
- Users can report public ornaments and private notes they sent or received, and block contributors. Blocks prevent new gifts between those two accounts and hide each other's ornaments from the blocker's world.
- Messages are limited to 280 characters and the server rejects common contact details, links, social handles, and long digit strings. This is a filter, not a guarantee; moderators still need to review content.
- Garden identity is an anonymous browser account and is not linked to the local cycle diary. Clearing browser data may permanently lose that account and its private messages. Never write health details, your real name, school, address, phone number, or social account in a Garden note.
- Tree color and winter backdrop are saved as Garden profile preferences. They are not included in the public-world API.

## Connect a backend

1. Create a dedicated Supabase project for the Garden. Treat it as a community service separate from cycle-tracking data.
2. In the Supabase SQL Editor, apply `supabase/migrations/202612180001_stay_garden.sql`.
3. Enable anonymous sign-ins in Supabase Auth. Configure Cloudflare Turnstile as the Auth CAPTCHA provider; keep the Turnstile secret in Supabase Auth settings. Set the allowed site URLs and redirect URLs to your actual hosted domain.
4. Choose at least two trusted adult moderators. Set `garden_moderator: true` in each moderator's Supabase **app_metadata** using a trusted administrative channel. Do not grant moderation based on user-editable `user_metadata`. Check the moderation queue often and remove moderator access when someone leaves the role.
5. Put only the project URL, publishable key, and Turnstile site key in `garden-config.js`. The publishable key is meant for browser use; never put a secret/service_role key in this file or any other client code.
6. Deploy and confirm the shared world loads with the project URL and publishable key; anonymous account creation should remain unavailable until Turnstile is configured. Then review the database policies and test sender, recipient, anonymous visitor, blocked-user, report, and moderator access in a staging project before opening the community.

The v2.2 migration adds `tree_color` and `tree_backdrop` to Garden profiles. If the v2.1 migration was already applied, run the updated migration in the SQL Editor to add the columns and replace the public-world RPC. A member can preview a tree locally before joining; their account syncs those preferences after they choose **Save Garden privacy and tree**.

The front end loads Supabase JS and Turnstile from their official CDNs only when Garden is configured. The community features need an internet connection; the local tracker remains browser-stored.

## Operations needed before opening to the public

- Keep a staffed moderation process and a clear response path for urgent safety reports.
- Review reports and pending notes daily; pause new gifts if reports cannot be handled.
- Confirm age-appropriate community rules and an account deletion/support process.
- Re-run the access checks after changing SQL policies, Auth settings, or moderator membership.

This is an implementation scaffold, not a hosted or independently audited community service. Do not invite users until a Supabase project is configured and its policies have been reviewed.

