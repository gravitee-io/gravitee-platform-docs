---
description: >-
  Sign in to Gravitee Cloud with your work email, Google, GitHub, or Company
  SSO, set up two-factor authentication, open the right account, reset a
  forgotten password, and accept an invitation.
---

# Sign in to Gravitee Cloud

## Overview

Sign in to Gravitee Cloud with your work email and password, with a Google or GitHub account, or with your company's single sign-on. When your email address is linked to more than one Gravitee Cloud account, you choose the account to open after you sign in.

When you sign in with your work email, Google, or GitHub, Gravitee Cloud also asks for a code from an authenticator app. For more information, see [Two-factor authentication](#two-factor-authentication).

## Sign in

To sign in to Gravitee Cloud, complete the following steps:

1. Go to [Gravitee Cloud](https://cloud.gravitee.io).
2. In **Work Email**, enter your work email address.
3. In **Password**, enter your password.
4.  Click **Sign In**.

    <figure><img src="../.gitbook/assets/cloud-sign-in-page.png" alt="The Gravitee Cloud sign-in page with the Work Email and Password fields, the Forgot password? link, the Sign In button, and the Google, Github, and Company SSO buttons under Or sign in with."><figcaption><p>Sign-in page</p></figcaption></figure>

To sign in with your Google or GitHub account instead, click its button under **Or sign in with**. To sign in with your company's single sign-on, see [Sign in with Company SSO](#sign-in-with-company-sso).

When your email address is linked to one account, the dashboard of that account opens. When it's linked to several accounts, the **Select an account** page opens. For more information, see [Select an account](#select-an-account).

## Two-factor authentication

Gravitee Cloud asks for a second factor when you sign in with your work email and password, Google, or GitHub. When you sign in with Company SSO, your company's identity provider handles it instead.

### Set up two-factor authentication

The first time you sign in, you set up an authenticator app, such as Google Authenticator, Microsoft Authenticator, or 1Password. To set up two-factor authentication, complete the following steps:

1.  Sign in to Gravitee Cloud. The **Protect your account** page opens with a QR code.

    <figure><img src="../.gitbook/assets/cloud-mfa-enroll.png" alt="The Protect your account page with a QR code, the Can't scan the code? link, and the Continue button."><figcaption><p>Protect your account page</p></figcaption></figure>
2. Scan the QR code with your authenticator app, and then click **Continue**. If you can't scan the code, click **Can't scan the code?** and enter the key in your app instead.
3. In **Code**, enter the 6-digit code that your app shows, and then click **Verify**.
4.  On the **Save your recovery codes** page, click **Download the codes**, or copy them to a safe place such as a password manager. Gravitee Cloud shows these codes only once.

    <figure><img src="../.gitbook/assets/cloud-mfa-recovery-codes.png" alt="The Save your recovery codes page with the list of codes, a warning that the codes aren't shown again, the Download the codes link, and the I've saved my codes button."><figcaption><p>Save your recovery codes page</p></figcaption></figure>
5. Click **I've saved my codes**.

### Sign in with a code

After you set up two-factor authentication, Gravitee Cloud asks for a code each time you sign in. To sign in with a code, complete the following steps:

1. Sign in with your work email and password, Google, or GitHub. The **Enter your code** page opens.
2. In **Code**, enter the 6-digit code that your app shows.
3. Optional: To skip the code on this device for 30 days, select **Don't ask again on this device for 30 days**.
4.  Click **Verify**.

    <figure><img src="../.gitbook/assets/cloud-mfa-enter-code.png" alt="The Enter your code page with the Code field, the Don't ask again on this device for 30 days checkbox, and the Verify button."><figcaption><p>Enter your code page</p></figcaption></figure>

After too many wrong codes, Gravitee Cloud blocks new attempts for a while.

### Sign in with a recovery code

If you don't have your authenticator app, use one of your recovery codes. Each code works once. To sign in with a recovery code, complete the following steps:

1. On the **Enter your code** page, click **Use another method**.
2.  Select **Recovery code**, and then click **Continue**.

    <figure><img src="../.gitbook/assets/cloud-mfa-other-method.png" alt="The Use another method page with the Authenticator app and Recovery code options, and the Continue button."><figcaption><p>Use another method page</p></figcaption></figure>
3. In **Recovery code**, enter one of your recovery codes, and then click **Verify**.

If you lose both your authenticator app and your recovery codes, contact [Gravitee support](../community-and-support/enterprise-support.md). Once support resets your two-factor authentication, you set it up again the next time you sign in.

## Sign in with Company SSO

If your company has set up single sign-on for Gravitee Cloud, you sign in on your company's sign-in page. To sign in with Company SSO, complete the following steps:

1. Go to [Gravitee Cloud](https://cloud.gravitee.io).
2. Under **Or sign in with**, click **Company SSO**.
3. In **Work Email**, enter your work email address.
4.  Click **Continue**.

    <figure><img src="../.gitbook/assets/cloud-company-sso-page.png" alt="The Company SSO page with the Work Email field and the Continue button."><figcaption><p>Company SSO page</p></figcaption></figure>
5. Sign in on your company's sign-in page.

For more information about setting up single sign-on, see [Configure Single Sign On](../guides/configure-sso.md).

## Select an account

When your email address is linked to more than one Gravitee Cloud account, the **Select an account** page opens after you sign in. To open an account, complete the following steps:

1. Optional: To find the account, enter part of its name in **Search accounts**, or click **Cloud** or **Self-Hosted** to list only that type of account.
2.  Click the account.

    <figure><img src="../.gitbook/assets/cloud-select-an-account-list.png" alt="The Select an account list with the Search accounts field, the All, Cloud, and Self-Hosted filters, and three accounts that show their region and their Cloud or Self-Hosted type."><figcaption><p>Accounts linked to your email address</p></figcaption></figure>

The dashboard of the account opens. To switch to another account later, select it in the **Account** selector at the top of the left menu.

## Reset your password

To reset a forgotten password, complete the following steps:

1. Go to [Gravitee Cloud](https://cloud.gravitee.io).
2. Click **Forgot password?**
3. In **Work Email**, enter your work email address.
4.  Click **Send Reset Link**.

    <figure><img src="../.gitbook/assets/cloud-forgot-password-page.png" alt="The Forgot your password? page with the Work Email field, the Send Reset Link button, and the Back to Sign in link."><figcaption><p>Forgot your password? page</p></figcaption></figure>
5. Check your inbox, and then click the link in the password reset email.
6. In **New Password**, enter a new password that meets the rules the form lists.
7. In **Confirm Password**, enter the new password again.
8. Click **Reset Password**.

## Accept an invitation

When someone invites you to a Gravitee Cloud account, you receive an email that invites you to join it. The links in the email expire after the time the email states. To accept the invitation, complete the following steps:

1. If you're new to Gravitee Cloud, click **Register** in the invitation email. The sign-up form opens with your email address filled in and locked. Complete the form, and then confirm your email address.
2. In the invitation email, click **Sign in**, and then sign in. You join the account when you sign in.

If the account has single sign-on turned on for the domain of your email address, the invitation email has a **Sign in with SSO** button instead. Click it, click **Continue** on the **Company SSO** page, and then sign in on your company's sign-in page.

## Verification

To verify that sign-in is working as expected, follow these steps:

1. Sign in to Gravitee Cloud.
2.  The **Select an account** page opens with your email address next to **Logout**. When your email address is linked to one account, the dashboard of that account opens instead.

    <figure><img src="../.gitbook/assets/cloud-select-an-account.png" alt="The Select an account page with the signed-in email address next to Logout, the Search accounts field, the All, Cloud, and Self-Hosted filters, and three accounts."><figcaption><p>Select an account page after sign-in</p></figcaption></figure>
