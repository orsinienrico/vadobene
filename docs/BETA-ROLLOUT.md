# Invite-only beta on Vercel

Use the existing EON / vadobene Git integration. Pull requests get protected previews and merges to `master` deploy to Production. The three beta flags default to false. Keep `LAUNCH_ENABLED=false` throughout the free beta and retain deployment protection during operator testing.

## Operator-only login test

1. Configure the canonical HTTPS origin in `NEXT_PUBLIC_SITE_URL` and deploy with the dedicated Supabase public URL and key.
2. Configure custom SMTP and the email OTP template with `{{ .Token }}` in Supabase Auth. Disable public signup and anonymous sign-ins. Create the operator accounts in Supabase Auth and store their addresses in the sensitive Production variable `BETA_ALLOWED_EMAILS`, comma-separated.
3. Set `BETA_ENABLED=true` and `BETA_AUTH_ENABLED=true` in Production, leave `BETA_READY_CONFIRMED=false`, and redeploy. Verify OTP, logout, denial for uninvited accounts and disabled uploads and payments. Vercel Preview keeps beta login off.

## Photo and jury pilot

1. Verify the dedicated database has the required migrations, including `0010_beta_ai_daily_quota.sql`. Test the service-role quota RPC and concurrent attempts with a test account. The cap is three AI attempts per invited user per UTC day.
2. Verify Anthropic, private Storage, Resend, and both authenticated jobs against the target deployment. The existing Vercel Pro scheduler configuration is in `infra/vercel/vercel.pro.json`. Enable its schedules only after confirming the plan supports them. Set `SCHEDULER_CONFIRMED=true` after observing successful jury and expiration runs.
3. Verify photo processing and private URLs, jury voting, retention, account deletion and email using operator accounts. Then set `BETA_READY_CONFIRMED=true` and redeploy for the controlled pilot. Review the intended hostname and access protection separately before inviting external testers.
4. To suspend the beta, set `BETA_ENABLED=false` and redeploy. To remove an individual invitation, update the allowlist and redeploy. Supabase administrators can also revoke that user's sessions.

See [Release operations](RELEASE-OPERATIONS.md) for the production deployment workflow.
