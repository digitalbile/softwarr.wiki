softwarr has local accounts and can add one OIDC provider. The first-run wizard creates the owner account, which is always local.

## OIDC sign-in

The local login form stays available alongside OIDC, in case your provider is down. To make OIDC the only way in for everyone except the owner, see [Disabling local auth](#disabling-local-auth).

1. In Settings, General, set the External URL to the public address of softwarr, for example `https://softwarr.example.com`. If you set `SOFTWARR_URL_BASE`, include it, for example `https://example.com/softwarr`. OIDC can't be enabled without it, and webhook links use it too.
2. In your identity provider, create an OIDC client and set the redirect URI to `<external URL>/api/v1/auth/oidc/callback`.
3. In Settings, Authentication, enter the issuer URL, client ID, and client secret, then turn on single sign-on. Click Test to check them before you save. It confirms that softwarr can load the provider's discovery document and that the issuer URL matches the provider's exactly, trailing slash included. It can't check the client secret or the redirect URI, so a mistake in either shows up the first time someone signs in.
4. Optional: to give admin rights through a group, set the claim name (for example `groups`) and the admin value (for example `softwarr-admins`). Set both or neither. OIDC users gain or lose admin status from that group each time they sign in. Local-only users aren't affected.

softwarr runs the same check at startup and every 5 minutes. A failure shows on the System page and sends admins a notification.

## Disabling local auth

Turn on "Disable local auth" in Settings, Authentication, to send everyone except the owner through OIDC. It can only be turned on while single sign-on is enabled. While it's on:

- The login page shows only the SSO button. The owner signs in with a password at `/login?local=1`.
- Every other account, admins included, has to sign in with OIDC. A password sign-in gets "Password sign-in is turned off. Sign in with SSO."
- Local accounts that aren't connected to OIDC are signed out. Before you turn it on, have those users click "Connect SSO account" on their profile page. You can also turn on "Link to existing accounts by verified email", so their first OIDC sign-in lands on their existing account.

If you're an admin but not the owner, connect your own account first. Otherwise saving signs you out, and only the owner can turn the setting off again.

The setting only applies while single sign-on is on and has an issuer URL. Turning single sign-on off, or clearing the issuer URL, lets everyone sign in with a password again.

If your provider goes down, only the owner can sign in until it's back. A failed settings check notifies admins but never changes who can sign in.

## Recovering the owner account

If the owner loses their password, run this on the Docker host:

```
docker exec softwarr softwarr reset-password
```

It prints a temporary password, ends the owner's sessions, and asks for a new password at the next sign-in. There is no other recovery path. Anyone who can run this command already controls the host.
